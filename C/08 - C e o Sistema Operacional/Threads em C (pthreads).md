---
tags:
  - c
  - c/sistema-operacional
  - c/threads
  - c/concorrencia
source: "POSIX Threads (pthreads, POSIX.1-2017); páginas man de pthread_create, pthread_mutex_lock, pthread_cond_wait; experimentos com gcc 13.3, glibc, ThreadSanitizer em Linux x86-64 (2 núcleos)"
---
# Threads em C (pthreads)

📚 **Referência:** POSIX.1-2017 (biblioteca `pthreads`), páginas `man 3` do Linux e experimentos reais com `gcc` 13.3 e ThreadSanitizer em Linux x86-64 | Anterior: [[Processos em C]] | Próxima: [[Sinais em C]] | A teoria está em [[O Modelo Clássico de Thread]], [[Threads POSIX]] e [[Mutexes]]

> 🧭 **Como ler esta nota:** uma ***thread*** é uma "linha de execução" **dentro** de um processo. Diferente de um processo filho (que tem memória **própria**), as threads de um mesmo processo **compartilham a memória**, e é isso que dá velocidade e também gera o maior problema da seção 4: a **condição de corrida**. A seção 1 compara com processos; a 2 mostra como criar e esperar uma thread; a 3 mostra o que é compartilhado e o que não é; a **4 mostra o bug acontecendo** (contador errado) e a **5 o conserta** com `mutex`; a 6 apresenta a **variável de condição** (esperar um evento).

---

# 🧵 1. O que é uma thread (e a diferença para um processo)

> 💡 ***Thread* (linha de execução):** uma sequência de instruções que roda **dentro de um processo**, em paralelo (ou alternando) com outras threads do **mesmo** processo. Todo programa tem pelo menos uma, a que executa o `main`.

Imagine um **restaurante** (o processo, com uma cozinha, uma despensa, um estoque) onde vários **cozinheiros** (as threads) trabalham ao mesmo tempo. Todos usam a **mesma despensa** (memória compartilhada); cada um tem a sua **bancada** (pilha própria).

| | **Processo** (`fork`) | **Thread** (`pthread_create`) |
|---|---|---|
| Memória (variáveis globais, *heap*) | **separada** (cópia) | **compartilhada** |
| Pilha (variáveis locais) | própria | **própria de cada thread** |
| Descritores de arquivo | herdados (cópia) | **os mesmos** |
| Custo de criação | maior | **menor** |
| Comunicação | precisa de *pipes*, *sockets*... | basta **ler/escrever variáveis** |
| Risco | baixo (isolamento) | **alto: dados compartilhados** |
| Se uma quebra | só ela cai | um `Segmentation fault` **derruba o processo todo** |

Usos típicos: manter a interface responsiva enquanto algo demora, **aproveitar vários núcleos** do processador, atender vários clientes de um servidor ([[Servidores Single Threaded, Multi Threaded e Orientado a eventos]], [[Utilização de Threads]]).

---

# 🧰 2. Criar e esperar uma thread

```c
#include <pthread.h>

int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
                   void *(*funcao)(void *), void *arg);
int pthread_join(pthread_t thread, void **retorno);
```

| Parâmetro | Significado |
|---|---|
| `thread` | onde o sistema guarda o **identificador** da nova thread |
| `attr` | atributos (tamanho da pilha etc.); `NULL` = padrão |
| `funcao` | a função que a thread vai executar (um **ponteiro para função**: [[Funções e Ponteiros em C]]) |
| `arg` | **um** ponteiro `void *` entregue à função |

A função da thread **precisa** ter exatamente esta forma: recebe `void *` e devolve `void *`. Como só passa **um** argumento, usa-se o truque de passar o **endereço** de uma variável ou struct ([[Ponteiros em C]]).

## Exemplo passo a passo

```c
static void *dobra(void *arg) {          // ① função da thread
    int *x = arg;                        // ② converte o void * de volta para int *
    *x *= 2;                             // ③ trabalha na variável do chamador
    return NULL;                         // ④ terminou (nada a devolver)
}

int main(void) {
    int v = 21;
    pthread_t t;
    pthread_create(&t, NULL, dobra, &v); // ⑤ cria a thread; ela começa a rodar dobra(&v)
    pthread_join(t, NULL);               // ⑥ ESPERA a thread terminar
    printf("%d\n", v);                   // 42
}
```

Pontos importantes:

- **`pthread_create` retorna imediatamente**: a thread roda **ao mesmo tempo** que o `main`. Sem o `pthread_join`, o `main` poderia terminar (e o programa inteiro encerrar, matando a thread) antes de ela acabar.
- **`pthread_join`** é o `wait` das threads: **bloqueia** até a thread terminar. Medido: `dobra via thread: 42`.
- A função devolve `void *`; se quiser devolver um resultado, o `join` o entrega no segundo argumento (`void **retorno`). O mais simples é escrever na variável compartilhada, como acima.
- Ambos devolvem `0` em sucesso e um **código de erro** (e **não** `-1`/`errno`) em falha.

