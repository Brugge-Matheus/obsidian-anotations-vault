---
tags:
  - c
  - c/sistema-operacional
  - c/processos
source: "Linux man-pages (fork, exec, wait, waitpid, dup2, _exit); POSIX.1-2017; experimentos com gcc 13.3 e glibc em Linux x86-64"
---
# Processos em C

📚 **Referência:** páginas `man 2` do Linux (`fork`, `execve`, `waitpid`, `dup2`), POSIX.1-2017 e experimentos reais com `gcc` 13.3 em Linux x86-64 | Anterior: [[Chamadas de Sistema em C]] | Próxima: [[Threads em C (pthreads)]] | A teoria está em [[Processos]], [[O Modelo de Processos]] e [[Criação de Processos]]

> 🧭 **Como ler esta nota:** em Unix, criar e rodar um programa novo são **duas operações separadas** que se encaixam: **`fork`** (cria uma **cópia** do processo atual) e **`exec`** (troca o programa que a cópia está rodando). A seção 1 define o que é um processo; a seção 2 explica o `fork` **passo a passo** (a parte que mais confunde, porque **uma chamada retorna duas vezes**); a seção 3, o `wait`; a seção 4, os **zumbis**; a seção 5, o `exec`; e a seção 6 junta tudo no padrão que o **shell** usa para rodar qualquer comando. Todos os exemplos foram **compilados e executados**, e a saída mostrada é a medida.

---

# 🧬 1. O que é um processo

> 💡 **Processo:** um **programa em execução**: o código carregado na memória, mais os seus dados, a pilha, os arquivos abertos e o estado do processador ([[Processos]]). O **programa** é o arquivo no disco; o **processo** é ele **rodando**.

Uma analogia: o **programa** é uma **receita** de bolo (um texto parado no papel). O **processo** é um **cozinheiro seguindo a receita agora**, com a sua bancada, os seus ingredientes e a página em que está. Dois cozinheiros podem seguir a mesma receita ao mesmo tempo e são **independentes**: o que um faz na sua bancada não muda a do outro.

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

> 💡 **`fork`:** cria um **novo processo, uma cópia quase exata** do processo que chamou. A cópia recebe o código, as variáveis (com os **valores atuais**), os descritores abertos e **continua a execução do mesmo ponto**, logo depois do `fork`.

## 2.1 A ideia: duas pessoas lendo o mesmo livro, cada uma com o seu marcador

Imagine um livro (o código do programa) e **um leitor** com o dedo na linha que está executando. Quando o `fork` roda, o sistema **fotocopia o leitor inteiro**, com as suas anotações (as variáveis) e a linha em que parou. Agora há **dois leitores**, ambos com o dedo **na mesma linha** (a que vem logo depois do `fork`). A partir dali cada um segue o seu caminho, **sem enxergar** o que o outro anota.

```
          antes do fork                         depois do fork

        ┌──────────────┐                  ┌──────────────┐   ┌──────────────┐
        │  UM processo │                  │     PAI      │   │    FILHO     │
        │  linha: fork │      ──fork──►   │ linha: depois│   │ linha: depois│
        │  x = 5       │                  │ x = 5        │   │ x = 5 (cópia)│
        └──────────────┘                  └──────────────┘   └──────────────┘
```

## 2.2 A parte estranha: uma chamada, **dois retornos**

Antes do `fork`, existe **um** processo. Depois, existem **dois**, e **cada um** recebe o seu próprio retorno do `fork`. Se fossem iguais, os dois fariam exatamente a mesma coisa. Por isso o valor devolvido é **diferente**, e é ele que permite separar os caminhos:

| Quem recebe                 | Valor de `fork()`             | Por quê                                                                             |
| --------------------------- | ----------------------------- | ----------------------------------------------------------------------------------- |
| **o pai** (o original)      | o **PID do filho** (positivo) | o pai precisa desse número para depois esperar **aquele** filho com `waitpid`       |
| **o filho** (a cópia)       | **`0`**                       | o filho já sabe quem é o pai (`getppid()`); o `0` só serve para dizer "sou o filho" |
| (em caso de erro, só o pai) | **`-1`**                      | sem memória ou limite de processos atingido; **nenhum** filho foi criado            |

```
                      pid = fork();
                           │
            ┌──────────────┴───────────────┐
        PAI (pid = 4321)               FILHO (pid = 0)
        continua a partir daqui        continua a partir daqui
```

