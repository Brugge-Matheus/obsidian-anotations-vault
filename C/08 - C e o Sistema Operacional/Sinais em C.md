---
tags:
  - c
  - c/sistema-operacional
  - c/sinais
source: "POSIX.1-2017 (signal.h, sigaction, kill, raise, alarm); páginas man signal(7), sigaction(2), signal-safety(7); experimentos com gcc 13.3 e glibc em Linux x86-64"
---
# Sinais em C

📚 **Referência:** `man 7 signal`, `man 2 sigaction`, `man 7 signal-safety`, POSIX.1-2017 e experimentos reais com `gcc` 13.3 em Linux x86-64 | Anterior: [[Threads em C (pthreads)]] | Próxima: [[Pipes e Sockets em C]] | Os sinais complementam [[Processos em C]]

> 🧭 **Como ler esta nota:** um ***sinal*** é um **aviso curto** que o sistema operacional (ou outro processo) manda a um processo, **sem que ele esteja esperando**: "o usuário apertou Ctrl+C", "você acessou memória inválida", "alguém pediu para você encerrar". A seção 1 apresenta os sinais mais comuns; a 2 mostra como **enviar**; a 3, como **tratar** (`sigaction`); a **4 explica as regras rígidas** do código que roda dentro de um tratador (o maior foco de bugs); a 5, o padrão de **encerramento limpo**; a 6, o que **não** dá para capturar.

---

# 🔔 1. O que é um sinal

> 💡 **Sinal (*signal*):** uma **notificação assíncrona** enviada a um processo, identificada por um **número** e um **nome** (`SIGINT`, `SIGTERM`...). "Assíncrona" significa que chega **a qualquer momento**, interrompendo o que o programa estava fazendo.

Analogia: você está cozinhando e **alguém toca a campainha**. Você para, atende, e depois **volta** ao ponto em que estava. O sinal é a campainha; o **tratador** (*handler*) é a função que atende.

## 1.1 De onde vêm

| Origem | Exemplo |
|---|---|
| **O teclado** | `Ctrl+C` envia `SIGINT` ao programa em primeiro plano |
| **O kernel**, por uma falha | acessar ponteiro `NULL` → `SIGSEGV`; divisão inteira por zero → `SIGFPE` |
| **Outro processo** (ou o shell) | `kill -TERM 1234` no terminal, ou a função `kill()` em C |
| **O próprio programa** | `raise(sig)`, `abort()` (→ `SIGABRT`), `alarm(n)` (→ `SIGALRM`) |
| **Um filho que terminou** | o pai recebe `SIGCHLD` ([[Processos em C]]) |

## 1.2 Os sinais mais usados

Números do Linux x86-64 (os valores **medidos** estão confirmados; **use sempre os nomes**, os números variam entre sistemas):

| Sinal | Nº | Quando ocorre | Ação padrão |
|---|---|---|---|
| `SIGHUP` | 1 | terminal fechado | terminar |
| **`SIGINT`** | 2 | `Ctrl+C` | terminar |
| `SIGABRT` | 6 | `abort()` | terminar + *core dump* |
| **`SIGKILL`** | 9 | `kill -9` | terminar (**não pode** ser capturado) |
| `SIGUSR1` | 10 | livre para o programa usar | terminar |
| **`SIGSEGV`** | 11 | acesso inválido à memória | terminar + *core dump* |
| `SIGPIPE` | 13 | escrever em *pipe* sem leitor | terminar |
| `SIGALRM` | 14 | `alarm()` venceu | terminar |
| **`SIGTERM`** | 15 | pedido **educado** de encerramento (padrão do `kill`) | terminar |
| `SIGCHLD` | 17 | um filho terminou | ignorar |
| `SIGSTOP` | 19 | pausa o processo (**não pode** ser capturado) | parar |

A **ação padrão** é o que acontece se você não fizer nada: na maioria, o processo **morre**. Medido: o filho que fez `*p = 1` com `p = NULL` morreu com sinal `11` (`SIGSEGV`); e um programa que dá `raise(SIGINT)` sem tratador terminou com código `130` no shell (**128 + 2**: a convenção "morto pelo sinal N" é `128 + N`).

Programas educados respondem a `SIGTERM`/`SIGINT` **terminando com limpeza** (fechando arquivos, gravando dados). É o que a seção 5 implementa.

---

# 📤 2. Enviar sinais

| Função | O que faz |
|---|---|
| `kill(pid, sinal)` | envia o sinal ao processo `pid` (apesar do nome, **não necessariamente mata**) |
| `raise(sinal)` | envia ao **próprio** processo (equivale a `kill(getpid(), sinal)`) |
| `alarm(segundos)` | agenda um `SIGALRM` para daqui a *n* segundos |
| `pause()` | **dorme** até chegar um sinal |