> ⚠️ **O endereço que você passa precisa continuar válido** enquanto a thread o usa. Passar `&i` de uma variável de laço que muda (ou que sai de escopo) é um erro clássico: a thread lê um valor diferente do esperado ([[Stack vs Heap em C]]). Guarde os argumentos num array próprio (`int ids[4]`) ou no *heap*.

## Compilar: `-pthread`

```bash
gcc programa.c -o programa -pthread
```

A *flag* `-pthread` liga a biblioteca e ativa as definições corretas ([[Bibliotecas Estáticas e Dinâmicas em C]]). No teste, com a `glibc` atual, o programa também **ligou sem a flag** (a parte de threads foi incorporada à biblioteca C), mas **use sempre** `-pthread` para o código ser portável e correto em outros sistemas.

---

# 🗂️ 3. O que é compartilhado e o que não é

Cada thread tem a sua **própria pilha** (variáveis locais e parâmetros) e os seus registradores; **todo o resto é comum** ([[Stack vs Heap em C]]):

| | Compartilhado entre as threads? |
|---|---|
| Variáveis **globais** e `static` | **sim** |
| Memória do ***heap*** (`malloc`) | **sim** |
| Código | **sim** |
| Descritores de arquivo | **sim** |
| Variáveis **locais** (pilha) | **não**: uma cópia por thread |
| `errno` | **não**: cada thread tem o seu |
| Variáveis `_Thread_local` | **não**: uma cópia por thread |

O especificador **`_Thread_local`** (C11) faz uma **global** ter **uma cópia por thread**. Teste: duas threads sucessivas incrementam uma global comum `g` e uma `_Thread_local tl`:

```c
static int g = 0;                        // compartilhada
static _Thread_local int tl = 0;         // uma cópia por thread
// em cada thread:  g += 1;  tl += 10 * id;
```

Saída medida:

```
thread 1: tl=10
thread 2: tl=20          ← cada thread começou do seu próprio tl = 0
g=2 (compartilhada), tl da main=0 (cada thread tem a sua)
```

`g` acumulou as duas somas (`2`), mas o `tl` do `main` continuou `0`: cada thread mexeu na **sua** cópia.

---

# 💥 4. A condição de corrida (*race condition*)

Como as threads compartilham variáveis, **duas threads mexendo na mesma variável ao mesmo tempo** podem se atrapalhar ([[Race Condition]]). O teste a seguir é o coração desta nota:

```c
static long contador = 0;
#define N 1000000

static void *incrementa(void *arg) {
    for (int i = 0; i < N; i++) contador++;      // 1 milhão de vezes
    return NULL;
}
// 4 threads rodando incrementa(), depois join em todas
```

O esperado: 4 threads × 1 000 000 = **4 000 000**. Medido, em três execuções seguidas:

```
SEM mutex: esperado 4000000, obtido 1960025
SEM mutex: esperado 4000000, obtido 2594514
SEM mutex: esperado 4000000, obtido 1673493
```

O resultado é **errado** e **diferente a cada execução**. Isso é o que torna esses bugs tão difíceis: nem sempre aparecem, e nunca do mesmo jeito.

## Por que acontece

`contador++` parece **uma** operação, mas é **três**:

```
1. LER    o valor de contador da memória para um registrador
2. SOMAR  1 no registrador
3. ESCREVER o registrador de volta na memória
```

Se duas threads se intercalam no meio desses passos, uma **apaga** o trabalho da outra:

```
 contador = 5
 Thread A:  lê 5 ─────────────► soma → 6 ─────────► escreve 6
 Thread B:       lê 5 ──► soma → 6 ──► escreve 6
                                                    contador = 6   (deveria ser 7!)
```

Duas somas aconteceram, mas só uma "valeu": uma **atualização perdida**.

## O detector: ThreadSanitizer

O gcc tem uma ferramenta que **detecta** esses acessos ([[Erros Clássicos de Memória em C]] mostra os outros *sanitizers*):

```bash
gcc -g -fsanitize=thread -pthread programa.c -o programa
```

Saída medida no programa acima:

```
WARNING: ThreadSanitizer: data race
  Write of size 8 at 0x... by thread T3:
  Previous write of size 8 at 0x... by thread T1:
SUMMARY: ThreadSanitizer: data race ... in incrementa
```

Ele apontou **a linha** e as **duas threads** que escreveram no mesmo lugar sem coordenação (*data race*).

---

# 🔒 5. A solução: o *mutex* (exclusão mútua)

