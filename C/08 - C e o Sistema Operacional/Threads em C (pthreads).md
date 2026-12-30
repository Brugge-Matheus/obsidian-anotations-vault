---
tags:
  - c
  - c/sistema-operacional
  - c/threads
  - c/concorrencia
source: "POSIX Threads (pthreads, POSIX.1-2017); páginas man de pthread_create, pthread_mutex_lock, pthread_cond_wait; experimentos com gcc 13.3, glibc, ThreadSanitizer em Linux x86-64 (2 núcleos)"
---
# Threads em C (pthreads)

📚 **Referência:** POSIX.1-2017 (biblioteca `pthreads`), páginas `man 3` do Linux e experimentos reais com `gcc` 13.3 e ThreadSanitizer em Linux x86-64 (2 núcleos) | Anterior: [[Processos em C]] | Próxima: [[Sinais em C]] | A teoria está em [[O Modelo Clássico de Thread]], [[Threads POSIX]] e [[Mutexes]]

> 🧭 **Como ler esta nota:** threads fazem várias coisas ao mesmo tempo **dentro do mesmo programa**, dividindo a mesma memória. a 3 o que é dividido como criar e esperar, a 3 o que é dividido, a 4 o problema que isso causa, a 5 a solução (`mutex`) e a 6 como esperar um aviso. Cada exemplo é um programa completo: salve como `teste.c` e rode com `gcc -Wall teste.c -o teste -pthread && ./teste`.

---

# 🧵 1. O que é uma thread

> 💡 ***Thread*:** uma linha de execução dentro de um processo. Todo programa começa com uma, a que roda o `main`, e pode criar outras.

O processo é uma **cozinha**; as threads são os **cozinheiros**. Todos usam a mesma despensa (a memória), e cada um tem a sua tábua de corte (a pilha, com as variáveis locais).

| | Processo (`fork`) | Thread |
|---|---|---|
| Memória | copiada, separada | **a mesma** |
| Trocar dados | precisa de *pipe* | basta usar a mesma variável |
| Tempo para criar (medido) | cerca de 140 µs | cerca de 40 µs |
| Se um falha (`Segmentation fault`) | os outros continuam | **cai o programa inteiro** |

Servem para usar vários núcleos do processador, ou para uma parte do programa não travar enquanto outra espera ([[Utilização de Threads]]).

## As funções desta nota

| Função                     | O que faz                        | Sintaxe                                    |
| -------------------------- | -------------------------------- | ------------------------------------------ |
| **`pthread_create`**       | cria uma thread                  | `pthread_create(&t, NULL, funcao, &dado);` |
| **`pthread_join`**         | espera a thread terminar         | `pthread_join(t, NULL);`                   |
| **`pthread_mutex_lock`**   | fecha a trava, ou espera por ela | `pthread_mutex_lock(&trava);`              |
| **`pthread_mutex_unlock`** | abre a trava                     | `pthread_mutex_unlock(&trava);`            |
| **`pthread_cond_wait`**    | dorme até receber um aviso       | `pthread_cond_wait(&aviso, &trava);`       |
| **`pthread_cond_signal`**  | avisa uma thread que dorme       | `pthread_cond_signal(&aviso);`             |

Todas vêm de `<pthread.h>` e retornam **`0`** se deu certo, ou **o próprio código do erro**. Diferente das chamadas de sistema, **não** devolvem `-1` nem usam `errno`.

---

# 🧰 2. Criar e esperar

```c
#include <stdio.h>
#include <pthread.h>

static void *dobra(void *arg) {               // ① o código que a thread vai rodar
    int *x = arg;                             // ② recupera o tipo verdadeiro
    *x = *x * 2;
    return NULL;                              // ③ a thread termina aqui
}

int main(void) {
    int v = 21;
    pthread_t t;

    pthread_create(&t, NULL, dobra, &v);      // ④ começa a rodar dobra(&v)
    pthread_join(t, NULL);                    // ⑤ espera ela terminar

    printf("v = %d\n", v);
    return 0;
}
```