```c
pid_t f = fork();
if (f == 0) { pause(); _exit(0); }       // filho: dorme esperando um sinal
usleep(100000); kill(f, SIGTERM);        // pai: manda SIGTERM
int st; waitpid(f, &st, 0);
// WIFSIGNALED(st) = 1, WTERMSIG(st) = 15   → o filho morreu pelo SIGTERM
```

Medido: o filho morreu pelo sinal **15**. No terminal, o equivalente é `kill -TERM <pid>` (ou só `kill <pid>`; `kill -9 <pid>` para `SIGKILL`).

---

# 🪝 3. Tratar sinais: `sigaction`

Para mudar o que acontece ao receber um sinal, **instala-se um tratador**:

```c
#define _POSIX_C_SOURCE 200809L
#include <signal.h>

struct sigaction sa;
memset(&sa, 0, sizeof sa);              // ① zera a struct (evita lixo nos campos)
sa.sa_handler = trata;                  // ② a função a chamar quando o sinal chegar
sigemptyset(&sa.sa_mask);               // ③ não bloquear outros sinais durante o tratador
sigaction(SIGUSR1, &sa, NULL);          // ④ instala: "para SIGUSR1, use 'trata'"
```

E o tratador é uma função **simples**, que recebe o número do sinal e **não devolve nada**:

```c
static volatile sig_atomic_t recebido = 0;
static void trata(int sig) { recebido = sig; }       // só anota o que chegou
```

Teste medido:

```c
printf("antes: recebido=%d\n", recebido);   // 0
raise(SIGUSR1);                             // o tratador roda "no meio" do programa
printf("depois: recebido=%d\n", recebido);  // 10 (SIGUSR1)
```

O que aconteceu: o `raise` **interrompeu** o `main`, o kernel **chamou `trata(10)`**, e depois o `main` **retomou** logo após o `raise`, já com `recebido = 10`.

## Os três "destinos" de um sinal

| Configuração | Efeito |
|---|---|
| ação **padrão** (`SIG_DFL`) | o que o sistema define (geralmente terminar) |
| **ignorar** (`SIG_IGN`) | o sinal é descartado: `signal(SIGTERM, SIG_IGN)` |
| **tratador** próprio | sua função é chamada |

Medido: um filho com `SIGTERM` ignorado **continuou vivo** depois de recebê-lo (`waitpid(WNOHANG)` devolveu `0`).

## `sigaction` × `signal`

Existe também a função antiga **`signal(sig, tratador)`**: mais curta, mas o seu comportamento **varia entre sistemas** (o tratador pode ser desinstalado após a 1ª vez, chamadas de sistema podem ser interrompidas ou reiniciadas). Prefira **`sigaction`**, que é **portável e previsível**. Reserve `signal` para o caso simples `SIG_IGN`/`SIG_DFL`.

---

# ⚠️ 4. O que pode (e o que não pode) estar dentro de um tratador

Esta é a parte mais importante da nota. Como o sinal chega **a qualquer instante**, o tratador pode **interromper o programa no meio de qualquer coisa**, até no meio de um `printf` ou de um `malloc`. Se o tratador chamar essas mesmas funções, elas podem estar em **estado inconsistente** (travas ocupadas, estruturas pela metade) e o programa **trava ou corrompe**.

> 💡 **Função *async-signal-safe*:** função que **é segura de chamar dentro de um tratador**. A lista é **curta** (`man 7 signal-safety`): `write`, `_exit`, `kill`, `getpid`, `sigaction`... e **não** inclui `printf`, `malloc`, `free`, `exit` nem quase nada da `stdio`.

## 4.1 Duas regras

1. **Dentro do tratador, só chame funções *async-signal-safe*.** Para escrever uma mensagem, use **`write`** ([[Chamadas de Sistema em C]]), e não `printf`:

```c
static void trata_write(int sig) {
    (void)sig;
    const char m[] = "[handler] recebi SIGUSR1 (usando write)\n";
    write(1, m, sizeof m - 1);          // seguro; printf aqui seria perigoso
}
```

2. **Para comunicar com o resto do programa, use só uma variável de tipo `volatile sig_atomic_t`.** O tratador **liga uma bandeira** (*flag*) e o programa principal **a consulta** e faz o trabalho de verdade:

```c
static volatile sig_atomic_t parar = 0;
static void trata(int s) { (void)s; parar = 1; }
```