> 💡 ***Mutex*** (*mutual exclusion*, "exclusão mútua"): uma **trava**. Só **uma thread por vez** pode estar com ela. Quem tentar pegar a trava ocupada **espera** até a dona soltá-la ([[Mutexes]], [[Regiões Críticas]]).

O trecho que **não pode** ser executado por duas threads ao mesmo tempo é a ***região crítica***. Colocamos a trava em volta dela:

```c
static pthread_mutex_t trava = PTHREAD_MUTEX_INITIALIZER;     // a trava, já inicializada

static void *incrementa(void *arg) {
    for (int i = 0; i < N; i++) {
        pthread_mutex_lock(&trava);        // pega a trava (espera se estiver ocupada)
        contador++;                        // região crítica: só UMA thread por vez aqui
        pthread_mutex_unlock(&trava);      // solta a trava
    }
    return NULL;
}
```

Medido: `COM mutex: esperado 4000000, obtido 4000000` ✅. A mesma trava impede que as três etapas (ler/somar/escrever) de uma thread sejam intercaladas com as de outra.

Regras de uso:

| Regra | Por quê |
|---|---|
| **Todo** acesso à variável compartilhada passa pela **mesma** trava | uma thread "esquecida" reabre a corrida |
| **Sempre** soltar o que se pegou (inclusive em saídas antecipadas) | senão as outras esperam para sempre |
| Manter a região crítica **pequena** | enquanto uma thread segura a trava, as outras ficam paradas |
| **Não** travar o mesmo `mutex` duas vezes seguidas na mesma thread | ela espera por si mesma: trava para sempre |

## O perigo do *deadlock*

Com **duas travas**, pode acontecer um **impasse** (*deadlock*): a thread A segura a trava 1 e espera a 2; a thread B segura a 2 e espera a 1. Ninguém avança. A defesa mais simples é sempre pegar as travas **na mesma ordem** em todas as threads. Mais em [[Mutexes]] e [[Fundamentos de Concorrência]].

---

# 📣 6. Variável de condição: esperar um evento

O `mutex` resolve "uma de cada vez". Mas e quando uma thread precisa **esperar até que algo aconteça** (por exemplo, "o dado chegou")? Ficar num laço verificando gasta o processador à toa ("espera ocupada": [[Exclusão mútua com espera ocupada]]). A **variável de condição** (*condition variable*) coloca a thread **para dormir** até alguém avisar ([[Dormir e Despertar]]).

O padrão (produtor/consumidor), medido:

```c
static pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;
static pthread_cond_t  c = PTHREAD_COND_INITIALIZER;
static int pronto = 0, dado = 0;

// PRODUTOR (thread): prepara o dado e avisa
pthread_mutex_lock(&m);
dado = 42; pronto = 1;
pthread_cond_signal(&c);               // acorda quem espera
pthread_mutex_unlock(&m);

// CONSUMIDOR (main): espera o aviso
pthread_mutex_lock(&m);
while (!pronto)                        // ① teste dentro de um while
    pthread_cond_wait(&c, &m);         // ② dorme E solta a trava, atomicamente
printf("recebeu %d\n", dado);          // ③ acordou: a trava é devolvida automaticamente
pthread_mutex_unlock(&m);
```

Saída medida:

```
[consumidor] esperando...
[produtor] dado=42 pronto, avisando
[consumidor] recebeu 42
```

O que cada parte faz:

- `pthread_cond_wait(&c, &m)` faz **duas coisas de uma vez**: **solta** o `mutex` (para o produtor poder travar e trabalhar) e **põe a thread para dormir**. Ao acordar, **pega o `mutex` de volta** antes de retornar.
- O **`while (!pronto)`** (e não um `if`) é obrigatório: uma thread pode **acordar sem ter sido avisada** (*spurious wakeup*) ou o evento pode ter sido consumido por outra thread. Reverificar a condição garante que o motivo da espera realmente passou.
- A **condição real** é a variável `pronto`, protegida pelo `mutex`; a variável de condição é só o **mecanismo de aviso**.

---

# ⚖️ 7. Funções que não são seguras em threads

Algumas funções da biblioteca padrão guardam **estado interno** (uma variável estática) e, por isso, **não são seguras** quando chamadas ao mesmo tempo por várias threads:

| Insegura | Alternativa segura | Por quê |
|---|---|---|
| `strtok` | `strtok_r` | guarda a posição numa variável estática |
| `rand` | `rand_r`, gerador por thread | estado global da sequência ([[stdlib e Utilitários em C]]) |
| `localtime`, `asctime` | `localtime_r`, `asctime_r` | devolvem um buffer estático |
| `strerror` | `strerror_r` | idem |

