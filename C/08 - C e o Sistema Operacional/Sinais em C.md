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

| Função | O que faz | Sintaxe | Retorna |
|---|---|---|---|
| **`kill`** | envia um sinal a um processo | `kill(pid, SIGTERM);` | `0`, ou `-1` |
| **`raise`** | envia a si mesmo | `raise(SIGUSR1);` | `0`, ou outro valor se falhar |
| **`alarm`** | agenda um `SIGALRM` | `alarm(5);` | segundos que faltavam do alarme anterior |
| **`pause`** | dorme até chegar um sinal | `pause();` | `-1`, depois que um tratador rodou |
| **`sigaction`** | define como reagir | `sigaction(SIGINT, &sa, NULL);` | `0`, ou `-1` |
| **`signal`** | forma antiga e curta | `signal(SIGINT, SIG_IGN);` | a reação anterior, ou `SIG_ERR` |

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

## 3.1 Tratar com `sigaction`

```c
#include <stdio.h>
#include <signal.h>

static volatile sig_atomic_t recebido = 0;    // ① a "bandeira"

static void trata(int sinal) {                // ② o tratador
    recebido = sinal;
}

int main(void) {
    struct sigaction sa = {0};                // ③ zera todos os campos
    sa.sa_handler = trata;                    // ④ qual função chamar
    if (sigaction(SIGUSR1, &sa, NULL) == -1) { perror("sigaction"); return 1; }   // ⑤

    printf("antes:  %d\n", recebido);
    raise(SIGUSR1);                           // ⑥ manda o sinal para si mesmo
    printf("depois: %d\n", recebido);
    return 0;
}
```

- **①** Uma variável global que o tratador muda e o `main` lê. O tipo é explicado na seção 4.
- **②** O tratador recebe o número do sinal e não devolve nada.
- **③** `sigaction` é o nome da função **e** da struct que ela recebe. O `= {0}` zera os campos que não usamos.
- **④** O campo `sa_handler` guarda a função a chamar ([[Funções e Ponteiros em C]]).
- **⑤** Instala: "quando chegar `SIGUSR1`, chame `trata`". O `NULL` diz que não queremos saber a reação anterior.
- **⑥** O sinal interrompe o `main`, o `trata` roda e o `main` continua da linha seguinte.

```
antes:  0
depois: 10
```

**`sigaction` ou `signal`?** Para um tratador seu, `sigaction`: a `signal` se comporta diferente em cada sistema. Para `SIG_IGN` e `SIG_DFL`, a `signal` serve bem.

## 3.2 Ignorar, e o que não dá para ignorar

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

## 4.1 Por que `volatile sig_atomic_t`?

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

O `alarm(1)` pede um `SIGALRM` para daqui a 1 segundo. O laço espera a bandeira mudar, e o programa imprime `o tempo acabou`.

Trocando a declaração por `static int acabou = 0;`:

| Compilado com | `static int` | `static volatile sig_atomic_t` |
|---|---|---|
| `gcc -O0` | funciona | funciona |
| `gcc -O2` | **nunca termina** | funciona |

O compilador vê um laço que não altera `acabou` e conclui que ela nunca muda. Ao otimizar, lê a variável uma vez só ([[O Compilador]]).

- **`volatile`** obriga a reler a memória a cada volta.
- **`sig_atomic_t`** é um inteiro que é lido e gravado de uma vez só, sem ficar pela metade.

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
- No tratador, **só levante uma bandeira** `static volatile sig_atomic_t`; nada de `printf` ou `malloc`
- Sem `volatile`, o laço que espera a bandeira **não termina** com `-O2`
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
- [[Campos de Bits e Máscaras em C]] — mais sobre o `volatile`
- [[O Compilador]] — as otimizações do `-O2`
- [[Erros Clássicos de Memória em C]] — a causa do `SIGSEGV`
- [[Hardware de Proteção]] — como o acesso inválido é detectado
- [[Interpretador de Comandos Shell]] — `Ctrl+C` e o comando `kill`
