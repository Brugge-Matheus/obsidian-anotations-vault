---
tags:
  - c
  - c/sistema-operacional
  - c/processos
source: "Linux man-pages (fork, exec, wait, waitpid, _exit); POSIX.1-2017; experimentos com gcc 13.3 e glibc em Linux x86-64"
---
# Processos em C

📚 **Referência:** páginas `man 2` do Linux (`fork`, `execve`, `waitpid`), POSIX.1-2017 e experimentos reais com `gcc` 13.3 em Linux x86-64 | Anterior: [[Chamadas de Sistema em C]] | Próxima: [[Threads em C (pthreads)]] | A teoria está em [[Processos]], [[O Modelo de Processos]] e [[Criação de Processos]]

> 🧭 **Como ler esta nota:** a criação de processos em Unix é feita com **duas peças separadas** que se encaixam: **`fork`** (cria uma **cópia** do processo) e **`exec`** (troca o programa que está rodando). A seção 1 define o que é um processo; a seção 2 explica o `fork` (a parte que mais assusta, porque **uma chamada retorna duas vezes**); a seção 3, o `wait`; a seção 4, os **zumbis**; a seção 5, o `exec`; e a seção 6 junta tudo no padrão que o **shell** usa para rodar qualquer comando.

---

# 🧬 1. O que é um processo

> 💡 **Processo:** um **programa em execução**: o código carregado na memória, mais os seus dados, a pilha, os arquivos abertos e o estado do processador ([[Processos]]). O **programa** é o arquivo no disco; o **processo** é ele **rodando**. Dois processos podem executar o mesmo programa e são independentes.

Cada processo tem:

| Item | O que é | Em C |
|---|---|---|
| **PID** | número que o identifica | `getpid()` |
| **PPID** | PID do **pai** (quem o criou) | `getppid()` |
| **Memória própria** | ninguém mais enxerga as suas variáveis | [[Espaços de Endereçamento]] |
| **Descritores abertos** | arquivos, *pipes*, o terminal | [[Chamadas de Sistema em C]] |
| **Código de saída** | número que informa ao pai como terminou | `exit(n)` |

Os processos formam uma **árvore**: o pai cria o filho, que pode criar netos ([[Hierarquia de Processos]]). A raiz é o processo de PID 1 ([[Processo raiz (PID 1)]]). Quando você digita `ls` no shell, o shell **cria um processo filho** para rodar o `ls`.

---

# 🍴 2. `fork`: clonar o processo

```c
#include <unistd.h>
pid_t fork(void);
```

> 💡 **`fork`:** cria um **novo processo, uma cópia quase exata** do processo que chamou. A cópia herda o código, as variáveis (com os valores atuais), os descritores abertos e **continua a execução do mesmo ponto**, logo depois do `fork`.

## 2.1 A parte estranha: uma chamada, **dois retornos**

Antes do `fork`, existe **um** processo. Depois, existem **dois**, e **ambos** estão "dentro" do `fork` e vão retornar dele. A diferença está no valor devolvido:

| Quem recebe | Valor de `fork()` |
|---|---|
| **o pai** (o original) | o **PID do filho** (um número positivo) |
| **o filho** (a cópia) | **`0`** |
| (em caso de erro, só o pai) | **`-1`** (sem memória, limite de processos) |

```
                      pid = fork();
                           │
            ┌──────────────┴───────────────┐
        PAI (pid = 4321)               FILHO (pid = 0)
        continua a partir daqui        continua a partir daqui
```

É o `if (pid == 0)` que **separa os dois caminhos** do mesmo código.

## 2.2 O exemplo completo, trecho a trecho

```c
int global = 10;                                   // variável global
int main(void) {
    int local = 1;                                 // variável local
    pid_t pid = fork();                            // ① a partir daqui há DOIS processos
    if (pid < 0) { perror("fork"); return 1; }     // ② erro: não criou
    if (pid == 0) {                                // ③ este bloco só roda no FILHO
        global += 100; local += 100;               //    o filho altera as DELE
        printf("[filho] global=%d local=%d\n", global, local);
        _exit(7);                                  //    termina com código 7
    }
    int status; waitpid(pid, &status, 0);          // ④ o PAI espera o filho acabar
    printf("[pai]   global=%d local=%d\n", global, local);
    if (WIFEXITED(status))
        printf("[pai]   filho terminou normal, codigo=%d\n", WEXITSTATUS(status));
    return 0;
}
```

Saída medida:

```
[filho] global=110 local=101
[pai]   global=10 local=1        ← o pai NÃO viu as mudanças do filho
[pai]   filho terminou normal, codigo=7
```

