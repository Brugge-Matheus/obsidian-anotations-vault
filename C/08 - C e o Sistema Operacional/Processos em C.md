---
tags:
  - c
  - c/sistema-operacional
  - c/processos
source: "Linux man-pages (fork, exec, wait, waitpid, dup2, _exit); POSIX.1-2017; experimentos com gcc 13.3 e glibc em Linux x86-64"
---
# Processos em C

📚 **Referência:** páginas `man 2` do Linux (`fork`, `execve`, `waitpid`, `dup2`), POSIX.1-2017 e experimentos reais com `gcc` 13.3 em Linux x86-64 | Anterior: [[Chamadas de Sistema em C]] | Próxima: [[Threads em C (pthreads)]] | A teoria está em [[Processos]], [[O Modelo de Processos]] e [[Criação de Processos]]

> 🧭 **Como ler esta nota:** em Unix, criar e rodar um programa novo são **duas operações separadas** que se encaixam: **`fork`** (cria uma **cópia** do processo atual) e **`exec`** (troca o programa que a cópia está rodando). A seção 1 define o que é um processo; a seção 2 explica o `fork` **passo a passo** (a parte que mais confunde, porque **uma chamada retorna duas vezes**); a seção 3, o `wait` e o **código de saída** (o que os números significam); a seção 4, os **zumbis**; a seção 5, o `exec`; e a seção 6 junta tudo no padrão que o **shell** usa para rodar qualquer comando. Todos os exemplos foram **compilados e executados**, e a saída mostrada é a medida.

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

## 2.8 Como o filho deve terminar (e o que acontece se esquecer)

O filho precisa **sair do caminho do pai** de alguma forma. As opções:

| Forma | O que acontece |
|---|---|
| **`_exit(n)`** | encerra o processo na hora, com código `n` (seção 2.9) |
| **`exit(n)`** | faz uma "faxina" e depois encerra com código `n` (seção 2.9) |
| **`return n`** no `main` | equivale a `exit(n)` |
| **`exec`** | o filho **vira outro programa**, que terminará por conta própria (seção 5) |
| ser **morto por um sinal** | `abort()`, `kill`, erro de memória (seção 3.3) |

**Se o filho esquecer, ele não fica rodando para sempre.** Ele simplesmente **cai para fora do `if`** e **continua executando o código que vinha depois**, que era pensado para o pai. Só termina quando chega ao fim do `main` (aí o `return` o encerra como a qualquer processo). Teste, **sem** `_exit` no filho:

```c
pid_t pid = fork();
if (pid == 0) {
    printf("[filho %d] trabalho do filho\n", getpid());
    /* esqueci o _exit: o filho CAI para fora do if */
}
printf("[%d] codigo que era so do pai\n", getpid());
if (pid > 0) wait(NULL);
```

Saída medida:

```
[filho 12397] trabalho do filho
[12397] codigo que era so do pai       ← o FILHO executou a parte do pai
[12396] codigo que era so do pai
```

O problema, então, é o **trabalho duplicado** (e, num laço de `fork`, a multiplicação de processos da seção 2.5), não um processo que nunca para. Por isso a regra não é "todo filho precisa chamar `exit`", e sim: **o filho precisa terminar ou virar outro programa antes de alcançar código que é só do pai**.

## 2.9 `exit` × `_exit`: qual a diferença?

Os dois encerram o processo e aceitam o código de saída. A diferença é **o que fazem antes de encerrar**:

| | `exit(n)` (`<stdlib.h>`) | `_exit(n)` (`<unistd.h>`) |
|---|---|---|
| Chama as funções registradas com `atexit` | **sim** | não |
| **Descarrega e fecha** os arquivos da `stdio` (`printf` pendente, `FILE *`) | **sim** | **não** |
| Apaga arquivos criados com `tmpfile` | sim | não |
| Encerra o processo | sim (chamando `_exit` no fim) | **sim, direto**, é a chamada de sistema |

Em palavras: o **`exit` faz a faxina** da biblioteca C e só então chama o `_exit`. O **`_exit` vai direto ao kernel**, sem faxina.

Num processo comum, você quer a faxina (por isso `return` no `main` e `exit` fazem isso). **No filho de um `fork`, a faxina costuma ser indesejada**, porque o filho tem **cópias** do buffer e dos `atexit` do pai. Teste: o pai registra uma função com `atexit` e deixa texto pendente no buffer antes do `fork`; o filho termina com `_exit` num caso e com `exit` no outro.

