---
tags:
  - c
  - c/sistema-operacional
  - c/sinais
source: "POSIX.1-2017 (signal.h, sigaction, kill, raise, alarm); páginas man signal(7), sigaction(2), signal-safety(7); experimentos com gcc 13.3 e glibc em Linux x86-64"
---
# Sinais em C

📚 **Referência:** `man 7 signal`, `man 2 sigaction`, `man 7 signal-safety`, POSIX.1-2017 e experimentos reais com `gcc` 13.3 em Linux x86-64 | Anterior: [[Threads em C (pthreads)]] | Próxima: [[Pipes e Sockets em C]] | Os sinais complementam [[Processos em C]]

> 🧭 **Como ler esta nota:** um sinal é um aviso que chega ao programa sem ele pedir, como o `Ctrl+C`. A seção 1 apresenta os sinais, a 2 mostra como enviar, a 3 como reagir, a 4 o que é proibido fazer na reação, a 5 o uso mais importante (encerrar com cuidado) e a 6 os casos especiais. Cada exemplo é um programa completo: salve como `teste.c` e rode com `gcc -Wall teste.c -o teste && ./teste`.

---

# 🔔 1. O que é um sinal

> 💡 **Sinal:** um aviso curto enviado a um processo. Ele leva só um **número**, sem dados, e pode chegar a **qualquer momento**.

É a **campainha** tocando enquanto você cozinha: você para, atende e volta para o fogão. A função que "atende" se chama **tratador** (*handler*).

| Sinal         | Nº  | Quando chega                             | Se você não fizer nada   |
| ------------- | --- | ---------------------------------------- | ------------------------ |
| **`SIGINT`**  | 2   | `Ctrl+C`                                 | o programa termina       |
| **`SIGTERM`** | 15  | alguém pede para encerrar (`kill <pid>`) | termina                  |
| **`SIGKILL`** | 9   | alguém força o fim (`kill -9 <pid>`)     | termina, **sem escolha** |
| **`SIGSEGV`** | 11  | acesso inválido à memória                | termina                  |
| `SIGABRT`     | 6   | o programa chamou `abort()`              | termina                  |
| `SIGALRM`     | 14  | o alarme venceu                          | termina                  |
| `SIGPIPE`     | 13  | escreveu num *pipe* sem leitor           | termina                  |
| `SIGCHLD`     | 17  | um filho terminou                        | nada                     |
| `SIGUSR1`     | 10  | livre, para o que você quiser            | termina                  |

Use sempre os **nomes**: os números mudam entre sistemas.

## As funções desta nota

| Função          | O que faz                    | Sintaxe                         | Retorna                                  |
| --------------- | ---------------------------- | ------------------------------- | ---------------------------------------- |
| **`kill`**      | envia um sinal a um processo | `kill(pid, SIGTERM);`           | `0`, ou `-1`                             |
| **`raise`**     | envia a si mesmo             | `raise(SIGUSR1);`               | `0`, ou outro valor se falhar            |
| **`alarm`**     | agenda um `SIGALRM`          | `alarm(5);`                     | segundos que faltavam do alarme anterior |
| **`pause`**     | dorme até chegar um sinal    | `pause();`                      | `-1`, depois que um tratador rodou       |
| **`sigaction`** | define como reagir           | `sigaction(SIGINT, &sa, NULL);` | `0`, ou `-1`                             |
| **`signal`**    | forma antiga e curta         | `signal(SIGINT, SIG_IGN);`      | a reação anterior, ou `SIG_ERR`          |

`alarm` e `pause` vêm de `<unistd.h>`; as outras, de `<signal.h>`.

---

# 📤 2. Enviar um sinal

Apesar do nome, `kill` não mata: **envia um sinal**. O processo só morre se essa for a reação dele.

```c
#include <stdio.h>
#include <signal.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return 1; }

    if (pid == 0) {
        pause();                              // o filho dorme até chegar um sinal
        _exit(0);
    }

    sleep(1);
    kill(pid, SIGTERM);                       // o pai pede que ele termine

    int st;
    waitpid(pid, &st, 0);
    if (WIFSIGNALED(st))
        printf("o filho morreu pelo sinal %d\n", WTERMSIG(st));
    return 0;
}
```