- **①** A função da thread tem **sempre** esta forma: recebe um `void *` e devolve um `void *`.
- **②** `void *` é um endereço sem tipo ([[Ponteiros em C]]). Aqui voltamos a tratá-lo como `int *`.
- **③** Quando a função retorna, a thread acaba.
- **④** Cria a thread. O `main` **não** espera: segue para a linha seguinte enquanto ela roda.
- **⑤** Aqui sim o `main` para e espera. É o `wait` das threads.

```
v = 42
```

Os quatro argumentos de `pthread_create(&t, NULL, dobra, &v)`:

| Argumento | O que é                                                   |
| --------- | --------------------------------------------------------- |
| `&t`      | onde guardar o identificador da thread                    |
| `NULL` | configurações: o endereço de um `pthread_attr_t`, ou `NULL` para as padrão (seção 2.4) |
| `dobra`   | a função que ela vai rodar ([[Funções e Ponteiros em C]]) |
| `&v`      | o dado entregue à função                                  |

> ⚠️ Sem o `pthread_join`, o `main` pode terminar primeiro. Quando o `main` termina, o programa acaba e **mata as threads** no meio do trabalho.

## 2.1 Várias threads, cada uma com o seu dado

A função recebe **um** argumento só. Para passar mais coisas, e para receber o resultado, use uma struct por thread:

```c
#include <stdio.h>
#include <pthread.h>

#define N 3

typedef struct { int id; int resultado; } Tarefa;

static void *trabalha(void *arg) {
    Tarefa *t = arg;
    t->resultado = t->id * 10;                // escreve na SUA tarefa
    return NULL;
}

int main(void) {
    pthread_t threads[N];
    Tarefa tarefas[N];                        // ① uma tarefa para cada thread

    for (int i = 0; i < N; i++) {
        tarefas[i].id = i + 1;
        int erro = pthread_create(&threads[i], NULL, trabalha, &tarefas[i]);   // ②
        if (erro != 0) { fprintf(stderr, "erro %d ao criar thread\n", erro); return 1; }
    }

    for (int i = 0; i < N; i++) {             // ③ um join para cada thread
        pthread_join(threads[i], NULL);
        printf("thread %d devolveu %d\n", tarefas[i].id, tarefas[i].resultado);
    }
    return 0;
}
```

- **①** Um array com uma `Tarefa` para cada thread. Nenhuma mexe na da outra.
- **②** Cada thread recebe o endereço da **sua** tarefa.
- **③** Primeiro cria todas, depois espera todas. Se o `join` ficasse no primeiro laço, elas rodariam uma de cada vez.

```
thread 1 devolveu 10
thread 2 devolveu 20
thread 3 devolveu 30
```

> ⚠️ Não passe `&i` do laço. Todas receberiam o endereço da **mesma** variável, que muda enquanto elas rodam.

## 2.2 O que o `pthread_t` guarda

Só o **identificador** da thread, como um número de crachá. Ele não guarda o resultado nem diz se ela ainda está rodando.

| Função | O que faz | Sintaxe |
|---|---|---|
| **`pthread_self`** | devolve o identificador de **quem chamou** | `pthread_t eu = pthread_self();` |
| **`pthread_equal`** | diz se dois identificadores são da mesma thread | `if (pthread_equal(t, pthread_self()))` |
| **`pthread_detach`** | avisa que ninguém vai esperar essa thread | `pthread_detach(t);` |

- Depois do `pthread_join`, a variável continua com o número, mas ele **perde a validade**: o sistema pode dá-lo a outra thread.
- Compare com `pthread_equal`, não com `==`: em alguns sistemas o `pthread_t` não é um número.

## 2.3 Receber o que a thread devolveu

O segundo argumento do `pthread_join` recebe o valor do `return` da thread. `NULL` significa "não me interessa".