```c
static void limpeza(void) { printf("[atexit] rodei no pid %d\n", getpid()); }
...
atexit(limpeza);                                          // registrada ANTES do fork
printf("texto pendente no buffer (pid pai=%d)", getpid()); // sem \n: fica no buffer
pid_t pid = fork();
if (pid == 0) { if (usa_exit) exit(0); else _exit(0); }
waitpid(pid, NULL, 0);
printf("\n[pai] fim\n");
```

Saída medida (para um *pipe*):

```
── filho com _exit ──────────────────────────────────────
texto pendente no buffer (pid pai=12380)
[pai] fim
[atexit] rodei no pid 12380                  ← a limpeza rodou UMA vez, no pai

── filho com exit ───────────────────────────────────────
texto pendente no buffer (pid pai=12383)[atexit] rodei no pid 12385   ← o FILHO descarregou a cópia do buffer
texto pendente no buffer (pid pai=12383)                              ← e o pai descarregou a dele: texto DUPLICADO
[pai] fim
[atexit] rodei no pid 12383
```

Com `exit` no filho, o texto pendente saiu **duas vezes** e a função do `atexit` rodou **também no filho** (pid 12385). Com `_exit`, nada disso aconteceu.

**Regra prática:**

- **Filho de `fork`** que não vai fazer `exec`: termine com **`_exit`** (se o filho imprimiu algo que quer garantir, faça `fflush(stdout)` antes).
- **Filho cujo `exec` falhou:** `_exit(127)`.
- **Processo normal** (o programa principal): `return` ou `exit`, que fazem a faxina correta.

---

# ⏳ 3. `wait`, `waitpid` e o código de saída

```c
#include <sys/wait.h>
pid_t wait(int *status);                           // espera UM filho terminar (qualquer um)
pid_t waitpid(pid_t pid, int *status, int opcoes); // espera um filho específico
```

O pai chama uma delas por **dois motivos**:

1. **Esperar** o filho terminar (a chamada **bloqueia**, ou seja, o pai fica parado até lá).
2. **Recolher** o estado de saída do filho. Sem isso, o filho fica como zumbi (seção 4).

Os argumentos de `waitpid(pid, &status, 0)`:

| Argumento | Significa                                                                                          |
| --------- | -------------------------------------------------------------------------------------------------- |
| `pid`     | qual filho esperar (um PID específico; `-1` = qualquer filho)                                      |
| `&status` | **endereço** de um `int` onde o kernel grava como o filho terminou (`NULL` se você não quer saber) |
| `opcoes`  | `0` = esperar até terminar (`WNOHANG` = não esperar, só consultar)                                 |

O retorno é o **PID do filho recolhido**, ou `-1` se deu erro (por exemplo, não há filhos).

## 3.1 `wait` × `waitpid`: nenhum dos dois espera "todos"

| Chamada | Espera por | Volta quando |
|---|---|---|
| `wait(&st)` | **qualquer** filho | o **primeiro** filho terminar |
| `waitpid(pid, &st, 0)` | o filho **`pid`** | **aquele** filho terminar |
| `waitpid(-1, &st, 0)` | qualquer filho | igual ao `wait` |

Cada chamada **recolhe um único filho**. O `wait` **não** espera todos terminarem: volta assim que **o primeiro** termina. Teste: o pai cria um filho **lento** (dorme 2 s, sai com código 2) e um **rápido** (dorme 1 s, sai com código 1) e chama `wait` **sem laço**, três vezes seguidas:

```
criei lento=12393 rapido=12394
wait #1 voltou: pid=12394 codigo=1  (lento? nao)     ← voltou com o RÁPIDO, depois de ~1 s
wait #2 voltou: pid=12393 codigo=2                   ← voltou com o LENTO, depois de ~2 s
wait #3 voltou: -1                                   ← não restam filhos
```

Consequências:

- Com **um filho**, **uma** chamada basta: `wait(NULL);` (como no exemplo da seção 2.7). Não precisa de laço.
- Com **N filhos**, são necessárias **N chamadas**. O laço `while (wait(&st) > 0)` é só a forma mais comum de fazer isso quando você não sabe quantos restam, mas **não é obrigatório**: um `for` de N voltas funciona, e `waitpid` do PID de cada filho (guardados num array) também.
- Use **`waitpid(pid, ...)`** quando precisa do resultado de **um filho em particular**; use **`wait`** quando qualquer um serve (ou quando só há um).

## 3.2 O `status` é um número codificado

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

| Macro | Pergunta | Devolve |
|---|---|---|
| `WIFEXITED(st)` | o processo terminou **por conta própria** (`exit`, `_exit`, `return`)? | verdadeiro/falso |
| `WEXITSTATUS(st)` | qual foi o **código de saída**? (só vale se `WIFEXITED` for verdadeiro) | o código, de 0 a 255 |
| `WIFSIGNALED(st)` | o processo foi **morto por um sinal**? | verdadeiro/falso |
| `WTERMSIG(st)` | qual foi o **sinal**? (só vale se `WIFSIGNALED` for verdadeiro) | o número do sinal |