## 4.2 Por que `volatile`? (medido)

O compilador **não sabe** que o tratador existe: para ele, o laço `while (!parar)` nunca altera `parar`, então pode **ler a variável uma vez só** e nunca mais ([[Campos de Bits e Máscaras em C]] explica `volatile`). Teste: um laço `while (!parar) voltas++;` e um `alarm(1)` que liga `parar`:

| Compilação | Variável | Resultado |
|---|---|---|
| `-O0` | sem `volatile` | funciona: o laço parou após ~1 s (o compilador relê a variável) |
| **`-O2`** | **sem `volatile`** | ❌ **loop infinito** (o `timeout` de 3 s teve de matar: código 124) |
| `-O2` | **com** `volatile sig_atomic_t` | ✅ parou em ~1 s |

O bug **só aparece com otimização**: mais uma vez, "funciona no `-O0`" não prova nada ([[O Compilador]]). `sig_atomic_t` é um tipo inteiro cuja leitura e escrita é **indivisível** (um sinal nunca pega o valor "pela metade").

---

# 🛑 5. Encerramento limpo (o padrão que todo programa deve ter)

Um serviço ou programa longo deve, ao receber `SIGTERM` ou `SIGINT`, **parar de forma organizada**, e não morrer no meio de uma gravação. O padrão junta tudo da seção 4:

```c
static volatile sig_atomic_t encerrar = 0;
static void pede_para_parar(int sig) { (void)sig; encerrar = 1; }     // só liga a bandeira

int main(void) {
    struct sigaction sa; memset(&sa, 0, sizeof sa);
    sa.sa_handler = pede_para_parar; sigemptyset(&sa.sa_mask);
    sigaction(SIGTERM, &sa, NULL);                  // kill <pid>
    sigaction(SIGINT,  &sa, NULL);                  // Ctrl+C

    while (!encerrar) {                             // laço principal
        /* ...trabalho de uma "rodada"... */
    }
    /* aqui fora do tratador: PODE usar printf, fclose, free... */
    printf("recebi pedido de parada; limpando e saindo\n");
    return 0;
}
```

O truque: o **tratador faz o mínimo possível** (liga uma bandeira) e o **laço principal**, num momento **seguro** (entre uma rodada e outra), percebe a bandeira e faz a limpeza com **todas** as funções liberadas. Medido: um filho rodando esse laço recebeu `SIGTERM` do pai e terminou **normalmente** (`WIFEXITED = 1`, código `0`), e não "morto por sinal".

## O mesmo vale para `alarm`

```c
alarm(1);                       // daqui a 1 segundo o kernel envia SIGALRM
while (!parar) voltas++;        // o tratador de SIGALRM liga 'parar'
// medido: o laço parou após 1,001 s
```

É uma forma simples de **impor um limite de tempo** a uma tarefa.

---

# 🚫 6. O que não dá para capturar, e o `SIGPIPE`

## `SIGKILL` e `SIGSTOP`

Esses dois são a "palavra final" do sistema: **não podem ser capturados, ignorados nem bloqueados**. Medido: `sigaction(SIGKILL, ...)` devolveu **`-1`** (erro). E o filho que **ignorava** `SIGTERM` e continuava vivo foi encerrado por **`SIGKILL`** (`WTERMSIG = 9`).

Daí a prática de administração: **primeiro** `SIGTERM` (pede educadamente, dá chance de limpar) e, se o processo não sair, **`SIGKILL`** (força, sem limpeza).

## `SIGPIPE`

Escrever num ***pipe*** (ou *socket*) cujo **leitor já fechou** mata o programa com `SIGPIPE` (medido: sinal `13`). Para o programa tratar o erro no próprio código, **ignore o sinal**; o `write` então devolve `-1` com `errno = EPIPE`:

```c
signal(SIGPIPE, SIG_IGN);
ssize_t r = write(fd, "x", 1);      // medido: r = -1, errno = 32 (EPIPE: "Broken pipe")
```

Programas de rede costumam fazer isso ([[Pipes e Sockets em C]]).

## Sinais e outras partes do sistema

- **Threads:** o sinal é entregue a **uma** thread qualquer do processo; combinar sinais e threads é delicado (o padrão é uma thread dedicada a esperar sinais, ou o uso da bandeira) ([[Threads em C (pthreads)]]).
- **Chamadas interrompidas:** um sinal pode **interromper** uma chamada bloqueante (`read`, `sleep`), que devolve `-1` com `errno = EINTR` ([[Tratamento de Erros em C]]); código robusto **repete** a chamada.
- **`fork`:** o filho **herda** os tratadores; `exec` os **restaura** ao padrão (os sinais **ignorados** continuam ignorados) ([[Processos em C]]).