```c
#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>

static void *quadrado(void *arg) {
    int n = *(int *)arg;
    int *resp = malloc(sizeof *resp);         // ① precisa durar após a thread acabar
    if (resp == NULL) return NULL;
    *resp = n * n;
    return resp;                              // ② devolve o endereço
}

int main(void) {
    int n = 7;
    pthread_t t;
    pthread_create(&t, NULL, quadrado, &n);

    void *ret;
    pthread_join(t, &ret);                    // ③ recebe o que a thread devolveu
    if (ret != NULL) printf("resultado: %d\n", *(int *)ret);
    free(ret);                                // ④
    return 0;
}
```

- **①** e **②** A thread devolve um **endereço**. Ele não pode ser de uma variável local, que some quando a função termina. Por isso o `malloc` ([[Stack vs Heap em C]]).
- **③** O `join` guarda esse endereço em `ret`. Como ele precisa **alterar** `ret`, recebe `&ret`.
- **④** Quem recebeu libera.

```
resultado: 49
```

A struct da seção 2.1 costuma ser mais simples, porque dispensa o `malloc`.

## 2.4 As configurações: `pthread_attr_t`

O segundo argumento do `pthread_create` é o endereço de um **`pthread_attr_t`**, um tipo que guarda as configurações da thread. `NULL` quer dizer "use as padrão", que servem para a maioria dos casos.

Para mudar alguma, são sempre quatro passos:

```c
pthread_attr_t attr;
pthread_attr_init(&attr);                       // 1. preenche com os valores padrão
pthread_attr_setstacksize(&attr, 16 * 1024 * 1024);   // 2. muda o que precisa
pthread_create(&t, &attr, funcao, NULL);        // 3. passa no lugar do NULL
pthread_attr_destroy(&attr);                    // 4. descarta (a thread já copiou)
```

As configurações que existem:

| Configuração | O que muda | Sintaxe | Padrão medido |
|---|---|---|---|
| **tamanho da pilha** | espaço para as variáveis locais | `pthread_attr_setstacksize(&attr, bytes);` | 8 MiB |
| **modo** | se alguém vai esperar a thread | `pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);` | *joinable* |
| **área de guarda** | zona proibida no fim da pilha, que faz o estouro virar `Segmentation fault` em vez de corromper outra memória | `pthread_attr_setguardsize(&attr, bytes);` | 4096 bytes |
| **política e prioridade** | quem o sistema roda primeiro | `pthread_attr_setschedpolicy(&attr, SCHED_FIFO);` e `pthread_attr_setschedparam(&attr, &p);` | normal, sem prioridade |

Cada `set` tem um `get` para ler o valor atual, como `pthread_attr_getstacksize(&attr, &tamanho)`. As duas primeiras são as que você vai usar na prática.

### Tamanho da pilha

Cada thread tem a sua pilha, com tamanho **fixo**. Se as variáveis locais ou uma recursão profunda passarem dele, o programa cai.

```c
#include <stdio.h>
#include <string.h>
#include <pthread.h>

#define MIB (1024 * 1024)

static void *usa_muito(void *arg) {
    (void)arg;
    char grande[12 * MIB];                    // variável local de 12 MiB
    memset(grande, 1, sizeof grande);
    printf("usei %zu MiB de pilha\n", sizeof grande / MIB);
    return NULL;
}

int main(void) {
    pthread_attr_t attr;
    pthread_attr_init(&attr);                            // ① valores padrão
    int erro = pthread_attr_setstacksize(&attr, 16 * MIB);   // ② muda só a pilha
    if (erro != 0) { fprintf(stderr, "erro: %s\n", strerror(erro)); return 1; }

    pthread_t t;
    erro = pthread_create(&t, &attr, usa_muito, NULL);   // ③ no lugar do NULL
    pthread_attr_destroy(&attr);                         // ④ já pode descartar
    if (erro != 0) { fprintf(stderr, "erro: %s\n", strerror(erro)); return 1; }

    pthread_join(t, NULL);
    return 0;
}
```

- **①** Sem o `init`, o `attr` tem lixo.
- **②** Pede 16 MiB. As outras configurações continuam no padrão.
- **③** O `&attr` entra onde antes ia `NULL`.
- **④** Descartar o `attr` não afeta a thread, que já foi criada.