## 3.3 Duas formas de terminar: código de saída × sinal

Aqui está a pergunta que realmente importa, e a sua leitura está certa: **primeiro** descobre-se **como** o processo terminou, e **só depois** se olha o número, que tem **significado diferente** em cada caso.

| Como terminou | Quem decidiu o número | Macros | Exemplo |
|---|---|---|---|
| **Por conta própria** (`exit`, `_exit`, `return`) | **o programador**: o código que ele escolheu | `WIFEXITED` → `WEXITSTATUS` | `_exit(6)` → código **6** |
| **Morto por um sinal** (`abort()`, `kill`, erro de memória) | **o sistema**: o número do sinal | `WIFSIGNALED` → `WTERMSIG` | `abort()` → sinal **6** (`SIGABRT`) |

Medido, com o mesmo número 6 nos dois casos e outros finais:

```
_exit(6)       bruto=0x0600  saiu normal, codigo=6
abort()        bruto=0x0006  morto por sinal 6
*NULL = 1      bruto=0x000b  morto por sinal 11          (SIGSEGV: acesso inválido à memória)
```

O **`6` do `_exit(6)` e o `6` do `abort()` não têm nada a ver um com o outro**: um é um código escolhido por quem escreveu o filho; o outro é o número do sinal `SIGABRT`, escolhido pelo sistema. Estão em campos diferentes do `status` (`0x0600` × `0x0006`), e é por isso que o pai **precisa testar `WIFEXITED`/`WIFSIGNALED` antes** de ler o número. Já os `1` que aparecem em tabelas anteriores (como `WIFSIGNALED = 1`) são **verdadeiro**, e não um código. Sinais em detalhe: [[Sinais em C]].

## 3.4 Que número usar no código de saída?

Para o **código de saída**, o sistema só garante duas coisas: ele é um número de **0 a 255** e o pai o recebe. O **significado** é uma **convenção**.

- Só cabem **8 bits**: valores fora da faixa são cortados. Medido: `_exit(300)` virou **44** (300 − 256) e `_exit(-1)` virou **255**.
- A convenção universal: **`0` = sucesso** e **diferente de zero = falha** (é o que `if`/`&&` do shell usam).
- A linguagem C padroniza **só duas constantes**, em `<stdlib.h>`: **`EXIT_SUCCESS`** (valor `0`) e **`EXIT_FAILURE`** (valor `1`, medido).
- **Além disso, o significado é seu.** Se o seu programa precisa distinguir tipos de falha, você **define os seus códigos e os documenta**. É o mesmo princípio dos códigos de erro de [[Tratamento de Erros em C]].

Um exemplo completo e testado, em que o filho avisa **por que** falhou e o pai reage de acordo:

```c
enum { OK = 0, ERRO_USO = 2, ERRO_ARQUIVO = 3, ERRO_REDE = 4 };   // os NOSSOS códigos

pid_t pid = fork();
if (pid == 0) {
    FILE *f = fopen("nao_existe.txt", "r");
    if (!f) _exit(ERRO_ARQUIVO);              // o filho informa o MOTIVO da falha
    fclose(f);
    _exit(OK);
}
int st; waitpid(pid, &st, 0);
if (WIFEXITED(st)) {                          // terminou por conta própria: olha o código
    switch (WEXITSTATUS(st)) {
        case OK:           printf("[pai] filho terminou bem\n"); break;
        case ERRO_ARQUIVO: printf("[pai] filho nao achou o arquivo\n"); break;
        default:           printf("[pai] filho falhou com codigo %d\n", WEXITSTATUS(st));
    }
} else if (WIFSIGNALED(st)) {                 // foi morto: olha o sinal
    printf("[pai] filho foi MORTO pelo sinal %d\n", WTERMSIG(st));
}
```

Passo a passo: o filho tenta abrir um arquivo inexistente; como falhou, sai com `ERRO_ARQUIVO` (3); o pai testa **primeiro** `WIFEXITED` (terminou por conta própria) e então usa um `switch` sobre o código. Saída medida: `[pai] filho nao achou o arquivo`.

**Convenções que já existem** (úteis para o seu programa conversar com o resto do sistema):