Este é o ponto mais importante do `fork`: **a memória é separada**. O filho recebeu uma **cópia** das variáveis; mudar `global` e `local` no filho **não afeta** o pai. (Por baixo, o kernel só copia as páginas quando alguém **escreve** nelas, a técnica *copy-on-write*, então o `fork` é barato: [[Memória Virtual]].)

## 2.3 Quem executa primeiro?

**Não há garantia.** Depois do `fork`, pai e filho concorrem pelo processador, e a ordem em que escrevem na tela pode variar de uma execução para outra. Se a ordem importa, **sincronize** com `wait` (seção 3).

## 2.4 Armadilha: o buffer do `printf` é copiado junto

O filho herda **inclusive o buffer da `stdio`** ([[Entrada e Saída (stdio) em C]]). Se houver texto pendente no momento do `fork`, **cada processo o imprime**:

```c
printf("sem newline e sem flush");     // fica no buffer, nada saiu ainda
pid_t pid = fork();
if (pid == 0) { printf(" [filho]\n"); return 0; }
wait(NULL); printf(" [pai]\n");
```

Saída medida (tanto no terminal quanto com `| cat`):

```
sem newline e sem flush [filho]
sem newline e sem flush [pai]          ← o texto pendente saiu DUAS vezes
```

Receita: **`fflush(stdout)` antes do `fork`**. E, no filho, termine com **`_exit`** em vez de `exit` quando o filho não deve descarregar buffers herdados (o `exit` roda os `atexit` e descarrega a `stdio`; o `_exit` encerra direto: [[stdlib e Utilitários em C]]).

---

# ⏳ 3. `wait` e `waitpid`: esperar o filho e ler como ele terminou

```c
#include <sys/wait.h>
pid_t wait(int *status);                           // espera QUALQUER filho terminar
pid_t waitpid(pid_t pid, int *status, int opcoes); // espera um filho específico
```

O pai chama `waitpid` para: (1) **esperar** o filho terminar (bloqueia até lá) e (2) **recolher** o seu estado de saída. O `status` é um número **codificado** (vários dados em bits: [[Operações com Bits em C]]), então se usam **macros** para decifrá-lo:

| Macro | Pergunta | Medido |
|---|---|---|
| `WIFEXITED(st)` | terminou **normalmente** (`exit`/`return`)? | `1` |
| `WEXITSTATUS(st)` | qual o **código de saída**? (só se `WIFEXITED`) | `7` |
| `WIFSIGNALED(st)` | foi **morto por um sinal**? | `1` com `abort()` |
| `WTERMSIG(st)` | qual **sinal**? (só se `WIFSIGNALED`) | `6` (`SIGABRT`) |

Para o `abort()` do filho, o pai viu `WIFSIGNALED = 1` e `WTERMSIG = 6`; mais em [[Sinais em C]]. O código `0` = sucesso é a mesma convenção de [[Tratamento de Erros em C]].

`wait` **sem filhos** devolve `-1` (`errno = ECHILD`), o que serve para **esperar todos** os filhos num laço:

```c
int n = 0, st;
while (wait(&st) > 0) n++;          // recolhe um por volta, até não restar nenhum
// medido: 3 filhos criados, "recolhidos 3"; o wait seguinte devolveu -1
```

---

# 🧟 4. Zumbis e órfãos

## Zumbi

Quando um filho **termina**, ele **não some** na hora: o kernel guarda o **código de saída** até que o pai o leia (com `wait`). Nesse intervalo, o filho é um ***zumbi***: já morreu, não executa mais nada, mas ainda ocupa uma entrada na tabela de processos.

Medido (lendo `/proc/<pid>/stat`):

```
estado do filho que já terminou, antes do wait: Z   (Z = zumbi)
estado depois do wait:                         -   (não existe mais)
```

Um programa que cria filhos e **nunca chama `wait`** acumula zumbis ([[Término de Processos]]). Com poucos, é inofensivo; com muitos, esgota a tabela de processos.

## Órfão

Se o **pai morre antes do filho**, o filho vira **órfão** e é **adotado** pelo processo de PID 1, que passa a ser o novo pai e recolhe o seu fim. Medido: um filho que dormia um segundo enquanto o pai saía viu o seu `getppid()` mudar para `1` ([[Processo raiz (PID 1)]]).

---

# 🔄 5. `exec`: trocar o programa

O `fork` só cria **outra cópia do mesmo programa**. Para rodar **um programa diferente** (o `ls`, o `gcc`), usa-se `exec`.