O pai espera um segundo, para o filho já estar dormindo no `pause`, e envia o `SIGTERM`. Depois recolhe o filho e pergunta como ele terminou ([[Processos em C]], `WIFSIGNALED`):

```
o filho morreu pelo sinal 15
```

No terminal, o equivalente é `kill 1234`, que envia `SIGTERM` ao processo 1234.

---

# 🪝 3. Reagir a um sinal

Há três reações possíveis:

| Reação      | Sintaxe                          | Efeito                 |
| ----------- | -------------------------------- | ---------------------- |
| **padrão**  | `signal(SIGTERM, SIG_DFL);`      | a da tabela da seção 1 |
| **ignorar** | `signal(SIGTERM, SIG_IGN);`      | o sinal é descartado   |
| **tratar**  | `sigaction(SIGTERM, &sa, NULL);` | roda uma função sua    |

## 3.1 A `struct sigaction`: a ficha com as instruções

Para dizer ao sistema como reagir, você preenche uma **ficha** e a entrega à função `sigaction`. Essa ficha é uma struct ([[Structs em C]]) que **já vem pronta** em `<signal.h>`. Por isso você a usa sem nunca tê-la criado. Simplificada, ela é assim:

```c
struct sigaction {
    void     (*sa_handler)(int);    // qual função chamar
    sigset_t   sa_mask;             // quais sinais segurar enquanto ela roda
    int        sa_flags;            // opções extras
};
```

| Campo | O que você põe | Sintaxe | Se deixar zerado |
|---|---|---|---|
| **`sa_handler`** | o nome da sua função, ou `SIG_IGN`, ou `SIG_DFL` | `sa.sa_handler = trata;` | reação padrão |
| **`sa_mask`** | outros sinais que devem esperar o tratador acabar | `sigaddset(&sa.sa_mask, SIGTERM);` | só o próprio sinal espera |
| **`sa_flags`** | opções somadas com `\|` | `sa.sa_flags = SA_RESTART;` | nenhuma opção |

Na maioria dos programas, você só preenche o **`sa_handler`** e deixa o resto zerado. (`SA_RESTART` aparece na seção 6.2.)

**O nome confunde porque há duas coisas chamadas `sigaction`:** a **struct** (a ficha) e a **função** (quem recebe a ficha). A palavra `struct` na frente mostra qual é qual:

```c
struct sigaction sa = {0};         // STRUCT: cria uma ficha chamada "sa"
sa.sa_handler = trata;             //         preenche um campo
sigaction(SIGUSR1, &sa, NULL);     // FUNÇÃO: entrega a ficha ao sistema
```

**E o `= {0}`?** Uma variável local nasce com lixo da memória. O `= {0}` cria a ficha com **todos os campos zerados**. Sem ele, `sa_mask` e `sa_flags` teriam valores aleatórios, e o programa poderia se comportar de forma estranha.

Os três argumentos da função:

| Argumento | O que é |
|---|---|
| `SIGUSR1` | para qual sinal vale a ficha |
| `&sa` | o endereço da ficha preenchida |
| `NULL` | onde guardar a ficha **anterior**, se você quiser restaurá-la depois; `NULL` = não preciso |

## 3.2 Um programa completo

```c
#include <stdio.h>
#include <signal.h>

static volatile sig_atomic_t recebido = 0;    // ① a "bandeira"

static void trata(int sinal) {                // ② o tratador
    recebido = sinal;
}

int main(void) {
    struct sigaction sa = {0};                // ③ ficha zerada
    sa.sa_handler = trata;                    // ④ qual função chamar
    if (sigaction(SIGUSR1, &sa, NULL) == -1) { perror("sigaction"); return 1; }   // ⑤

    printf("antes:  %d\n", recebido);
    raise(SIGUSR1);                           // ⑥ manda o sinal para si mesmo
    printf("depois: %d\n", recebido);
    return 0;
}
```

- **①** Uma variável global que o tratador muda e o `main` lê. A seção 4.1 explica cada palavra dessa declaração.
- **②** O tratador é uma função comum. Ela **sempre** recebe um `int` (o número do sinal) e não devolve nada.
- **③** e **④** Cria a ficha e diz qual função chamar. É `trata`, **sem parênteses**: estamos entregando a função, não chamando ([[Funções e Ponteiros em C]]).
- **⑤** Entrega a ficha: "quando chegar `SIGUSR1`, chame `trata`". Nada roda ainda.
- **⑥** O sinal chega: o `main` é interrompido, o sistema chama `trata(10)`, e o `main` continua da linha seguinte.