Note que `0` **não é um PID válido de processo comum**, por isso não confunde com o PID de ninguém. O idioma que você verá o tempo todo em C:

```c
pid_t pid = fork();
if (pid < 0)       { /* erro: não existe filho */ }
else if (pid == 0) { /* este bloco roda SÓ no FILHO */ }
else               { /* este bloco roda SÓ no PAI  (pid = PID do filho) */ }
```

## 2.3 Acompanhando um exemplo, linha por linha

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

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

**O que cada processo executa**, em ordem:

| Passo | Linha                  | PAI                                                           | FILHO                                    |
| ----- | ---------------------- | ------------------------------------------------------------- | ---------------------------------------- |
| 1     | `int local = 1;`       | executa (só existe o pai ainda)                               | ainda não existe                         |
| 2     | `pid = fork();`        | executa e **recebe o PID do filho** (ex.: 4322)               | **nasce aqui** e recebe `0`              |
| 3     | `if (pid < 0)`         | falso, segue                                                  | falso, segue                             |
| 4     | `if (pid == 0)`        | **falso**, pula o bloco                                       | **verdadeiro**, entra no bloco           |
| 5     | `global += 100; ...`   | não executa                                                   | soma 100 nas **suas cópias** (110 e 101) |
| 6     | `printf("[filho]...")` | não executa                                                   | imprime `110` e `101`                    |
| 7     | `_exit(7)`             | não executa                                                   | **termina** com código 7                 |
| 8     | `waitpid(pid, ...)`    | **bloqueia** até o filho terminar, e então recolhe o código 7 | já terminou                              |
| 9     | `printf("[pai]...")`   | imprime `10` e `1`: **as suas** variáveis, intactas           | não existe mais                          |

Este é o ponto mais importante do `fork`: **a memória é separada**. O filho recebeu uma **cópia** das variáveis; mudar `global` e `local` no filho **não afeta** o pai. (Por baixo, o kernel só copia as páginas quando alguém **escreve** nelas, a técnica *copy-on-write*, então o `fork` é barato: [[Memória Virtual]].)

**Por que o filho termina com `_exit(7)`?** Para o filho **não continuar** executando o resto do `main` (o `waitpid` e o `printf` do pai). Sem isso ele seguiria adiante e faria o trabalho do pai também.

## 2.4 O que o filho herda e o que é diferente

| Item | No filho |
|---|---|
| **PID** | **novo** (cada processo tem o seu) |
| **PPID** | o PID do pai |
| **Variáveis, pilha, *heap*** | **cópia** (independente; mudar não afeta o outro) |
| **Código** | o mesmo programa, na mesma linha |
| **Descritores abertos** | **herdados**, e apontam para o **mesmo arquivo aberto** (veja abaixo) |
| **Buffer da `stdio`** | **copiado** com o texto pendente (seção 2.7) |

**Descritores compartilham a posição.** Um teste: o pai abre um arquivo e faz `fork`; o filho escreve `FILHO`, e depois o pai escreve `PAI`, **no mesmo descritor**:

```c
int fd = open("c.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
pid_t pid = fork();
if (pid == 0) { write(fd, "FILHO\n", 6); _exit(0); }   // filho escreve
waitpid(pid, NULL, 0);                                  // pai espera
write(fd, "PAI\n", 4);                                  // pai escreve
```

O arquivo ficou:

```
FILHO
PAI
```

O `PAI` **não sobrescreveu** o `FILHO`. Isso porque pai e filho compartilham **o mesmo cursor** do arquivo ([[Chamadas de Sistema em C]]: posição atual): o filho avançou 6 bytes, e o pai continuou dali. Já as **variáveis** do programa são copiadas; o **arquivo aberto** é compartilhado.

## 2.5 Contando processos: dois `fork` seguidos dão quatro

Cada `fork` **dobra** o número de processos, porque **todos** os que existem naquele ponto o executam. Teste:

```c
printf("[inicio] pid=%d\n", getpid()); fflush(stdout);
fork();
fork();
printf("[depois dos 2 forks] pid=%d ppid=%d\n", getpid(), getppid());
```

Saída medida (4 linhas "depois"):