| Código | Significado | Origem |
|---|---|---|
| `0` | sucesso | universal |
| `1` | falha genérica (o `grep` usa `1` para "não encontrou": medido) | `EXIT_FAILURE` |
| `64` a `78` | erros comuns de ferramentas (`EX_USAGE` = 64, `EX_DATAERR` = 65, `EX_NOINPUT` = 66, `EX_UNAVAILABLE` = 69...) | cabeçalho `<sysexits.h>` (existe no ambiente de teste) |
| `127` | comando **não encontrado** (medido) | convenção do shell |
| `128 + n` | o processo foi **morto pelo sinal `n`** (medido: `kill -9` → `137`) | convenção do **shell** para a variável `$?` |

O último item vale para o **shell**, que precisa caber tudo num único número (`$?`). No seu programa em C, com `waitpid`, você enxerga a diferença **direto** (`WIFEXITED` × `WIFSIGNALED`) e não precisa dessa conversão.

## 3.5 Esperar todos os filhos

`wait` **sem filhos restantes** devolve `-1` (`errno = ECHILD`). Isso permite o laço que recolhe **um filho por volta** até acabarem:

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

**O pai é obrigado a chamar `wait`?** O compilador e o sistema não obrigam, mas é **a prática correta**. Sem `wait`, o filho fica zumbi **até o pai terminar**; quando o pai termina, os zumbis são herdados pelo PID 1, que os recolhe. Por isso, em um programa **curto**, esquecer o `wait` é quase inofensivo. Em um programa **longo** (um servidor, um shell) que cria filhos o tempo todo, os zumbis **se acumulam** até esgotar a tabela de processos. Regra: **todo pai de longa duração deve recolher os seus filhos**.

## Órfão

Se o **pai morre antes do filho**, o filho **não morre junto**: ele continua rodando normalmente, vira **órfão** e é **adotado** pelo processo de PID 1, que passa a ser o novo pai e recolhe o seu fim. Medido: um filho que dormia um segundo enquanto o pai saía viu o seu `getppid()` mudar para `1` ([[Processo raiz (PID 1)]]).

---

# 🔄 5. `exec`: trocar o programa

O `fork` só cria **outra cópia do mesmo programa**. Para rodar **um programa diferente** (o `ls`, o `gcc`, um programa seu), usa-se `exec`.

> 💡 **`exec`:** **substitui** o programa do processo atual por **outro**: carrega o novo código, joga fora o antigo (memória, variáveis, pilha) e começa a executar o `main` do novo. É o **mesmo processo** (mesmo PID), só que **rodando outro programa**.

Na analogia do cozinheiro: o `exec` **troca a receita** que ele segue. O cozinheiro (PID, portas abertas) é o mesmo, mas a bancada é limpa e ele recomeça da primeira linha da receita nova.

```
        ANTES do exec                          DEPOIS do exec

   ┌─────────────────────┐               ┌─────────────────────┐
   │ PID 4322            │               │ PID 4322   (igual)  │
   │ programa: meu_prog  │   ─ exec ─►   │ programa: echo      │
   │ variáveis, pilha... │               │ memória NOVA, vazia │
   │ fd 0,1,2 abertos    │               │ fd 0,1,2 (mantidos) │
   └─────────────────────┘               └─────────────────────┘
```

## 5.1 Como vamos testar: dois programas

Para **ver** o que o `exec` faz, usamos **dois programas** que trabalham juntos:

| Programa | Papel |
|---|---|
| **`chamador`** | o programa **que chama o `exec`**. Você o executa, ele imprime o seu PID e faz `exec` para o `mostra` |
| **`mostra`** | o programa **que é lançado pelo `exec`**. Ele só **imprime o que recebeu** (PID, argumentos, variáveis de ambiente, descritores abertos) |

```
$ ./chamador execl                 você digita isto no shell
      │
      │   o processo roda o programa "chamador"            (PID 10472)
      ▼
   execl("./mostra", ...)          o chamador pede ao sistema para trocar de programa
      │
      │   o MESMO processo agora roda o programa "mostra"   (PID 10472, igual)
      ▼
   o "mostra" imprime o que recebeu e termina
```

O programa **`mostra`** (o que recebe):

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <fcntl.h>

extern char **environ;                       // lista de variáveis de ambiente do processo