```
usei 12 MiB de pilha
```

Trocando `&attr` por `NULL`, o mesmo programa deu **`Segmentation fault`**: 12 MiB não cabem nos 8 MiB padrão.

| Situação | O que fazer |
|---|---|
| recursão profunda ou arrays locais grandes | **aumentar** (ou usar `malloc`, que costuma ser melhor) |
| centenas ou milhares de threads | **diminuir**, por exemplo para 256 KiB, porque cada uma reserva a sua |

O mínimo aqui é 16 KiB (`PTHREAD_STACK_MIN`); abaixo disso, a função devolve erro. No Linux, o padrão vem do limite `ulimit -s`, então pode ser outro na sua máquina.

### Modo: *joinable* ou *detached*

| | ***joinable*** (padrão) | ***detached*** |
|---|---|---|
| Alguém espera com `join`? | **sim, é obrigatório** | não, e nem pode |
| Quem libera os recursos | o `pthread_join` | ela mesma, ao terminar |
| Dá para receber o resultado? | sim | não |
| Use para | tarefas cujo resultado importa | tarefas "dispare e esqueça" |

Uma thread *joinable* sem `join` é como um processo **zumbi** ([[Processos em C]]): terminou, mas ainda ocupa memória. Num servidor que cria uma por cliente, isso se acumula, e o modo *detached* resolve.

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <pthread.h>

static void *grava_log(void *arg) {
    (void)arg;
    printf("[thread] gravando o log\n");
    return NULL;                              // ao terminar, se limpa sozinha
}

int main(void) {
    pthread_attr_t attr;
    pthread_attr_init(&attr);
    pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);

    pthread_t t;
    int erro = pthread_create(&t, &attr, grava_log, NULL);
    pthread_attr_destroy(&attr);
    if (erro != 0) { fprintf(stderr, "erro: %s\n", strerror(erro)); return 1; }

    printf("[main]   sigo sem esperar\n");
    sleep(1);                                 // só para o programa não acabar antes
    return 0;
}
```

```
[main]   sigo sem esperar
[thread] gravando o log
```

- Tentar `pthread_join` numa thread *detached* é erro.
- Ela **não** sobrevive ao programa: se o `main` terminar, morre junto. Por isso o `sleep` no exemplo.
- Para uma thread já criada, `pthread_detach(t)` tem o mesmo efeito e dispensa o `attr`.

### Prioridade

Serve para sistemas de **tempo real**, como áudio e controle de máquinas, em que uma tarefa não pode atrasar. Também é preciso chamar `pthread_attr_setinheritsched(&attr, PTHREAD_EXPLICIT_SCHED)`, senão a configuração é ignorada. No teste, um usuário comum recebeu `Operation not permitted`: exige permissão especial. Em programas comuns, deixe o sistema decidir.

---

# 🗂️ 3. O que é compartilhado

| Compartilhado por todas      | Um para cada thread        |
| ---------------------------- | -------------------------- |
| variáveis globais e `static` | variáveis locais (a pilha) |
| memória do `malloc`          | `errno`                    |
| arquivos abertos             | variáveis `_Thread_local`  |

```c
#include <stdio.h>
#include <pthread.h>

static int global = 0;                        // uma só, de todas as threads
static _Thread_local int minha = 0;           // uma cópia para cada thread

static void *soma(void *arg) {
    (void)arg;
    int local = 0;                            // na pilha: também é uma por thread
    global++; minha++; local++;
    printf("[thread] global=%d minha=%d local=%d\n", global, minha, local);
    return NULL;
}