(`printf` e as demais funções de `stdio` **são** seguras por chamada, pois travam o próprio buffer por dentro, mas duas threads imprimindo podem **intercalar linhas**.) O `errno`, por sua vez, é **por thread**, então um erro em uma não contamina as outras ([[Tratamento de Erros em C]]).

---

# 🧯 8. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Acessar variável compartilhada **sem trava** | contagem errada, resultado diferente a cada execução | `mutex` em **todos** os acessos; testar com `-fsanitize=thread` |
| Não chamar `pthread_join` | o `main` termina e **mata** as threads | `join` em cada thread |
| Passar `&i` de um laço como argumento | a thread lê um `i` que já mudou | array de argumentos separado |
| Passar o endereço de uma **variável local** que sai de escopo | lixo / `Segmentation fault` | usar `malloc` ou uma variável que dure |
| Esquecer o `unlock` (inclusive em `return` antecipado) | as outras threads travam para sempre | um único ponto de saída (como o `goto limpeza` de [[Tratamento de Erros em C]]) |
| `lock` duas vezes no mesmo `mutex` pela mesma thread | trava a si própria | evitar chamadas aninhadas, ou `mutex` recursivo |
| Duas travas em ordens diferentes | ***deadlock*** | sempre a mesma ordem |
| `if (!pronto) cond_wait` | acorda sem condição verdadeira | `while` |
| Tratar `pthread_*` como `-1`/`errno` | erro ignorado | eles devolvem **o próprio código de erro** (0 = ok) |
| Usar `strtok`/`rand` em várias threads | resultados embaralhados | versões `_r` |
| Esquecer `-pthread` | pode não ligar/portar | `gcc ... -pthread` |
| Achar que "funcionou uma vez" prova correção | o bug aparece só às vezes | `-fsanitize=thread` e testes repetidos |

---

# ✅ Resumo do Conceito

- ***Thread*** = linha de execução **dentro de um processo**; threads do mesmo processo **compartilham a memória** (globais, *heap*, descritores) mas cada uma tem a **sua pilha**; mais leves que processos, porém **sem isolamento**
- **`pthread_create(&t, NULL, funcao, arg)`** (a função tem a forma `void *f(void *)`) e **`pthread_join(t, NULL)`** para esperar; retornam `0` ou **o código de erro** (não `-1`/`errno`); compile com **`-pthread`**
- Passe **um** argumento (ponteiro) e garanta que o endereço **continue válido**; `_Thread_local` dá **uma cópia por thread** (medido: `tl` 10 e 20, `main` fica 0), e `errno` é por thread
- **Condição de corrida:** `contador++` são 3 passos (ler, somar, escrever); 4 threads × 1 000 000 deram **1 960 025, 2 594 514 e 1 673 493** em vez de 4 000 000, resultado **diferente a cada execução**; o **ThreadSanitizer** (`-fsanitize=thread`) acusa o *data race*
- **`mutex`** (`pthread_mutex_lock`/`unlock`) protege a **região crítica**: uma thread por vez; com ele o total foi **4 000 000** exato; soltar sempre, região pequena, mesma trava em **todos** os acessos; cuidado com ***deadlock*** (duas travas: mesma ordem)
- **Variável de condição** (`pthread_cond_wait`/`signal`): dorme **soltando a trava** e acorda a pedido; sempre dentro de um **`while`** que reverifica a condição (*spurious wakeups*)
- Funções com estado interno (`strtok`, `rand`, `localtime`) **não são seguras** em threads: use as versões `_r`
- Se uma thread quebra (`Segmentation fault`), **o processo inteiro** cai

---

# 🔗 Conexões com outras anotações

- [[O Modelo Clássico de Thread]], [[Threads POSIX]] e [[Utilização de Threads]] — a teoria e o catálogo das chamadas `pthread_*`
- [[Implementando Threads em Kernel Space]] e [[Implementando Threads em User Space]] — como o sistema as implementa
- [[Race Condition]], [[Regiões Críticas]], [[Mutexes]], [[Semáforos]], [[Monitores]] e [[Dormir e Despertar]] — a teoria de sincronização
- [[Fundamentos de Concorrência]] — a mesma discussão em outro contexto
- [[Processos em C]] — a alternativa com memória **separada**
- [[Stack vs Heap em C]] — a pilha própria × o *heap* compartilhado
- [[Funções e Ponteiros em C]] — o ponteiro para função passado a `pthread_create`
- [[Erros Clássicos de Memória em C]] — outros *sanitizers* e erros de memória
- [[Tratamento de Erros em C]] — `errno` por thread e o padrão de limpeza
- [[stdlib e Utilitários em C]] — `rand` e funções não seguras
- [[Bibliotecas Estáticas e Dinâmicas em C]] — a *flag* `-pthread` e a ligação
- [[Servidores Single Threaded, Multi Threaded e Orientado a eventos]] — onde as threads aparecem na prática