int main(int argc, char *argv[]) {
    printf("[mostra] pid=%d\n", getpid());
    printf("[mostra] argc=%d\n", argc);
    for (int i = 0; i < argc; i++)
        printf("[mostra]   argv[%d] = \"%s\"\n", i, argv[i]);

    const char *v = getenv("MEU_VAR");
    printf("[mostra] MEU_VAR = %s\n", v ? v : "(nao definida)");

    int n = 0;
    for (char **e = environ; *e != NULL; e++) n++;
    printf("[mostra] variaveis de ambiente recebidas: %d\n", n);

    if (fcntl(3, F_GETFD) != -1) printf("[mostra] fd 3: ABERTO (herdado)\n");
    else                         printf("[mostra] fd 3: fechado\n");
    return 0;
}
```

O que ele faz, por blocos: (1) imprime o **PID** do processo; (2) imprime o **`argc`** e cada **`argv[i]`**, ou seja, os argumentos que o `exec` entregou ([[Funções em C]]: `argc` e `argv`); (3) lê a variável de ambiente **`MEU_VAR`** com `getenv` e imprime o valor, ou `(nao definida)`; (4) **conta** quantas variáveis de ambiente recebeu, percorrendo a lista `environ` até o `NULL`; (5) testa se o **descritor 3** está aberto: o `fcntl(3, F_GETFD)` devolve `-1` quando o descritor não existe.

O programa **`chamador`** (o que chama o `exec`):

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>
#include <fcntl.h>
#include <unistd.h>

int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "uso: %s <variante>\n", argv[0]);
        return 1;
    }
    const char *modo = argv[1];

    printf("[chamador] pid=%d, variante=%s\n", getpid(), modo);
    fflush(stdout);                                   // esvazia o buffer ANTES do exec

    char *vetor[]    = {"mostra", "x", "y", NULL};    // argumentos em array (para o execv)
    char *ls_args[]  = {"ls", "-d", "/tmp", NULL};
    char *ambiente[] = {"MEU_VAR=ola", NULL};         // ambiente em array (para o 'e')

    if (strcmp(modo, "execl") == 0) {
        execl("./mostra", "mostra", "a", "b", (char *)NULL);
    } else if (strcmp(modo, "execv") == 0) {
        execv("./mostra", vetor);
    } else if (strcmp(modo, "execlp") == 0) {
        execlp("echo", "echo", "oi", "do", "PATH", (char *)NULL);
    } else if (strcmp(modo, "execvp") == 0) {
        execvp("ls", ls_args);
    } else if (strcmp(modo, "execle") == 0) {
        execle("./mostra", "mostra", (char *)NULL, ambiente);
    } else if (strcmp(modo, "execve") == 0) {
        execve("./mostra", vetor, ambiente);
    } else if (strcmp(modo, "argv0") == 0) {
        execl("./mostra", "QUALQUER-NOME", "a", (char *)NULL);
    } else if (strcmp(modo, "semcaminho") == 0) {
        execl("echo", "echo", "oi", (char *)NULL);    // sem caminho e sem 'p': vai falhar
    } else if (strcmp(modo, "herda") == 0) {
        open("/dev/null", O_RDONLY);                  // abre um arquivo: recebe o descritor 3
        setenv("MEU_VAR", "valor-do-chamador", 1);    // define uma variável de ambiente
        execl("./mostra", "mostra", (char *)NULL);
    } else if (strcmp(modo, "buffer") == 0) {
        printf("texto pendente SEM flush");           // fica no buffer, nada saiu ainda
        execl("./mostra", "mostra", (char *)NULL);
    } else {
        fprintf(stderr, "variante desconhecida: %s\n", modo);
        return 1;
    }

    // Só chega aqui se o exec FALHOU (quando dá certo, este código deixou de existir)
    printf("[chamador] o exec FALHOU: %s (errno=%d)\n", strerror(errno), errno);
    return 1;
}
```

O que ele faz, por blocos:

1. **Recebe a variante** pela linha de comando (`argv[1]`) e a guarda em `modo`: `./chamador execl`, `./chamador execv` etc. Cada variante é **um `exec` diferente** que queremos comparar.
2. **Imprime o PID** e faz `fflush(stdout)`. O `fflush` é necessário porque o `exec` descarta o buffer da `stdio` (seção 5.2).
3. **Prepara os arrays** que algumas variantes precisam: `vetor` (argumentos para o `execv`), `ls_args` (argumentos para o `ls`) e `ambiente` (variáveis para as versões com `e`).
4. A cadeia de **`if ... else if`** escolhe **uma** chamada `exec` conforme o `modo`. Cada ramo é uma variante que veremos na seção 5.4.
5. As últimas linhas, depois da cadeia, **só são executadas se o `exec` falhou** (quando dá certo, este código deixou de existir).

Para compilar e rodar:

```
gcc -o mostra mostra.c
gcc -o chamador chamador.c
./chamador execl          ← troque "execl" pela variante desejada
```

Todas as saídas das próximas seções vieram **desses dois programas**, executados assim. Os PIDs e o **número de variáveis de ambiente** (249 aqui) mudam de máquina para máquina.

## 5.2 O que muda e o que continua igual