int main(void) {
    pthread_t t;
    for (int i = 0; i < 2; i++) {             // uma depois da outra
        pthread_create(&t, NULL, soma, NULL);
        pthread_join(t, NULL);
    }
    printf("[main]   global=%d minha=%d\n", global, minha);
    return 0;
}
```

```
[thread] global=1 minha=1 local=1
[thread] global=2 minha=1 local=1
[main]   global=2 minha=0
```

A `global` acumulou as duas somas. A `minha` começou do zero em cada thread, por causa do `_Thread_local`, e o `main` tem a cópia dele, que ninguém tocou.

---

# 💥 4. O problema: condição de corrida

Quatro threads somam 1 milhão cada, na mesma variável. O total deveria ser 4 milhões:

```c
#include <stdio.h>
#include <pthread.h>

static long contador = 0;

static void *conta(void *arg) {
    (void)arg;
    for (int i = 0; i < 1000000; i++)
        contador++;                           // todas mexem na MESMA variável
    return NULL;
}

int main(void) {
    pthread_t t[4];
    for (int i = 0; i < 4; i++) pthread_create(&t[i], NULL, conta, NULL);
    for (int i = 0; i < 4; i++) pthread_join(t[i], NULL);
    printf("esperado 4000000, obtido %ld\n", contador);
    return 0;
}
```

Três execuções seguidas:

```
esperado 4000000, obtido 2609136
esperado 4000000, obtido 2082342
esperado 4000000, obtido 2082436
```

Errado, e **diferente a cada vez**. O motivo é que `contador++` parece uma operação, mas são três: **ler** o valor, **somar** 1 e **gravar** de volta. Se duas threads se cruzam no meio, uma soma se perde:

```
contador vale 5

thread A:   lê 5 ........ soma: 6 .... grava 6
thread B:        lê 5 ........ soma: 6 .... grava 6

contador vale 6, e deveria valer 7
```

> 💡 **Condição de corrida (*race condition*):** o resultado depende de qual thread chega primeiro ([[Race Condition]]).

O perigo é que às vezes o programa acerta por sorte. O `gcc` tem um detector, o **ThreadSanitizer**: compile com `gcc -g -fsanitize=thread teste.c -o teste -pthread` e rode. Ele apontou a linha exata do `contador++`:

```
SUMMARY: ThreadSanitizer: data race th_corrida.c:9 in conta
```

---

# 🔒 5. A solução: `mutex`

> 💡 ***Mutex*:** uma trava que só uma thread pode segurar por vez. As outras esperam ([[Mutexes]]).

É a chave do banheiro: quem pega entra; os outros aguardam ela voltar.

```c
#include <stdio.h>
#include <pthread.h>

static long contador = 0;
static pthread_mutex_t trava = PTHREAD_MUTEX_INITIALIZER;   // ① a trava, aberta

static void *conta(void *arg) {
    (void)arg;
    for (int i = 0; i < 1000000; i++) {
        pthread_mutex_lock(&trava);           // ② fecha (ou espera a vez)
        contador++;                           // ③ só uma thread por vez aqui
        pthread_mutex_unlock(&trava);         // ④ abre para a próxima
    }
    return NULL;
}

int main(void) {
    pthread_t t[4];
    for (int i = 0; i < 4; i++) pthread_create(&t[i], NULL, conta, NULL);
    for (int i = 0; i < 4; i++) pthread_join(t[i], NULL);
    printf("esperado 4000000, obtido %ld\n", contador);
    return 0;
}
```

- **①** Cria a trava, aberta.
- **②** Se estiver livre, a thread a fecha e segue. Se não, dorme até ela ser liberada.
- **③** Este trecho protegido se chama **região crítica** ([[Regiões Críticas]]).
- **④** Libera para a próxima.

```
esperado 4000000, obtido 4000000
```

Regras:

- **Todo** acesso à variável compartilhada usa a **mesma** trava. Uma thread que não trava reabre o problema.
- **A trava não conhece a variável.** Ela só faz esperar quem também chama `lock`. Testamos um `contador++` no `main`, **sem** a trava, enquanto as threads rodavam: em 63 de 200 execuções, uma soma se perdeu.
- Quem fecha, abre, inclusive antes de um `return` no meio da função.
- Deixe dentro da trava só o necessário: enquanto uma thread a segura, as outras param.

## *Deadlock*: todas esperando para sempre

Acontece com **duas** travas pegas em ordens diferentes:

```
thread A:  fecha a trava 1 ....... quer a trava 2 (está com B) → espera
thread B:  fecha a trava 2 ....... quer a trava 1 (está com A) → espera
```

Nenhuma solta o que tem. A solução é todas pegarem as travas **sempre na mesma ordem**.

---

# 📣 6. Esperar um aviso: variável de condição

Às vezes uma thread precisa esperar **algo acontecer**, como um dado ficar pronto. Verificar sem parar num laço gastaria o processador à toa ([[Exclusão mútua com espera ocupada]]). A **variável de condição** faz a thread dormir até ser avisada ([[Dormir e Despertar]]).

São três peças: a **condição** de verdade (`pronto`), a **trava** que a protege e o **aviso** que acorda quem dorme.

```c
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>