```
[inicio] pid=20256
[depois dos 2 forks] pid=20256 ppid=20218     ← o original
[depois dos 2 forks] pid=20258 ppid=20256     ← filho do original (2º fork)
[depois dos 2 forks] pid=20257 ppid=20256     ← filho do original (1º fork)
[depois dos 2 forks] pid=20259 ppid=20257     ← neto: filho do 20257 (2º fork dele)
```

```
        20256 (original)
        ├── 20257  (criado pelo 1º fork)
        │     └── 20259  (criado pelo 2º fork, executado pelo 20257)
        └── 20258  (criado pelo 2º fork, executado pelo 20256)
```

Raciocínio: após o **1º** `fork` há 2 processos (20256 e 20257). **Ambos** executam o **2º** `fork`, então cada um cria mais um: 4 no total. Regra: *n* `fork` sem condição → **2ⁿ** processos. Por isso um `fork` dentro de um laço, **sem** `_exit` no filho, cria uma explosão de processos (*fork bomb*).

O jeito **certo** de criar vários filhos é o filho **terminar** (ou virar outro programa) para não executar o laço:

```c
printf("[pai] meu pid=%d\n", getpid()); fflush(stdout);
for (int i = 1; i <= 3; i++) {
    pid_t pid = fork();
    if (pid == 0) {                                  // FILHO
        printf("  [filho %d] pid=%d ppid=%d\n", i, getpid(), getppid());
        fflush(stdout);
        _exit(i);                                    // sai com o código i: NÃO volta ao laço
    }
    printf("[pai] criei o filho %d, pid=%d\n", i, pid); fflush(stdout);
}
```

Como funciona: só o **pai** completa as 3 voltas, porque cada filho dá `_exit` na primeira passagem. O resultado são exatamente 3 filhos (e não 2³). A saída medida:

```
[pai] meu pid=20282
[pai] criei o filho 1, pid=20284
  [filho 1] pid=20284 ppid=20282
[pai] criei o filho 2, pid=20285
[pai] criei o filho 3, pid=20286
  [filho 3] pid=20286 ppid=20282
  [filho 2] pid=20285 ppid=20282
```

Repare: os três filhos têm o **mesmo `ppid`** (20282, o pai), e o filho 3 imprimiu **antes** do filho 2. Isso leva à próxima seção.

## 2.6 Quem executa primeiro?

**Não há garantia.** Depois do `fork`, pai e filhos concorrem pelo processador, e a ordem em que escrevem na tela **pode variar** de uma execução para outra (no teste acima o filho 3 passou na frente do 2). Se a ordem importa, **sincronize** com `wait` (seção 3).

## 2.7 Armadilha: o buffer do `printf` é copiado junto

O filho herda **inclusive o buffer da `stdio`** ([[Entrada e Saída (stdio) em C]]). Se houver texto **pendente** (ainda não enviado à tela) no momento do `fork`, **cada processo o imprime**:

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

Um detalhe que **me pegou nos testes** desta própria nota: com a saída indo para um *pipe* ou arquivo, o `stdout` é *totalmente bufferizado*, e **até linhas terminadas em `\n` ficam pendentes**. No exemplo do laço (seção 2.5), sem `fflush`, a linha `[pai] criei o filho 1` saiu **repetida** a cada filho novo, porque cada `fork` copiou o buffer com ela. No terminal isso quase não aparece, porque lá o `stdout` é descarregado a cada `\n`.

Receita: **`fflush(stdout)` antes do `fork`**. E, no filho, termine com **`_exit`** em vez de `exit` quando ele não deve descarregar buffers herdados (o `exit` roda os `atexit` e descarrega a `stdio`; o `_exit` encerra direto: [[stdlib e Utilitários em C]]).

---

# ⏳ 3. `wait` e `waitpid`: esperar o filho e ler como ele terminou

```c
#include <sys/wait.h>
pid_t wait(int *status);                           // espera QUALQUER filho terminar
pid_t waitpid(pid_t pid, int *status, int opcoes); // espera um filho específico
```

O pai chama `waitpid` por **dois motivos**:

1. **Esperar** o filho terminar (a chamada **bloqueia**, ou seja, o pai fica parado até lá).
2. **Recolher** o estado de saída do filho. Sem isso, o filho fica como zumbi (seção 4).

Os argumentos de `waitpid(pid, &status, 0)`:

| Argumento | Significa                                                                                          |
| --------- | -------------------------------------------------------------------------------------------------- |
| `pid`     | qual filho esperar (um PID específico; `-1` = qualquer filho)                                      |
| `&status` | **endereço** de um `int` onde o kernel grava como o filho terminou (`NULL` se você não quer saber) |
| `opcoes`  | `0` = esperar até terminar (`WNOHANG` = não esperar, só consultar)                                 |

`wait(&st)` equivale a `waitpid(-1, &st, 0)`: "espere qualquer filho". O retorno é o **PID do filho recolhido**, ou `-1` se deu erro.

## 3.1 O `status` é um número codificado

O `status` **não é** simplesmente o código de saída. É um número em que **vários dados estão empacotados em bits** ([[Operações com Bits em C]]). Medi dois casos:

```c
pid = fork(); if (pid == 0) _exit(7);   waitpid(pid, &st, 0);   // st = 1792  (0x0700)
pid = fork(); if (pid == 0) abort();    waitpid(pid, &st, 0);   // st = 6     (0x0006)
```

```
terminou com exit(7):          0x0700     bits 8–15 = 0x07  → código de saída 7
                                          bits 0–6  = 0     → nenhum sinal
morto pelo sinal 6 (abort):    0x0006     bits 0–6  = 6     → número do sinal
                                          bits 8–15 = 0     → (não há código de saída)
```

Por isso você **não lê o `status` direto**. Usa **macros** que extraem cada parte:

| Macro             | Pergunta                                             | Medido             |
| ----------------- | ---------------------------------------------------- | ------------------ |
| `WIFEXITED(st)`   | terminou **normalmente** (`exit`/`return`)?          | `1` com `_exit(7)` |
| `WEXITSTATUS(st)` | qual o **código de saída**? (só vale se `WIFEXITED`) | `7`                |
| `WIFSIGNALED(st)` | foi **morto por um sinal**?                          | `1` com `abort()`  |
| `WTERMSIG(st)`    | qual **sinal**? (só vale se `WIFSIGNALED`)           | `6` (`SIGABRT`)    |

Para o `abort()` do filho, o pai viu `WIFEXITED = 0`, `WIFSIGNALED = 1` e `WTERMSIG = 6`; mais em [[Sinais em C]]. O código `0` = sucesso é a mesma convenção de [[Tratamento de Erros em C]].

## 3.2 Esperar todos os filhos

`wait` **sem filhos restantes** devolve `-1` (`errno = ECHILD`). Isso serve para **esperar todos** os filhos num laço, recolhendo **um por volta**:

```c
int st, n = 0;
while (wait(&st) > 0) {                 // > 0: recolheu um filho; -1: não sobrou nenhum
    n++;
    printf("[pai] recolhi um filho, codigo=%d (status bruto=%d)\n", WEXITSTATUS(st), st);
}
printf("[pai] recolhidos: %d\n", n);
```

Aplicado aos 3 filhos da seção 2.5 (que saíam com `_exit(1)`, `_exit(2)`, `_exit(3)`), a saída medida foi:

```
[pai] recolhi um filho, codigo=1 (status bruto=256)
[pai] recolhi um filho, codigo=2 (status bruto=512)
[pai] recolhi um filho, codigo=3 (status bruto=768)
[pai] recolhidos: 3
```

O `status bruto` confirma a codificação: o código 1 virou `256` (`0x100`), o 2 virou `512` (`0x200`) e o 3 virou `768` (`0x300`), ou seja, o código deslocado 8 bits à esquerda. Na quarta volta o `wait` devolveu `-1` e o laço terminou.

---

# 🧟 4. Zumbis e órfãos

## Zumbi

Quando um filho **termina**, ele **não some** na hora: o kernel guarda o **código de saída** até que o pai o leia (com `wait`). Nesse intervalo, o filho é um ***zumbi***: já morreu, não executa mais nada, mas ainda ocupa uma entrada na tabela de processos.

Teste: o filho termina na hora; o pai **dorme 1 segundo sem chamar `wait`**, olha o filho com o comando `ps` e só depois chama `waitpid`:

```c
pid_t pid = fork();
if (pid == 0) _exit(0);                  // filho termina imediatamente
sleep(1);                                // pai ainda NÃO chama wait
// ... ps -o pid,ppid,stat,comm -p <pid> ...     (mostra o filho)
waitpid(pid, NULL, 0);                   // agora recolhe
// ... ps -o pid,ppid,stat,comm -p <pid> ...     (mostra de novo)
```