```
antes:  0
depois: 10
```

Repare que **você nunca chama `trata`**. Quem chama é o sistema, na hora em que o sinal chega.

**`sigaction` ou `signal`?** Para um tratador seu, `sigaction`: a `signal` se comporta diferente em cada sistema. Para `SIG_IGN` e `SIG_DFL`, a `signal` serve bem.

## 3.3 Ignorar, e o que não dá para ignorar

```c
#include <stdio.h>
#include <signal.h>

int main(void) {
    signal(SIGTERM, SIG_IGN);                 // ignorar
    raise(SIGTERM);
    printf("ignorei o SIGTERM\n");

    if (signal(SIGKILL, SIG_IGN) == SIG_ERR)  // tentar ignorar o SIGKILL
        perror("SIGKILL");

    fflush(stdout);
    signal(SIGTERM, SIG_DFL);                 // volta ao padrão: terminar
    raise(SIGTERM);
    printf("nunca chega aqui\n");
    return 0;
}
```

```
ignorei o SIGTERM
SIGKILL: Invalid argument
Terminated
```

O primeiro `SIGTERM` não fez nada. O **`SIGKILL`** não pode ser ignorado nem tratado, e o mesmo vale para o `SIGSTOP` (pausar): é a garantia de que sempre dá para parar um processo. Com a reação padrão de volta, o segundo `SIGTERM` encerrou o programa antes do último `printf`. O `Terminated` foi escrito pelo shell.

Por isso, na prática, usa-se primeiro o `SIGTERM`, que dá chance de o programa se organizar, e só depois o `SIGKILL`.

---

# ⚠️ 4. O que pode dentro do tratador

O sinal chega a qualquer momento, até **no meio de um `printf`**. Se o tratador chamar `printf` também, encontra o buffer pela metade, e o programa pode travar ou corromper dados. O mesmo vale para `malloc`, `free` e `exit`.

| No tratador | Exemplos |
|---|---|
| ✅ **pode** | mudar uma variável `volatile sig_atomic_t`, chamar `write`, `_exit`, `kill` |
| ❌ **não pode** | `printf`, `malloc`, `free`, `exit`, `fopen` e quase todo o resto |

As permitidas são chamadas *async-signal-safe*, e a lista está em `man 7 signal-safety`.

**A receita: o tratador só levanta uma bandeira, e o `main` faz o trabalho.**

## 4.1 A bandeira: `static volatile sig_atomic_t`

Esta declaração tem quatro partes, e só **uma** delas é o tipo:

```c
static volatile sig_atomic_t acabou = 0;
```

| Parte | O que é | O que faz |
|---|---|---|
| `static` | modificador | a variável só é visível neste arquivo ([[Sintaxe, Blocos e Escopo em C]]) |
| **`volatile`** | **modificador** | obriga o programa a **ler a memória toda vez** |
| **`sig_atomic_t`** | **o tipo** | um inteiro (aqui, um `int`) lido e gravado de uma vez só |
| `acabou` | o nome | |

`volatile` **não é um tipo**: é um aviso ao compilador, como o `const`. Você o põe na frente de um tipo qualquer: `volatile int x;`.

### O que o `volatile` resolve

Este programa espera um segundo. O `alarm(1)` pede um `SIGALRM`, e o laço gira até o tratador mudar a bandeira:

```c
#include <stdio.h>
#include <signal.h>
#include <unistd.h>

static volatile sig_atomic_t acabou = 0;

static void trata(int sinal) {
    (void)sinal;                              // não usamos o número
    acabou = 1;
}

int main(void) {
    struct sigaction sa = {0};
    sa.sa_handler = trata;
    sigaction(SIGALRM, &sa, NULL);

    alarm(1);                                 // SIGALRM daqui a 1 segundo
    while (!acabou) { }                       // só sai quando o tratador rodar
    printf("o tempo acabou\n");
    return 0;
}
```

Com o `volatile`, ele imprime `o tempo acabou`. Troque a declaração por `static int acabou = 0;`, compile com `gcc -O2`, e ele **nunca termina**.