static pthread_mutex_t trava = PTHREAD_MUTEX_INITIALIZER;
static pthread_cond_t  aviso = PTHREAD_COND_INITIALIZER;
static int pronto = 0;                        // a condição de verdade
static int dado = 0;

static void *produtor(void *arg) {
    (void)arg;
    sleep(1);                                 // finge que demorou
    pthread_mutex_lock(&trava);
    dado = 42;
    pronto = 1;            k                   // ① muda a condição...
    pthread_cond_signal(&aviso);              // ② ...e avisa quem dorme
    pthread_mutex_unlock(&trava);
    return NULL;
}

int main(void) {
    pthread_t t;
    pthread_create(&t, NULL, produtor, NULL);

    pthread_mutex_lock(&trava);
    while (!pronto) {                         // ③ enquanto não estiver pronto...
        printf("esperando...\n");
        pthread_cond_wait(&aviso, &trava);    // ④ ...dorme
    }
    printf("recebi %d\n", dado);
    pthread_mutex_unlock(&trava);

    pthread_join(t, NULL);
    return 0;
}
```

- **①** e **②** O produtor muda a condição e avisa, com a trava fechada.
- **③** O `main` só dorme se ainda não estiver pronto.
- **④** `pthread_cond_wait` **solta a trava** e dorme, e assim o produtor consegue trabalhar. Ao acordar, **fecha a trava** de novo antes de seguir.

```
esperando...
recebi 42
```

Quem está com a trava em cada momento:

| Tempo | `main` | produtor | Trava com |
|---|---|---|---|
| 0 s | `lock`, vê `pronto = 0` | no `sleep` | `main` |
| 0 s | `cond_wait`: solta a trava e dorme | no `sleep` | ninguém |
| 1 s | dormindo | `lock`, `pronto = 1`, `signal`, `unlock` | produtor |
| 1 s | acorda, pega a trava, testa de novo e sai do `while` | terminou | `main` |

Se o produtor terminar **antes**, o `main` encontra `pronto = 1`, nem entra no laço e não dorme. Sem a variável `pronto`, ele esperaria para sempre por um aviso que já passou.

**Por que `while` e não `if`?** Porque a thread pode acordar **sem aviso** (o POSIX permite), ou outra pode ter pego o dado antes. O `while` confere de novo antes de continuar.

---

# ⚠️ 7. Funções que não combinam com threads

Algumas funções da biblioteca guardam dados internos numa variável única. Duas threads usando a mesma função se atrapalham:

| Evite | Use | Sintaxe |
|---|---|---|
| `strtok` | `strtok_r` | `char *p = strtok_r(texto, ",", &resto);` |
| `rand` | `rand_r` | `int n = rand_r(&semente);` |
| `localtime` | `localtime_r` | `localtime_r(&agora, &resultado);` |

O `_r` vem de *reentrant*. A diferença é que **você** fornece a variável onde o dado fica guardado, uma para cada thread. O `printf` pode ser usado: ele tem uma trava interna, embora as linhas de threads diferentes possam sair em qualquer ordem.

## Outras formas de criar threads

O pthreads é o mais usado em C no Linux e no macOS, mas não é o único. Os conceitos são os mesmos:

| Forma | Onde funciona | Criar uma thread |
|---|---|---|
| **`<threads.h>`** (C11) | faz parte do C, mas é opcional (o macOS não tem) | `thrd_create(&t, f, arg);` |
| **API do Windows** | só Windows | `CreateThread(NULL, 0, f, arg, 0, NULL);` |
| **OpenMP** | compiladores com suporte (`gcc -fopenmp`) | `#pragma omp parallel for`, antes do laço |