Saída medida:

```
antes do wait:
  PID  PPID STAT COMMAND
20294 20293 Z    z              ← STAT = Z: ZUMBI (o processo morreu, mas segue na tabela)
depois do wait:
  PID  PPID STAT COMMAND
                                ← sumiu: o wait o recolheu
```

Um programa que cria filhos e **nunca chama `wait`** acumula zumbis ([[Término de Processos]]). Com poucos, é inofensivo; com muitos, esgota a tabela de processos. (Outra forma de recolhê-los é tratar o sinal `SIGCHLD`, que o kernel envia ao pai quando um filho termina: [[Sinais em C]].)

## Órfão

Se o **pai morre antes do filho**, o filho vira **órfão** e é **adotado** pelo processo de PID 1, que passa a ser o novo pai e recolhe o seu fim. Medido: um filho que dormia um segundo enquanto o pai saía viu o seu `getppid()` mudar para `1` ([[Processo raiz (PID 1)]]).

---

# 🔄 5. `exec`: trocar o programa

O `fork` só cria **outra cópia do mesmo programa**. Para rodar **um programa diferente** (o `ls`, o `gcc`), usa-se `exec`.

> 💡 **`exec`:** **substitui** o programa do processo atual por **outro**: carrega o novo código, joga fora o antigo (memória, variáveis, pilha) e começa a executar o `main` do novo. O **PID continua o mesmo**, e os descritores abertos são mantidos (a menos que marcados para fechar no `exec`).

Na analogia do cozinheiro: o `exec` **troca a receita** que ele segue. O cozinheiro (PID, o lugar na cozinha, as portas abertas) é o mesmo, mas a **bancada é limpa** e ele recomeça a partir da primeira linha da receita nova.

```
        ANTES do exec                          DEPOIS do exec

   ┌─────────────────────┐               ┌─────────────────────┐
   │ PID 4322            │               │ PID 4322   (igual)  │
   │ programa: meu_prog  │   ─ exec ─►   │ programa: echo      │
   │ variáveis, pilha... │               │ memória NOVA, vazia │
   │ fd 0,1,2 abertos    │               │ fd 0,1,2 (mantidos) │
   └─────────────────────┘               └─────────────────────┘
```

A consequência decisiva: **se o `exec` dá certo, ele nunca retorna**, porque o código que o chamou **deixou de existir**. Qualquer linha depois só roda se o `exec` **falhou**.

```c
printf("[antes do exec] pid=%d\n", getpid()); fflush(stdout);
execl("/bin/echo", "echo", "ola", "do", "exec", (char *)NULL);   // troca o programa
printf("isto so aparece se o exec falhar\n");                    // só roda se o exec FALHAR
return 1;
```

Saída medida (código de saída `0`, o do `echo`):

```
[antes do exec] pid=20273
ola do exec
```

A linha "isto só aparece..." **não** apareceu: o programa original já tinha sido **substituído** pelo `echo`, que imprimiu `ola do exec` e terminou. Repare no `fflush` antes do `exec`: o `exec` descarta a memória do processo, **incluindo o buffer da `stdio`**, então o texto pendente se perderia.

## Os argumentos do `execl`

```c
execl("/bin/echo", "echo", "ola", "do", "exec", (char *)NULL);
//     └─ caminho ─┘ └argv[0]┘ └────── argv[1], argv[2], argv[3] ──┘ └ fim ┘
```

1. O **primeiro argumento** é o **caminho** do programa a executar.
2. Os seguintes formam o **`argv`** que o novo `main` receberá: o primeiro deles é o `argv[0]` (o **nome** do programa, por convenção), e por isso o `"echo"` aparece **repetido**.
3. A lista **sempre termina em `(char *)NULL`**, porque `execl` aceita quantidade variável de argumentos ([[Funções Variádicas em C]]) e precisa desse marcador para saber onde acabam.

## A família `exec`

Todas fazem a mesma coisa; mudam **como** passar os argumentos e **onde** procurar o programa. As letras do nome dizem o que cada uma faz:

| Letra | Significa | Exemplo |
|---|---|---|
| **`l`** (*list*) | argumentos passados **um a um**, terminando em `NULL` | `execl("/bin/ls", "ls", "-l", NULL)` |
| **`v`** (*vector*) | argumentos num **array** de strings terminado em `NULL` | `execv("/bin/ls", argv)` |
| **`p`** (*path*) | procura o programa nos diretórios do **`PATH`** (não precisa do caminho completo) | `execlp("ls", "ls", "-l", NULL)` |
| **`e`** (*environment*) | recebe também o **ambiente** (variáveis) explícito | `execle(caminho, ..., NULL, envp)` |

As letras se combinam: `execvp(nome, argv)` = vetor + busca no `PATH` (o mais usado quando os argumentos vêm de uma lista montada em tempo de execução).

Se o `exec` **falha** (programa inexistente, sem permissão), ele devolve `-1` com `errno` preenchido, e o código seguinte **roda**. O filho deve então **encerrar** com `_exit(127)`, o código que o shell usa para "comando não encontrado" (medido: `127` para `programa_inexistente`).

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

Por que duas peças e não uma só ("crie um processo novo rodando X")? Porque **entre** o `fork` e o `exec`, o filho ainda é uma cópia do shell e pode **arrumar o ambiente** antes de virar o outro programa. O `exec` **mantém** o que foi arrumado.

## 6.1 Exemplo: como funciona `ls > saida.txt`

Quando você digita `ls -l a.c > saida.txt`, o shell **não** ensina o `ls` a escrever em arquivos. O `ls` sempre escreve no descritor **1** (a saída padrão). Quem faz o desvio é o **filho, antes do `exec`**, com `dup2`:

```c
pid_t pid = fork();
if (pid == 0) {                                              // FILHO
    int fd = open("saida.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);  // (a)
    if (fd < 0) { perror("open"); _exit(1); }
    dup2(fd, 1);                                             // (b)
    close(fd);                                               // (c)
    execlp("ls", "ls", "-l", "a.c", (char *)NULL);           // (d)
    perror("exec"); _exit(127);                              // só se o exec falhou
}
int st; waitpid(pid, &st, 0);                                // PAI espera
printf("[pai] ls terminou com codigo %d\n", WEXITSTATUS(st));
```

**Passo a passo (no filho):**

- **(a) `open`** abre `saida.txt` e devolve um descritor livre, por exemplo `3`.
- **(b) `dup2(fd, 1)`** faz o descritor **1** passar a apontar para o **mesmo arquivo** que o `fd`. Ele fecha o que o 1 apontava antes (o terminal) e o redireciona.
- **(c) `close(fd)`** fecha o `3`, que já não é necessário: o arquivo continua aberto pelo `1`.
- **(d) `execlp`** vira o `ls`, que **herda os descritores**. Quando ele escreve "no stdout" (fd 1), o texto vai para o `saida.txt`, **sem o `ls` saber**.

A tabela de descritores do filho, antes e depois:

| fd | Antes do `dup2` | Depois do `dup2` + `close` |
|---|---|---|
| 0 | teclado | teclado |
| 1 | **terminal** | **`saida.txt`** |
| 2 | terminal | terminal |
| 3 | `saida.txt` | (fechado) |

Resultado medido: na tela só apareceu `[pai] ls terminou com codigo 0`, e o `saida.txt` ficou com a linha do `ls`:

```
-rw-r--r-- 1 root root 301 Dec 26 18:45 /tmp/pr/a.c
```

O mesmo raciocínio vale para os *pipes* de `ls | grep x`: o shell faz `dup2` de cada ponta do *pipe* em 0 ou 1 antes do `exec` ([[Pipes e Sockets em C]]).

## 6.2 Uma função reutilizável (testada)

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

1. `char *const argv[]` é o vetor de argumentos terminado em `NULL`, o mesmo formato do `execvp` (com `argv[0]` = nome do programa).
2. `fork()` cria o filho. O pai recebe o PID; o filho recebe `0`.
3. No **filho** (`pid == 0`), `execvp(argv[0], argv)` troca o processo pelo programa pedido, procurando no `PATH`.
4. Se o `exec` falhar, o filho imprime o erro e sai com **127**.
5. No **pai**, `waitpid` espera o filho e `WIFEXITED`/`WIFSIGNALED` descobrem como ele terminou.
6. A função **devolve** o código de saída do filho; se o filho foi morto por um sinal, devolve o número do sinal **negativo** (para não confundir com um código de saída).

Uso e resultados medidos:

```c
char *a1[] = {"echo", "ola mundo", NULL};         executa(a1);   // imprime "ola mundo", devolve 0
char *a2[] = {"false", NULL};                     executa(a2);   // devolve 1
char *a3[] = {"sh", "-c", "kill -9 $$", NULL};    executa(a3);   // devolve -9 (morto por SIGKILL)
char *a4[] = {"programa_inexistente", NULL};      executa(a4);   // "No such file or directory", devolve 127
```

## 6.3 E o `system()`?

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
| Tratar o `status` como o código de saída | `1792` em vez de `7` | usar as macros `W...` |
| `fork` em laço sem controle | *fork bomb*: esgota o sistema | limitar e recolher os filhos |
| Contar com a ordem pai × filho | resultado varia | sincronizar com `wait` |

---

# ✅ Resumo do Conceito

- **Processo** = programa em execução (a receita sendo seguida), com PID, memória e descritores **próprios**; formam uma **árvore** (pai → filhos), com raiz no PID 1
- **`fork()`** cria uma **cópia** e **retorna duas vezes**: `0` no **filho**, o **PID do filho** no **pai**, `-1` em erro; `if (pid == 0)` separa os caminhos
- Cada `fork` **dobra** os processos que o executam: dois `fork` seguidos dão **4** processos; num laço, o filho precisa dar `_exit` para não multiplicar
- **Memória separada:** o filho altera `global`/`local` (110/101) e o pai segue com 10/1 (*copy-on-write* por baixo); já os **arquivos abertos** são **compartilhados** (mesmo cursor); a ordem de execução pai × filho **não é garantida**
- O filho herda o **buffer da `stdio`**: texto pendente sai **duas vezes**; use `fflush` antes do `fork` e `_exit` no filho
- **`waitpid`** espera o filho e recolhe o código; o `status` é **empacotado em bits** (`exit(7)` → `1792`), então decifre com `WIFEXITED`/`WEXITSTATUS` e `WIFSIGNALED`/`WTERMSIG` (sinal 6 no `abort`); `wait` sem filhos devolve `-1`
- **Zumbi** = filho terminado e **não recolhido** (estado `Z` no `ps`); **órfão** = filho cujo pai morreu, adotado pelo PID 1
- **`exec`** **troca** o programa do processo (mesmo PID, mesmos descritores); se der certo, **não retorna**; família `l`/`v` (argumentos em lista/vetor), `p` (usa `PATH`), `e` (ambiente); lista termina em `(char *)NULL`; falha → `_exit(127)`
- **Padrão do shell:** `fork` + `exec` + `wait`; entre `fork` e `exec` o filho redireciona com `dup2` (é assim que `ls > saida.txt` funciona)
- `system()` = `fork` + `exec sh -c` + `wait` (perigoso com entrada do usuário); `fork`/`execvp` com argumentos separados é seguro

---

# 🔗 Conexões com outras anotações

- [[Processos]], [[O Modelo de Processos]], [[Criação de Processos]], [[Término de Processos]], [[Hierarquia de Processos]] e [[Estados de Processos]] — a teoria de processos
- [[Syscalls para Gerenciamento de Processos]] — `fork`, `waitpid`, `execve` e `exit` como chamadas de sistema
- [[Processo raiz (PID 1)]] — o processo que adota os órfãos
- [[Espaços de Endereçamento]] e [[Memória Virtual]] — por que a memória do filho é separada e como o *copy-on-write* funciona
- [[Interpretador de Comandos Shell]] — o ciclo `fork` + `exec` + `wait` do shell
- [[Chamadas de Sistema em C]] — descritores herdados, posição do arquivo e `dup2`
- [[Entrada e Saída (stdio) em C]] — o buffer que o `fork` duplica
- [[stdlib e Utilitários em C]] — `exit` × `_exit`, `system`
- [[Tratamento de Erros em C]] — códigos de saída e `errno`
- [[Operações com Bits em C]] — o `status` codificado em bits
- [[Funções Variádicas em C]] — por que o `execl` precisa do `NULL` final
- [[Pipes e Sockets em C]] — comunicação entre pai e filho e redirecionamento com `dup2`
- [[Sinais em C]] — `abort`, `kill`, `SIGCHLD` e `WTERMSIG`
- [[Threads em C (pthreads)]] — a alternativa mais leve, com memória **compartilhada**