O motivo é que o `-O2` manda o compilador deixar o programa mais rápido, e ler a memória é lento. Ele olha o laço e raciocina: "nada aqui dentro muda `acabou`, então basta ler uma vez". Ele não sabe que o **sistema** vai chamar `trata` no meio.

```
você escreveu:                  sem volatile, vira:           com volatile, continua:

while (!acabou) { }             leia acabou UMA vez           repita:
                                se for 0:                        leia acabou
                                    repita para sempre           se não for 0, saia
```

É o que apareceu no código de máquina gerado: sem `volatile`, o laço virou uma instrução que pula para si mesma, sem olhar a variável.

É como conferir se chegou carta. Sem `volatile`, você olha a caixa de correio uma vez, vê que está vazia e conclui que vai estar vazia para sempre. Com `volatile`, olha de novo a cada vez.

| Compilado com | `static int` | `static volatile sig_atomic_t` |
|---|---|---|
| `gcc -O0` (sem otimizar) | funciona | funciona |
| `gcc -O2` | **nunca termina** | funciona |

O perigo é esse: o erro não aparece enquanto você testa sem otimização ([[O Compilador]]).

**Quando usar `volatile`?** Quando a variável muda **por fora** do código que o compilador enxerga: num tratador de sinal ou num registrador de hardware ([[Campos de Bits e Máscaras em C]]).

> ⚠️ `volatile` **não serve para threads**. Ele obriga a reler, mas não impede que duas threads se cruzem no meio de um `contador++`. Para isso existe o `mutex` ([[Threads em C (pthreads)]]).

### E o `sig_atomic_t`?

Um valor grande pode ser gravado em duas etapas em alguns processadores. Se o sinal chegasse entre elas, o programa leria metade do valor novo e metade do antigo. O `sig_atomic_t`, também definido em `<signal.h>`, é um inteiro que **garantidamente** é gravado de uma vez. Use-o só para valores pequenos, como `0` e `1`.

---

# 🛑 5. O uso mais importante: encerrar com cuidado

Um programa que roda por muito tempo não deve morrer no meio de uma gravação. Ele trata `SIGINT` e `SIGTERM` e sai quando for seguro:

```c
#include <stdio.h>
#include <signal.h>
#include <unistd.h>

static volatile sig_atomic_t encerrar = 0;

static void pede_parada(int sinal) {
    (void)sinal;
    encerrar = 1;                             // ① só levanta a bandeira
}

int main(void) {
    struct sigaction sa = {0};
    sa.sa_handler = pede_parada;
    sigaction(SIGINT,  &sa, NULL);            // Ctrl+C
    sigaction(SIGTERM, &sa, NULL);            // kill <pid>

    printf("rodando, pid=%d (Ctrl+C para parar)\n", getpid());
    fflush(stdout);

    while (!encerrar) {                       // ② confere a cada volta
        sleep(1);                             //    uma "rodada" de trabalho
    }

    printf("limpando e saindo\n");            // ③ aqui tudo é permitido
    return 0;
}
```

- **①** O tratador faz o mínimo.
- **②** O laço confere a bandeira entre uma rodada e outra, num ponto seguro. O sinal também interrompe o `sleep`, então a saída é rápida.
- **③** Fora do tratador não há restrição: pode fechar arquivos, liberar memória, imprimir.

```
rodando, pid=15899 (Ctrl+C para parar)
limpando e saindo
```

O programa terminou com código `0`, ou seja, **sozinho**, e não morto pelo sinal.

---

# 🚫 6. Casos especiais

## 6.1 `SIGPIPE`: escrever para ninguém

Escrever num *pipe* ou conexão cujo leitor já fechou **mata o programa**. Programas de rede ignoram o sinal e tratam o erro no `write`:

```c
#include <stdio.h>
#include <string.h>
#include <errno.h>
#include <signal.h>
#include <unistd.h>

int main(void) {
    int fd[2];
    if (pipe(fd) == -1) { perror("pipe"); return 1; }
    close(fd[0]);                             // ninguém vai ler este pipe

    signal(SIGPIPE, SIG_IGN);                 // sem esta linha, morreria no write
    if (write(fd[1], "x", 1) == -1)
        printf("errno=%d (%s)\n", errno, strerror(errno));
    return 0;
}
```