---

# 🧯 8. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Esquecer o `pthread_join` | o `main` acaba e mata as threads | um `join` por thread |
| Passar `&i` do laço | as threads leem valores trocados | um array, um item por thread |
| Passar o endereço de uma local que já saiu de escopo | lixo ou `Segmentation fault` | variável que dure, ou `malloc` |
| Array local enorme ou recursão profunda | `Segmentation fault`: estourou a pilha | `malloc`, ou `pthread_attr_setstacksize` |
| Usar um `pthread_attr_t` sem `init` | configurações com lixo | `pthread_attr_init(&attr)` primeiro |
| Nem `join` nem *detached* | a memória da thread nunca é liberada | escolher um dos dois |
| Mexer em variável compartilhada sem trava | resultado errado, às vezes | `mutex` em **todos** os acessos |
| `return` sem dar `unlock` | as outras esperam para sempre | soltar a trava em todos os caminhos |
| Travar duas vezes na mesma thread | ela espera por si mesma | uma vez só |
| Duas travas em ordens diferentes | *deadlock* | sempre a mesma ordem |
| `if` em volta do `cond_wait` | segue sem o dado estar pronto | `while` |
| Conferir erro com `== -1` | o erro passa despercebido | `!= 0` |

---

# ✅ Resumo do Conceito

- ***Thread*** = linha de execução dentro do processo; todas dividem globais, *heap* e arquivos, e cada uma tem as suas variáveis locais
- **`pthread_create`** cria e **não espera**; **`pthread_join`** espera; retornam `0` ou o código do erro
- A função da thread recebe **um** `void *`; para mais dados, passe uma struct, **uma por thread**
- **`pthread_attr_t`** guarda as configurações: `init`, `set...`, passa no `create`, `destroy`; as mais úteis são o **tamanho da pilha** e o modo ***detached*** (não precisa de `join`)
- **Condição de corrida:** `contador++` são três passos, e as threads se cruzam no meio (deu 2 milhões em vez de 4)
- **`-fsanitize=thread`** encontra esses erros
- **`mutex`**: uma thread por vez na região crítica; a mesma trava em todos os acessos
- ***Deadlock***: evite pegando as travas sempre na mesma ordem
- **Variável de condição**: dorme soltando a trava e acorda com o aviso, sempre dentro de um `while`
- Compile com **`-pthread`**

---

# 🔗 Conexões com outras anotações

- [[O Modelo Clássico de Thread]], [[Threads POSIX]] e [[Utilização de Threads]] — a teoria
- [[Implementando Threads em Kernel Space]] e [[Implementando Threads em User Space]] — como o sistema as implementa
- [[Race Condition]], [[Regiões Críticas]], [[Mutexes]], [[Semáforos]] e [[Monitores]] — a teoria de sincronização
- [[Dormir e Despertar]] e [[Exclusão mútua com espera ocupada]] — a ideia por trás da variável de condição
- [[Fundamentos de Concorrência]] — a mesma discussão em outro contexto
- [[Processos em C]] — a alternativa com memória separada
- [[Stack vs Heap em C]] — o que é de cada thread e o que é de todas
- [[Funções e Ponteiros em C]] — passar uma função como argumento
- [[Erros Clássicos de Memória em C]] — os outros *sanitizers*
- [[Tratamento de Erros em C]] — `errno`, que é um por thread
- [[stdlib e Utilitários em C]] — `rand`
- [[Servidores Single Threaded, Multi Threaded e Orientado a eventos]] — threads na prática