No ramo `herda`, o `chamador` faz três coisas **antes** do `exec`: abre um arquivo (`/dev/null`, que recebe o descritor **3**), define a variável de ambiente `MEU_VAR` e então chama o `exec`:

```c
open("/dev/null", O_RDONLY);                  // abre um arquivo: recebe o descritor 3
setenv("MEU_VAR", "valor-do-chamador", 1);    // define uma variável de ambiente
execl("./mostra", "mostra", (char *)NULL);
```

Saída de `./chamador herda`:

```
[chamador] pid=10480, variante=herda
[mostra] pid=10480                              ← MESMO pid: o processo é o mesmo
[mostra] argc=1
[mostra]   argv[0] = "mostra"
[mostra] MEU_VAR = valor-do-chamador            ← a variável de ambiente PASSOU
[mostra] variaveis de ambiente recebidas: 250   ← 249 do shell + a MEU_VAR
[mostra] fd 3: ABERTO (herdado)                 ← o arquivo aberto PASSOU
```

Compare com `./chamador execl`, em que o `chamador` não abriu nada nem definiu variável: o `mostra` mostrou `MEU_VAR = (nao definida)`, `249` variáveis e `fd 3: fechado`.

| Item | Depois do `exec` |
|---|---|
| **PID** | **igual** (mesmo processo) |
| **Descritores abertos** (arquivos, *pipes*, o terminal) | **mantidos** (a menos que marcados com `FD_CLOEXEC`) |
| **Variáveis de ambiente** | **mantidas** (no `execl`, `execv`, `execlp`, `execvp`) |
| **Diretório atual** | mantido |
| **Código e variáveis do C** (`int x`, arrays, *heap*, pilha) | **perdidos**: o programa antigo deixa de existir |
| **Buffer da `stdio`** (texto pendente do `printf`) | **perdido** |

O último item é o que costuma pegar. No ramo `buffer`, o `chamador` escreve um texto **sem** `fflush` e faz o `exec` em seguida:

```c
printf("texto pendente SEM flush");           // fica no buffer, nada saiu ainda
execl("./mostra", "mostra", (char *)NULL);
```

Saída de `./chamador buffer | cat` (saída para um *pipe*, que é o caso em que o buffer não é descarregado sozinho):

```
[chamador] pid=10481, variante=buffer
[mostra] pid=10481
...
```

O `texto pendente SEM flush` **não apareceu**. O `exec` jogou fora a memória do `chamador`, incluindo o buffer. Por isso, **faça `fflush(stdout)` antes de qualquer `exec`** (como o `chamador` faz logo no começo), e antes do `fork`, como já vimos.

## 5.3 Se der certo, não volta. Se falhar, volta com `-1`

Quando o `exec` **dá certo**, o código que o chamou **deixou de existir**, então a linha seguinte nunca executa (por isso o `chamador` não imprime nada depois dos exemplos que funcionam). Quando **falha**, o programa antigo **continua vivo** e o `exec` devolve `-1`, com `errno` preenchido, e o programa cai nas últimas linhas do `chamador`. No ramo `semcaminho`, o `exec` usa um nome **sem caminho** e sem a letra `p`:

```c
execl("echo", "echo", "oi", (char *)NULL);     // "echo" sem caminho: o execl NÃO procura no PATH
```

Saída de `./chamador semcaminho`:

```
[chamador] pid=10479, variante=semcaminho
[chamador] o exec FALHOU: No such file or directory (errno=2)
```

Por isso o código depois do `exec` serve **só para tratar a falha** (e, no filho de um `fork`, terminar com `_exit(127)`).

## 5.4 Como ler o nome: `exec` + letras

Todas as variantes fazem a mesma coisa: **trocam o programa**. As letras do nome dizem **como você passa os argumentos** e **como o programa é encontrado**:

| Letra | Significa | Efeito |
|---|---|---|
| **`l`** (*list*) | argumentos **um a um** na chamada, terminando em `NULL` | você escreve os argumentos no código |
| **`v`** (*vector*) | argumentos num **array** de strings terminado em `NULL` | você monta a lista em tempo de execução |
| **`p`** (*path*) | procura o programa nos diretórios do **`PATH`** | você pode dizer só `"ls"`, não `"/bin/ls"` |
| **`e`** (*environment*) | você passa o **ambiente** (variáveis) explicitamente | só as variáveis que você der chegam ao programa |

Cada variante abaixo mostra **a linha do `chamador`** que a executa, o **comando** e a **saída** (já sem a primeira linha `[chamador] pid=...`).

**`execl`: lista de argumentos, caminho completo.** Comando: `./chamador execl`