> 💡 **`exec`:** **substitui** o programa do processo atual por **outro**: carrega o novo código, joga fora o antigo (memória, variáveis, pilha) e começa a executar o `main` do novo. O **PID continua o mesmo**, e os descritores abertos são mantidos ([[Chamadas de Sistema em C]]).

A consequência decisiva: **se o `exec` dá certo, ele nunca retorna**, porque o código que o chamou **deixou de existir**. Qualquer linha depois só roda se o `exec` **falhou**.

```c
printf("[antes do exec] pid=%d\n", getpid()); fflush(stdout);
execl("./p6", "p6", "veio-do-exec", (char *)NULL);     // troca o programa
printf("isto nao aparece se o exec deu certo\n");      // só roda se o exec FALHAR
```

Medido: a saída foi `[antes do exec]` e, em seguida, `[novo programa] argv[1]=veio-do-exec`. A linha "isto não aparece" **não** apareceu.

## A família `exec`

Todas fazem a mesma coisa; mudam **como** passar os argumentos e **onde** procurar o programa. As letras do nome dizem o que cada uma faz:

| Letra | Significa |
|---|---|
| **`l`** (*list*) | argumentos passados **um a um**, terminando em `NULL`: `execl("/bin/ls", "ls", "-l", NULL)` |
| **`v`** (*vector*) | argumentos num **array** de strings terminado em `NULL`: `execv(caminho, argv)` |
| **`p`** (*path*) | procura o programa nos diretórios do **`PATH`** (`execlp("ls", ...)`) |
| **`e`** (*environment*) | recebe também o **ambiente** (variáveis) explícito |

Regras:

1. O **primeiro argumento** passado depois do caminho é o `argv[0]` do novo programa (o nome dele): por isso `execlp("echo", "echo", "ola", ...)` repete `"echo"`.
2. A lista **sempre termina em `(char *)NULL`**.
3. Se o `exec` falha (programa inexistente), devolve `-1` com `errno` preenchido. O filho deve **encerrar** com `_exit(127)`, o código que o shell usa para "comando não encontrado" (medido: `127` para `programa_inexistente`).

---

# 🐚 6. O padrão `fork` + `exec` + `wait`: como o shell roda um comando

Juntando tudo, o ciclo de **qualquer** shell ([[Interpretador de Comandos Shell]]):

```
shell (pai) ── fork ──► filho (cópia do shell)
    │                        │ exec("ls")   ← o filho TROCA de programa e vira o "ls"
    │ waitpid ◄──────────────┘ termina com código N
    ▼
volta ao prompt, lê o código de saída
```

Por que duas peças e não uma só ("crie um processo novo rodando X")? Porque **entre** o `fork` e o `exec`, o filho ainda é uma cópia do shell e pode **arrumar o ambiente** (redirecionar a saída com `dup2`, fechar descritores) antes de virar o outro programa. É assim que `ls > saida.txt` funciona ([[Chamadas de Sistema em C]], [[Pipes e Sockets em C]]).

## Uma função reutilizável (testada)

```c
static int executa(char *const argv[]) {
    pid_t pid = fork();
    if (pid < 0) return -1;                       // fork falhou
    if (pid == 0) {                               // FILHO: vira o programa pedido
        execvp(argv[0], argv);
        perror(argv[0]);                          // só chega aqui se o exec FALHOU
        _exit(127);
    }
    int st;                                       // PAI: espera o filho
    if (waitpid(pid, &st, 0) < 0) return -1;
    if (WIFEXITED(st))   return WEXITSTATUS(st);  // código normal
    if (WIFSIGNALED(st)) return -WTERMSIG(st);    // morto por sinal: devolve o sinal negativo
    return -1;
}
```

Passo a passo:

1. `fork()` cria o filho. O pai recebe o PID; o filho recebe `0`.
2. No **filho** (`pid == 0`), `execvp(argv[0], argv)` troca o processo pelo programa pedido, procurando no `PATH`. `argv` é um array terminado em `NULL`.
3. Se o `exec` falhar, o filho imprime o erro e sai com **127**.
4. No **pai**, `waitpid` espera o filho e `WIFEXITED`/`WIFSIGNALED` descobrem como ele terminou.

Uso e resultados medidos:

```c
char *a1[] = {"echo", "ola mundo", NULL};         executa(a1);   // imprime "ola mundo", devolve 0
char *a2[] = {"false", NULL};                     executa(a2);   // devolve 1
char *a3[] = {"sh", "-c", "kill -9 $$", NULL};    executa(a3);   // devolve -9 (morto por SIGKILL)
char *a4[] = {"programa_inexistente", NULL};      executa(a4);   // "No such file or directory", devolve 127
```

## E o `system()`?