---

# 🧯 7. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| `printf`/`malloc`/`exit` dentro do tratador | travamentos raros e impossíveis de reproduzir | só `write`/`_exit` e a *flag* |
| Variável do tratador **sem `volatile sig_atomic_t`** | laço infinito com `-O2` | `static volatile sig_atomic_t` |
| Usar `signal()` esperando comportamento fixo | muda entre sistemas | `sigaction` |
| Tratador longo e complexo | corrupção, *deadlock* | só ligar a *flag* e sair |
| Esquecer o `fflush`/limpeza de que o `main` depende | perda de dados no `SIGTERM` | tratar e limpar no laço principal |
| Tentar capturar `SIGKILL`/`SIGSTOP` | `sigaction` devolve `-1` | impossível; usar `SIGTERM` |
| Ignorar `EINTR` | leitura abortada por um sinal | repetir a chamada |
| Programa de rede sem tratar `SIGPIPE` | cai ao escrever em conexão fechada | `signal(SIGPIPE, SIG_IGN)` + conferir `EPIPE` |
| Confundir `kill` com "matar" | `kill -TERM` é só um pedido (pode ser ignorado) | `SIGKILL` para forçar |
| Contar com o número do sinal | difere entre sistemas | usar os nomes (`SIGTERM`) |
| Capturar `SIGSEGV` para "continuar" | o estado já está corrompido (UB) | corrigir o bug ([[Erros Clássicos de Memória em C]]) |

---

# ✅ Resumo do Conceito

- **Sinal** = notificação **assíncrona** a um processo (número + nome), vinda do teclado (`Ctrl+C` = `SIGINT`), do kernel (`SIGSEGV`), de outro processo (`kill`) ou do próprio programa (`raise`, `abort`, `alarm`); a **ação padrão** costuma ser **terminar**
- **Enviar:** `kill(pid, sig)`, `raise(sig)`, `alarm(n)`; **esperar:** `pause()`; no shell, `kill -TERM <pid>`; "morto pelo sinal N" aparece como `128 + N` (130 para `SIGINT`) e, no pai, via `WIFSIGNALED`/`WTERMSIG`
- **Tratar:** **`sigaction`** (portável), com `sa_handler`, `sigemptyset`, `memset` zerando a struct; `signal()` só para `SIG_IGN`/`SIG_DFL`; destinos: padrão, **ignorar**, tratador próprio
- **Dentro do tratador:** só funções ***async-signal-safe*** (`write`, `_exit`...), **nunca** `printf`/`malloc`/`exit`; a comunicação é por uma variável **`static volatile sig_atomic_t`**
- **`volatile` é obrigatório:** sem ele, com `-O2` o laço `while (!parar)` **nunca termina** (medido: timeout); com `-O0` "funciona", o que **esconde** o bug
- **Encerramento limpo:** o tratador só liga a *flag*; o laço principal a lê e faz a limpeza com todas as funções liberadas
- **`SIGKILL` e `SIGSTOP`** não podem ser capturados (`sigaction` → `-1`); prática: `SIGTERM` primeiro, `SIGKILL` depois; **`SIGPIPE`** mata ao escrever sem leitor, mas ignorado devolve `-1`/`EPIPE`
- Sinais interrompem chamadas bloqueantes (`EINTR`); `fork` herda os tratadores e `exec` os restaura

---

# 🔗 Conexões com outras anotações

- [[Processos em C]] — `kill` entre pai e filho, `WIFSIGNALED`/`WTERMSIG`, `SIGCHLD`
- [[Chamadas de Sistema em C]] — `write` (async-signal-safe) e `EINTR`
- [[Pipes e Sockets em C]] — `SIGPIPE` ao escrever sem leitor
- [[Threads em C (pthreads)]] — sinais e threads
- [[Tratamento de Erros em C]] — `errno`, `EINTR`, `EPIPE`
- [[stdlib e Utilitários em C]] — `abort`, `exit` × `_exit`
- [[Campos de Bits e Máscaras em C]] — o `volatile` e por que o compilador "cacheia" variáveis
- [[O Compilador]] — otimizações (`-O2`) que revelam o bug
- [[Erros Clássicos de Memória em C]] — `SIGSEGV` e comportamento indefinido
- [[Hardware de Proteção]] e [[Dispositivos de IO]] — a origem das falhas de hardware que o kernel converte em sinais
- [[Interpretador de Comandos Shell]] — `Ctrl+C` e o comando `kill`