```c
execl("./mostra", "mostra", "a", "b", (char *)NULL);
```
```
[mostra] argc=3
[mostra]   argv[0] = "mostra"
[mostra]   argv[1] = "a"
[mostra]   argv[2] = "b"
[mostra] MEU_VAR = (nao definida)
[mostra] variaveis de ambiente recebidas: 249
[mostra] fd 3: fechado
```

O `mostra` recebeu **3 argumentos**: o nome (`mostra`) e os dois que você listou.

**`execv`: array de argumentos, caminho completo.** Comando: `./chamador execv`

```c
char *vetor[] = {"mostra", "x", "y", NULL};     // (declarado no começo do chamador)
execv("./mostra", vetor);
```
```
[mostra] argc=3
[mostra]   argv[0] = "mostra"
[mostra]   argv[1] = "x"
[mostra]   argv[2] = "y"
...
```

O resultado é igual ao do `execl`; muda só **como** os argumentos são entregues: num array pronto, em vez de um a um. Use o `v` quando a lista **não é fixa** (por exemplo, vem das palavras que o usuário digitou).

**`execlp` e `execvp`: procuram o programa no `PATH`.** Comandos: `./chamador execlp` e `./chamador execvp`

```c
execlp("echo", "echo", "oi", "do", "PATH", (char *)NULL);
char *ls_args[] = {"ls", "-d", "/tmp", NULL};     // (declarado no começo do chamador)
execvp("ls", ls_args);
```
```
oi do PATH          ← saída do programa "echo", lançado pelo execlp
/tmp                ← saída do programa "ls", lançado pelo execvp
```

Aqui basta o **nome** (`"echo"`, `"ls"`): o sistema procura nos diretórios do `PATH`, como o shell faz. Sem o `p` (como no ramo `semcaminho` da seção 5.3), o nome sem caminho **falha**. Note que quem imprimiu foram `echo` e `ls`, programas do sistema; o `mostra` nem foi usado.

**`execle` e `execve`: você define o ambiente.** Comandos: `./chamador execle` e `./chamador execve`

```c
char *ambiente[] = {"MEU_VAR=ola", NULL};     // (declarado no começo do chamador)
execle("./mostra", "mostra", (char *)NULL, ambiente);     // atenção: o ambiente vem DEPOIS do NULL
execve("./mostra", vetor, ambiente);                      // vetor de argumentos + ambiente
```
```
[mostra] argc=1                                     (execle)
[mostra] MEU_VAR = ola
[mostra] variaveis de ambiente recebidas: 1         ← só UMA, em vez das 249 do chamador
```

Com o `e`, o programa novo recebe **somente** as variáveis do array: as outras 249 **não** passam (inclusive o `PATH`). Use quando precisa de um ambiente **controlado** (por segurança, ou para dar uma variável específica). O `execve` fez o mesmo (`argc=3` com `x` e `y`, e `MEU_VAR = ola`). Ele é a chamada de sistema "de verdade" (vetor + ambiente); as demais são atalhos da biblioteca C que acabam chamando-a ([[Syscalls para Gerenciamento de Processos]]).

**O `argv[0]` é só um nome.** Comando: `./chamador argv0`

```c
execl("./mostra", "QUALQUER-NOME", "a", (char *)NULL);
```
```
[mostra] argc=2
[mostra]   argv[0] = "QUALQUER-NOME"
[mostra]   argv[1] = "a"
```

O primeiro argumento (`"./mostra"`) diz **qual arquivo executar**; o `argv[0]` é só o **nome que o programa vai ver**. Por convenção, repete-se o nome do programa (daí o `"echo"` duplicado em `execlp("echo", "echo", ...)`).

## 5.5 Qual usar?

| Sua situação | Use |
|---|---|
| Argumentos **fixos**, você sabe o **caminho completo** | `execl("/bin/ls", "ls", "-l", NULL)` |
| Argumentos fixos, programa **pelo nome** (`ls`, `gcc`) | `execlp("ls", "ls", "-l", NULL)` |
| Argumentos **montados em tempo de execução** (array) | `execv` (caminho completo) ou **`execvp`** (pelo nome) |
| Precisa **controlar as variáveis de ambiente** | `execle` ou `execve` |

Na dúvida, **`execvp`**: aceita o nome do programa e uma lista montada em tempo de execução, e é o que a função `executa` da seção 6.2 usa.

## 5.6 Regras