`system("ls -l")` faz exatamente isso por baixo: `fork` + `exec` de um shell (`sh -c "ls -l"`) + `wait`. É cômodo, mas passa a string por um **shell**, o que é perigoso com texto vindo do usuário (*command injection*). Com `fork`/`execvp`, **cada argumento é separado**, e nada é interpretado ([[stdlib e Utilitários em C]]).

---

# 🧯 7. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Não conferir o `-1` do `fork` | seguir como se tivesse filho | `if (pid < 0) { perror("fork"); ... }` |
| Esquecer o `if (pid == 0)` | pai **e** filho executam tudo | separar os caminhos |
| Filho que não termina (segue o código do pai) | processos duplicados, laços de `fork` | `_exit` ou `exec` no filho |
| Esperar que as variáveis sejam **compartilhadas** | o pai não vê as mudanças do filho | memória é **separada**: usar *pipes* ([[Pipes e Sockets em C]]) |
| `fork` com buffer da `stdio` pendente | texto duplicado | `fflush(stdout)` antes |
| Não chamar `wait` | **zumbis** acumulam | `wait`/`waitpid` para cada filho |
| Esquecer o `NULL` final do `exec` | comportamento indefinido | `(char *)NULL` |
| Usar o código depois do `exec` como se rodasse | só roda se o `exec` **falhou** | tratar a falha e `_exit(127)` |
| Ler `WEXITSTATUS` sem `WIFEXITED` | valor sem sentido | testar a macro antes |
| `fork` em laço sem controle | *fork bomb*: esgota o sistema | limitar e recolher os filhos |
| Contar com a ordem pai × filho | resultado varia | sincronizar com `wait` |

---

# ✅ Resumo do Conceito

- **Processo** = programa em execução, com PID, memória e descritores **próprios**; formam uma **árvore** (pai → filhos), com raiz no PID 1
- **`fork()`** cria uma **cópia** e **retorna duas vezes**: `0` no **filho**, o **PID do filho** no **pai**, `-1` em erro; `if (pid == 0)` separa os caminhos
- **Memória separada:** o filho altera `global`/`local` (110/101) e o pai segue com 10/1 (*copy-on-write* por baixo); a ordem de execução pai × filho **não é garantida**
- O filho herda o **buffer da `stdio`**: texto pendente sai **duas vezes**; use `fflush` antes do `fork` e `_exit` no filho
- **`waitpid`** espera o filho e recolhe o código; decifre com `WIFEXITED`/`WEXITSTATUS` (código 7) e `WIFSIGNALED`/`WTERMSIG` (sinal 6 no `abort`); `wait` sem filhos devolve `-1`
- **Zumbi** = filho terminado e **não recolhido** (estado `Z`); **órfão** = filho cujo pai morreu, adotado pelo PID 1
- **`exec`** **troca** o programa do processo (mesmo PID); se der certo, **não retorna**; família `l`/`v` (argumentos em lista/vetor), `p` (usa `PATH`), `e` (ambiente); lista termina em `(char *)NULL`; falha → `_exit(127)`
- **Padrão do shell:** `fork` + `exec` + `wait`; entre `fork` e `exec` o filho pode redirecionar com `dup2`
- `system()` = `fork` + `exec sh -c` + `wait` (perigoso com entrada do usuário); `fork`/`execvp` com argumentos separados é seguro

---

# 🔗 Conexões com outras anotações

- [[Processos]], [[O Modelo de Processos]], [[Criação de Processos]], [[Término de Processos]], [[Hierarquia de Processos]] e [[Estados de Processos]] — a teoria de processos
- [[Syscalls para Gerenciamento de Processos]] — `fork`, `waitpid`, `execve` e `exit` como chamadas de sistema
- [[Processo raiz (PID 1)]] — o processo que adota os órfãos
- [[Espaços de Endereçamento]] e [[Memória Virtual]] — por que a memória do filho é separada e como o *copy-on-write* funciona
- [[Interpretador de Comandos Shell]] — o ciclo `fork` + `exec` + `wait` do shell
- [[Chamadas de Sistema em C]] — descritores herdados e `dup2`
- [[Entrada e Saída (stdio) em C]] — o buffer que o `fork` duplica
- [[stdlib e Utilitários em C]] — `exit` × `_exit`, `system`
- [[Tratamento de Erros em C]] — códigos de saída e `errno`
- [[Operações com Bits em C]] — o `status` codificado em bits
- [[Pipes e Sockets em C]] — comunicação entre pai e filho
- [[Sinais em C]] — `abort`, `kill` e `WTERMSIG`
- [[Threads em C (pthreads)]] — a alternativa mais leve, com memória **compartilhada**