```
errno=32 (Broken pipe)
```

Sem a linha do `signal`, o programa morreu em silêncio, com código `141` no shell (`128 + 13`).

## 6.2 `EINTR`: a chamada foi interrompida

Se um sinal chega enquanto o programa espera num `read`, ele pode devolver `-1` com `errno == EINTR`. Não é uma falha de verdade: basta repetir. Ou peça ao kernel que repita por você, acrescentando `sa.sa_flags = SA_RESTART;` antes do `sigaction`.

## 6.3 Com `fork`, `exec` e threads

- **`fork`**: o filho herda as reações do pai.
- **`exec`**: os tratadores voltam ao padrão, porque as funções deixaram de existir; os sinais ignorados continuam ignorados.
- **Threads**: um sinal enviado ao processo é atendido por **uma** thread qualquer ([[Threads em C (pthreads)]]).

---

# 🧯 7. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| `printf` ou `malloc` no tratador | trava de vez em quando | só levantar a bandeira |
| Escrever `sa.sa_handler = trata();` | não compila: os parênteses tentam chamar a função | `sa.sa_handler = trata;`, sem parênteses |
| Bandeira sem `volatile` | laço infinito com `-O2` | `static volatile sig_atomic_t` |
| Struct `sigaction` sem zerar | comportamento imprevisível | `struct sigaction sa = {0};` |
| Tentar tratar `SIGKILL` | `sigaction` devolve `-1` | impossível: trate o `SIGTERM` |
| Programa de rede morrendo sem mensagem | foi o `SIGPIPE` | `signal(SIGPIPE, SIG_IGN);` e conferir o `write` |
| Tratar `SIGSEGV` para "continuar" | a memória já está corrompida | corrigir o bug ([[Erros Clássicos de Memória em C]]) |
| `kill -9` como primeira opção | o programa não salva nada | `kill` comum primeiro |

---

# ✅ Resumo do Conceito

- **Sinal** = aviso com um número, que chega a qualquer momento; a reação padrão quase sempre é **terminar**
- **Enviar:** `kill(pid, sinal)`, `raise(sinal)`, `alarm(segundos)`
- **Reagir:** padrão (`SIG_DFL`), ignorar (`SIG_IGN`) ou um tratador seu, com **`sigaction`**
- **`struct sigaction`** é uma ficha pronta de `<signal.h>`: zere com `= {0}`, preencha `sa_handler` e entregue à função `sigaction`
- No tratador, **só levante uma bandeira** `static volatile sig_atomic_t`; nada de `printf` ou `malloc`
- **`volatile`** não é um tipo: é um modificador que obriga a **reler a memória** toda vez. Sem ele, o laço que espera a bandeira **não termina** com `-O2`
- **Encerrar com cuidado:** trate `SIGINT` e `SIGTERM`, confira a bandeira no laço e limpe tudo fora do tratador
- **`SIGKILL`** e **`SIGSTOP`** não podem ser tratados nem ignorados
- **`SIGPIPE`**: ignore-o e trate o erro `EPIPE` no `write`

---

# 🔗 Conexões com outras anotações

- [[Processos em C]] — `WIFSIGNALED` e `WTERMSIG`, que mostram qual sinal matou o filho
- [[Chamadas de Sistema em C]] — `write`, permitido no tratador
- [[Pipes e Sockets em C]] — onde o `SIGPIPE` aparece
- [[Threads em C (pthreads)]] — quem recebe o sinal quando há threads
- [[Tratamento de Erros em C]] — `errno`, `EINTR` e `EPIPE`
- [[stdlib e Utilitários em C]] — `abort` e `exit`
- [[Campos de Bits e Máscaras em C]] e [[Variáveis e Constantes em C]] — mais sobre o `volatile`
- [[Structs em C]] e [[Funções e Ponteiros em C]] — a `struct sigaction` e o campo que guarda uma função
- [[O Compilador]] — as otimizações do `-O2`
- [[Erros Clássicos de Memória em C]] — a causa do `SIGSEGV`
- [[Hardware de Proteção]] — como o acesso inválido é detectado
- [[Interpretador de Comandos Shell]] — `Ctrl+C` e o comando `kill`