1. A lista de argumentos **sempre termina em `(char *)NULL`**. O `execl` aceita quantidade variável de argumentos ([[Funções Variádicas em C]]) e precisa desse marcador para saber onde acabam. No `execv`, o `NULL` é o último elemento do array.
2. O primeiro argumento depois do caminho é o **`argv[0]`** (o nome do programa).
3. Nas variantes com `e`, o ambiente é o **último** argumento, depois do `NULL`.
4. Se o `exec` falha, devolve `-1` com `errno`; o filho deve **encerrar** com `_exit(127)`, o código que o shell usa para "comando não encontrado".

## 5.7 `exec` sem `fork`: quando faz sentido

Nos exemplos acima, o `chamador` chamou o `exec` **sozinho**, sem `fork`: por isso o `chamador` **desapareceu** e o processo virou o `mostra`. Isso serve para programas cujo único trabalho é **preparar o ambiente e passar a vez** a outro. Se você precisa **continuar rodando depois**, use `fork` + `exec` + `wait`: o filho vira o outro programa, e o pai segue vivo, como a seção 6 mostra.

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
| `execl("ls", ...)` sem caminho e sem `p` | `exec` falha (`ENOENT`) | usar `execlp`/`execvp`, ou o caminho completo |
| Esperar que `execle`/`execve` **herdem** as variáveis | o programa novo recebe só o que você passou (sem `PATH`) | passar o ambiente completo, ou usar as variantes sem `e` |
| Texto pendente no `printf` antes do `exec` | o texto **some** (o buffer é descartado) | `fflush(stdout)` antes do `exec` |
| Ler `WEXITSTATUS` sem `WIFEXITED` | valor sem sentido | testar a macro antes |
| Tratar o `status` como o código de saída | `1792` em vez de `7` | usar as macros `W...` |
| Achar que `wait` espera **todos** os filhos | o pai segue quando só o primeiro terminou | uma chamada por filho (laço ou `waitpid` de cada PID) |
| Filho sem `_exit` | cai para fora do `if` e executa o código do pai | `_exit`, `return` ou `exec` no filho |
| `exit` no filho de um `fork` | buffer e `atexit` do pai rodam de novo no filho | `_exit` (e `fflush` antes, se precisar) |
| Ler `WEXITSTATUS` num processo morto por sinal | número sem sentido (o código não existe) | testar `WIFEXITED` antes e `WIFSIGNALED` no outro caso |
| `fork` em laço sem controle | *fork bomb*: esgota o sistema | limitar e recolher os filhos |
| Contar com a ordem pai × filho | resultado varia | sincronizar com `wait` |

---

# ✅ Resumo do Conceito

- **Processo** = programa em execução (a receita sendo seguida), com PID, memória e descritores **próprios**; formam uma **árvore** (pai → filhos), com raiz no PID 1
- **`fork()`** cria uma **cópia** e **retorna duas vezes**: `0` no **filho**, o **PID do filho** no **pai**, `-1` em erro; `if (pid == 0)` separa os caminhos
- Cada `fork` **dobra** os processos que o executam: dois `fork` seguidos dão **4** processos; num laço, o filho precisa dar `_exit` para não multiplicar
- **Memória separada:** o filho altera `global`/`local` (110/101) e o pai segue com 10/1 (*copy-on-write* por baixo); já os **arquivos abertos** são **compartilhados** (mesmo cursor); a ordem de execução pai × filho **não é garantida**
- O filho herda o **buffer da `stdio`**: texto pendente sai **duas vezes**; use `fflush` antes do `fork` e `_exit` no filho
- O filho deve **terminar ou virar outro programa** antes de alcançar o código do pai; se esquecer, **não roda para sempre**, mas **cai para fora do `if`** e executa o que era do pai
- **`exit`** faz a faxina da biblioteca C (`atexit`, descarrega a `stdio`) e chama **`_exit`**, que vai direto ao kernel; no filho de um `fork`, use **`_exit`** para não duplicar buffers e `atexit` do pai
- **`wait`** recolhe **um** filho (o primeiro a terminar), **`waitpid`** um filho específico; nenhum espera "todos": com N filhos, N chamadas (o laço `while (wait(&st) > 0)` é só a forma comum)
- O `status` é **empacotado em bits** (`exit(7)` → `1792`); descubra **como** terminou (`WIFEXITED` × `WIFSIGNALED`) e **só então** leia o número: `WEXITSTATUS` (código **escolhido pelo programador**) ou `WTERMSIG` (sinal **escolhido pelo sistema**); `wait` sem filhos devolve `-1`
- **Código de saída:** de 0 a 255 (`_exit(300)` → 44); `0` = sucesso; a linguagem só padroniza `EXIT_SUCCESS` (0) e `EXIT_FAILURE` (1); o resto é **convenção sua** (documente) ou do sistema (`127` = não encontrado, `128+n` no shell = morto pelo sinal `n`, `<sysexits.h>`)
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
