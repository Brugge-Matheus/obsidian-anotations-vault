---
tags:
  - c
  - c/biblioteca-padrao
  - c/stdlib
source: "Padrão ISO C (C17 §7.22: <stdlib.h>; §7.12 <math.h>; §7.27 <time.h>; <limits.h>, <float.h>, <stdint.h>); experimentos com gcc 13.3 e glibc em Linux x86-64"
---
# `stdlib` e Utilitários em C

📚 **Referência:** Padrão ISO C (C17 §7.22, `<stdlib.h>`) e experimentos reais com `gcc` 13.3 e glibc em Linux x86-64 | Anterior: [[Arquivos em C]] | Próxima: [[Tratamento de Erros em C]] | `malloc`/`free` em [[Alocação Dinâmica em C]] e `qsort` em [[Funções e Ponteiros em C]]

> 🧭 **Como ler esta nota:** `<stdlib.h>` é a "caixa de ferramentas" geral da biblioteca padrão: o que não é entrada/saída nem texto fica aqui. A nota começa com um **mapa** de todos os cabeçalhos padrão e depois aprofunda o que mais importa: **converter texto em número com segurança** (`atoi` × `strtol`), **números aleatórios** (`rand`, `srand`), **encerrar o programa** (`exit`, `atexit`), **ordenar e buscar** (`qsort`, `bsearch`, com um bug clássico) e pequenos utilitários (`abs`, `div`, `getenv`, `system`). No fim, um passeio por `math.h`, `time.h`, `limits.h` e outros.

---

# 🗺️ 1. O mapa da biblioteca padrão

> 💡 **Biblioteca padrão de C:** o conjunto de funções que **todo compilador C** oferece (definidas pelo padrão ISO), organizado em **cabeçalhos**. Você faz `#include <cabeçalho.h>` para **declará-las**; o código já está na **`libc`**, que o `gcc` liga sozinho ([[Bibliotecas Estáticas e Dinâmicas em C]]).

| Cabeçalho                                 | O que oferece                                         | Onde está na vault                                  |
| ----------------------------------------- | ----------------------------------------------------- | --------------------------------------------------- |
| `<stdio.h>`                               | entrada e saída, arquivos                             | [[Entrada e Saída (stdio) em C]], [[Arquivos em C]] |
| **`<stdlib.h>`**                          | **conversões, aleatórios, `exit`, `qsort`, `malloc`** | **esta nota**                                       |
| `<string.h>`                              | `strlen`, `strcpy`, `memcpy`...                       | [[Strings em C]]                                    |
| `<ctype.h>`                               | `isdigit`, `toupper`...                               | [[Strings em C]]                                    |
| `<math.h>`                                | `sqrt`, `pow`, `floor`...                             | seção 8                                             |
| `<time.h>`                                | data, hora, `clock`                                   | seção 8                                             |
| `<limits.h>`, `<float.h>`                 | limites dos tipos (`INT_MAX`, `DBL_EPSILON`)          | seção 8                                             |
| `<stdint.h>`, `<stdbool.h>`, `<stddef.h>` | `uint32_t`, `bool`, `size_t`, `NULL`                  | [[Tipos de Dados em C]]                             |
| `<errno.h>`                               | variável `errno` e códigos de erro                    | [[Tratamento de Erros em C]]                        |
| `<assert.h>`                              | `assert`                                              | [[Pré-processador em C]]                            |
| `<stdarg.h>`                              | funções variádicas                                    | [[Funções Variádicas em C]]                         |
| `<signal.h>`, `<setjmp.h>`                | sinais, saltos não locais                             | módulo *C e o Sistema Operacional*                  |

---

# 🔢 2. Converter texto em número

Dados chegam como **texto** (teclado, arquivo, argumentos de `main`). Para usá-los como número, é preciso **converter**. Há duas famílias, e uma delas é uma armadilha.

## 2.1 `atoi`: simples, mas **sem como saber se deu errado**

```c
int atoi(const char *s);       // "ASCII to integer"
```

Testado:

```
atoi("42")      → 42
atoi("  -7xyz") → -7       (ignora o lixo depois, sem avisar)
atoi("abc")     → 0        ← mesmo resultado de atoi("0")!
atoi("0")       → 0
```

O defeito é grave: **`atoi("abc")` e `atoi("0")` devolvem a mesma coisa (`0`)**, e não há como distinguir uma entrada inválida de um zero legítimo. Em estouro, o comportamento é **indefinido**. `atoi` (e `atof`, `atol`) servem para *scripts* rápidos; **não use em programas que validam entrada**.

## 2.2 `strtol`: a forma correta

```c
long strtol(const char *s, char **fim, int base);
```

| Parâmetro | Significado |
|---|---|
| `s` | o texto |
| **`fim`** | um `char **` onde a função grava **onde parou de ler** (pode ser `NULL` se você não precisa) |
| `base` | `10` decimal, `16` hexadecimal, `2` binário, **`0`** = detecta (`0x...` hex, `0...` octal) |

Com o **`fim`**, você descobre **o que foi consumido** e **o que sobrou**. Testado para vários textos (base 10):

| Texto | Valor | Sobrou (`fim`) | Consumiu | Leitura |
|---|---|---|---|---|
| `"42"` | 42 | `""` | 2 | tudo certo |
| `"  -7"` | -7 | `""` | 4 | pula espaços iniciais e aceita o sinal |
| `"12abc"` | 12 | `"abc"` | 2 | leu um número, **sobrou lixo** |
| `"abc"` | 0 | `"abc"` | **0** | **nenhum dígito** (nada consumido) |
| `""` | 0 | `""` | **0** | vazio |
| `"0x1F"` | 0 | `"x1F"` | 1 | base 10 não conhece `0x` |

A regra de ouro: **`fim == s`** significa "nada foi convertido", e **`*fim != '\0'`** significa "sobrou texto" (pode ser erro, ou apenas o fim do número).

## 2.3 Bases e estouro (`errno`)

```c
strtol("1F", NULL, 16)      // 31
strtol("0x1F", NULL, 0)     // 31   (base 0 detecta o prefixo 0x)
strtol("017", NULL, 0)      // 15   (prefixo 0 = octal!)
strtol("1011", NULL, 2)     // 11   (binário)
```

Num número grande demais, `strtol` devolve `LONG_MAX` (ou `LONG_MIN`) **e** coloca `errno = ERANGE` (de `<errno.h>`). Testado com `"99999999999999999999"`: o valor foi `9223372036854775807` e `errno` `34` (`ERANGE`). Como `errno` **pode ficar com valor de um erro anterior**, a prática é zerá-lo **antes** da chamada:

```c
errno = 0;
long v = strtol(s, &fim, 10);
if (errno == ERANGE) { /* estouro */ }
```

## 2.4 Uma função de conversão **completa e segura**

Juntando as verificações em um lugar só (testada):

```c
#include <errno.h>
#include <limits.h>
#include <stdlib.h>

int parse_int(const char *s, int *out) {          // 0 = sucesso, -1 = erro
    char *fim; errno = 0;
    long v = strtol(s, &fim, 10);
    if (fim == s)               return -1;        // nenhum dígito
    if (*fim != '\0')           return -1;        // sobrou lixo
    if (errno == ERANGE || v < INT_MIN || v > INT_MAX) return -1;   // não cabe num int
    *out = (int)v;
    return 0;
}
```

Resultados medidos:

| Entrada | Resultado |
|---|---|
| `"123"`, `"-45"` | ok |
| `"  8"` | ok (o `strtol` pula espaços **iniciais**) |
| `"12x"` | **erro** (sobrou `x`) |
| `""` | **erro** (nenhum dígito) |
| `"3000000000"` | **erro** (não cabe em `int`, apesar de caber em `long`) |
| `"8 "` | **erro** (espaço **final** é "lixo"; corte-o antes se quiser aceitá-lo) |

Essa é a forma de converter o que o usuário digita, depois de ler a linha com `fgets` ([[Entrada e Saída (stdio) em C]]).

## 2.5 Os outros: `strtod`, `strtoul`

- **`strtod(s, &fim)`** converte para `double`: `strtod("3.14abc", ...)` → `3.14`, `strtod("1e3", ...)` → `1000`; mesma lógica de `fim`.
- **`strtoul`** converte para `unsigned long`, mas com uma **pegadinha**: `strtoul("-1", NULL, 10)` devolve `18446744073709551615` (o `-1` "dá a volta"), sem erro. Rejeite o sinal `-` antes, se for o caso.

---

# 🎲 3. Números aleatórios: `rand` e `srand`

```c
int rand(void);           // devolve um inteiro entre 0 e RAND_MAX
void srand(unsigned semente);
```

`RAND_MAX` vale `2147483647` na glibc (o padrão exige só ao menos `32767`).

> 💡 **Pseudoaleatório:** os números **parecem** aleatórios, mas vêm de **uma fórmula** que parte de um valor inicial, a **semente** (*seed*). **Mesma semente = mesma sequência**, sempre.

Testado:

```
srand(42): 1483128881 708592740 71876166
srand(42): 1483128881 708592740 71876166   ← idêntica!
srand(7) : 1272579899 1863967299 1045618677
```

E, **sem chamar `srand`**, o programa se comporta como se tivesse chamado `srand(1)`: o primeiro `rand()` deu `1804289383` **em toda execução**. Por isso um programa que usa `rand()` sem `srand` sorteia **os mesmos números toda vez**.

## Variando a cada execução: semear com o relógio

```c
#include <time.h>
srand((unsigned)time(NULL));        // semente = segundos desde 1970: muda a cada execução
```

Chame `srand` **uma única vez**, no começo do programa (chamar a cada sorteio, dentro de um laço rápido, reinicia a sequência com a mesma semente e repete o número).

## Valores em uma faixa

```c
int dado   = 1 + rand() % 6;                    // 1 a 6
int entre  = min + rand() % (max - min + 1);    // min a max, inclusive
double r   = rand() / (double)RAND_MAX;         // real entre 0.0 e 1.0
```

Num teste com 60 000 lançamentos de um dado (`rand() % 6`), cada face saiu perto de 10 000 vezes: `10014 9912 10289 10041 9875 9869`, uma distribuição bem uniforme.

## Limites do `rand`

| Limite | Consequência |
|---|---|
| **Não é seguro** (previsível a partir da semente) | **nunca** use para senhas, tokens ou criptografia; use `getrandom`/`/dev/urandom` (POSIX) |
| **Qualidade varia** entre sistemas | resultados diferentes no Windows e no Linux, mesmo com a mesma semente |
| `% N` tem um pequeno **viés** quando `RAND_MAX + 1` não é múltiplo de `N` | irrelevante para jogos simples, mas existe |
| Não é *thread-safe* | em programas com *threads*, use gerador próprio |

---

# 🚪 4. Encerrar o programa: `exit`, `atexit`, `abort`

## 4.1 O código de saída

`main` devolve um `int` ao sistema: **`0` = sucesso**, **qualquer outro = erro**. As constantes **`EXIT_SUCCESS`** (`0`) e **`EXIT_FAILURE`** (`1`) deixam a intenção clara. O *shell* lê esse valor em **`$?`**, e é o que `if ./prog; then ...` e o `make` usam para saber se algo deu certo ([[Make e Build em C]]).

```
$ ./c5            # programa com return 0
$ echo $?
0
```

## 4.2 `exit`: terminar de qualquer lugar

`return` só encerra a **função atual**; para terminar o **programa** estando dentro de outra função, use `exit(código)`:

```c
static void fundo(void) {
    puts("em fundo(): chamando exit(3)");
    exit(3);                                  // termina o programa agora
    puts("nao chega aqui");
}
```

Testado: o código de saída do processo foi **`3`**, e a linha final **nunca** apareceu. Um `return` de `main` equivale a `exit` com o mesmo valor ([[Como C Funciona]]).

## 4.3 O que o `exit` faz antes de terminar

1. chama as funções registradas com **`atexit`**, em ordem **inversa**;
2. **descarrega e fecha** todos os streams abertos (`stdio`);
3. apaga arquivos criados com `tmpfile`;
4. devolve o código ao sistema.

```c
atexit(f1);                // registrada primeiro
atexit(f2);                // registrada depois
printf("sem newline, mas o exit descarrega");
exit(3);
```

Saída medida:

```
sem newline, mas o exit descarrega
atexit: f2 (registrada depois)
atexit: f1 (registrada primeiro)
```

O texto **sem `\n`** apareceu (porque o `exit` descarregou o buffer) e as funções do `atexit` rodaram em **ordem inversa** (**pilha**: a última registrada roda primeiro, como o `defer` do Go). É o lugar ideal para **limpeza global**: fechar um arquivo de *log*, liberar recursos.

## 4.4 As saídas "bruscas"

| Função | Comportamento |
|---|---|
| `exit(n)` | encerramento **normal** (passos acima) |
| `abort()` | termina **imediatamente** com sinal (`SIGABRT`); **não** descarrega buffers (o texto pendente se perde) |
| `_Exit(n)` / `_exit(n)` | termina **sem** `atexit` e **sem** descarregar a `stdio` |
| `quick_exit(n)` | variante (C11) com seus próprios *handlers* |

`abort` é o que `assert` chama ao falhar ([[Pré-processador em C]]); a perda do buffer aparece em [[Entrada e Saída (stdio) em C]].

---

# 🧮 5. Ordenar e buscar: `qsort` e `bsearch`

Já apresentados em [[Funções e Ponteiros em C]] (o `qsort` aceita **qualquer tipo** graças a `void *` e a um *callback* de comparação):

```c
void  qsort  (void *base, size_t n, size_t tam, int (*cmp)(const void *, const void *));
void *bsearch(const void *chave, const void *base, size_t n, size_t tam, int (*cmp)(const void *, const void *));
```

O **`bsearch`** faz **busca binária** (rápida, `O(log n)`) num array **já ordenado** com o **mesmo** *callback*, e devolve um **ponteiro** para o elemento achado (ou `NULL`). Testado em `{-2147483648, -5, 0, 3, 2147483647}`: `bsearch(3)` achou no índice `3` e `bsearch(4)` devolveu `NULL`.

## ⚠️ O bug clássico do *callback* com subtração

Muita gente escreve a comparação assim:

```c
int cmp_errado(const void *a, const void *b) {
    return *(const int *)a - *(const int *)b;       // parece certo, mas pode estourar
}
```

A subtração de dois `int` **estoura** quando os valores têm sinais opostos e módulos grandes (`INT_MAX - (-5)`). Testado em `{INT_MAX, -5, 3, INT_MIN, 0}`:

```
com subtração:      3  2147483647  -2147483648  -5  0       ← ORDEM ERRADA
com (x>y)-(x<y):   -2147483648  -5  0  3  2147483647      ← correto
```

O idioma seguro, que devolve `-1`, `0` ou `1` **sem aritmética que possa estourar**:

```c
int cmp_certo(const void *a, const void *b) {
    int x = *(const int *)a, y = *(const int *)b;
    return (x > y) - (x < y);
}
```

---

# ➗ 6. Pequenos utilitários inteiros

| Função | O que faz | Observação |
|---|---|---|
| `abs(n)`, `labs(n)`, `llabs(n)` | valor absoluto (`int`, `long`, `long long`) | `abs(INT_MIN)` é **indefinido** (não existe `+2147483648` em `int`); no teste devolveu `-2147483648` |
| `div(a, b)` | quociente **e** resto de uma vez (`div_t` com `.quot` e `.rem`) | `div(17,5)` → `3` e `2` |

Sobre a divisão de **negativos**: desde o C99, a divisão inteira **trunca em direção a zero**, e o sinal do resto **acompanha o dividendo**: `div(-17, 5)` dá quociente `-3` e resto **`-2`** (e `-17 % 5` também é `-2`). Para um módulo "sempre positivo" (útil em índices circulares): `((a % n) + n) % n` ([[Operadores em C]]).

---

# 🌍 7. Ambiente e sistema: `getenv` e `system`

```c
const char *h = getenv("HOME");          // valor de uma variável de ambiente, ou NULL
printf("HOME=%s\n", h ? h : "(nao definida)");
getenv("NAO_EXISTE");                    // NULL: sempre confira!

int rc = system("echo ola do shell");    // executa um comando no shell; devolve o status
```

| Função | Cuidados |
|---|---|
| **`getenv`** | devolve `NULL` se não existe; o texto devolvido **não deve ser alterado** (`const`) |
| **`system`** | roda por um **shell**: lento e **perigoso** com texto do usuário (*command injection*: `system("ls " + entrada)` com `entrada = "; rm -rf ~"`). Prefira `fork`+`exec` (módulo *C e o Sistema Operacional*) e **nunca** monte o comando com entrada não validada |

(Atenção à ordem: a saída de `echo` do `system` apareceu **antes** das linhas anteriores do `printf`, porque o `stdout` do programa estava **bufferizado** e o `echo` escreve direto. É o fenômeno da seção 3 de [[Entrada e Saída (stdio) em C]]; use `fflush(stdout)` antes de `system`.)

## Memória dinâmica

`malloc`, `calloc`, `realloc` e `free` também moram em `<stdlib.h>`: veja [[Alocação Dinâmica em C]], [[Stack vs Heap em C]] e [[Erros Clássicos de Memória em C]].

---

# 🧳 8. Passeio pelos outros cabeçalhos úteis

## `<math.h>`: matemática (e a flag `-lm`)

```c
#include <math.h>
sqrt(2)      // 1.4142      raiz quadrada
pow(2, 10)   // 1024        potência
floor(-2.5)  // -3          arredonda para baixo
ceil(2.1)    // 3           arredonda para cima
round(2.5)   // 3           arredonda ao mais próximo (meio: longe de zero)
fabs(-3.2)   // 3.2         valor absoluto de double (não use abs!)
fmod(7.5, 2) // 1.5         resto de divisão de double
hypot(3, 4)  // 5           sqrt(x² + y²)
```

Em muitos sistemas Linux, a `libm` **não é ligada por padrão**: sem `-lm`, o `gcc` reclama de `undefined reference to 'sqrt'` (medido). Compile com `gcc prog.c -o prog -lm` ([[Bibliotecas Estáticas e Dinâmicas em C]]; a **ordem** importa: `-lm` **depois** dos `.c`). Outros valores de ponto flutuante: `sqrt(-1)` dá `NaN` (impresso `-nan` na glibc) e `1.0 / 0` dá `inf`, sem travar o programa ([[Tipos de Dados em C]]).

## `<time.h>`: data, hora e tempo de CPU

| Função/tipo | O que faz |
|---|---|
| `time(NULL)` | segundos desde 1/1/1970 (a **época** Unix), tipo `time_t` (8 bytes aqui) |
| `gmtime`, `localtime` | convertem para `struct tm` (ano, mês, dia, hora...) |
| `strftime(buf, n, "%Y-%m-%d %H:%M:%S", &tm)` | formata como texto: `time_t = 86400 * 365` virou `1971-01-01 00:00:00` |
| `clock()` | **tempo de CPU** gasto pelo programa, em ticks (`CLOCKS_PER_SEC` = 1 000 000); serve para **medir trechos** de código |

## `<limits.h>` e `<float.h>`: os limites dos tipos

`INT_MAX` (`2147483647`), `INT_MIN`, `UINT_MAX` (`4294967295`), `LONG_MAX`, `CHAR_BIT` (`8`), `DBL_EPSILON` (`2.2e-16`), `FLT_DIG` (`6`)... Use-os em vez de escrever números: o código continua certo em outras plataformas ([[Tipos de Dados em C]], [[Conversões de Tipo em C]]).

## `<stdint.h>` e `<stdbool.h>`

Tipos de **tamanho fixo** (`int32_t`, `uint8_t`) com seus limites (`INT32_MAX`, `UINT8_MAX` = 255, `SIZE_MAX`), e `bool`/`true`/`false` (1 byte): essenciais em protocolos e hardware ([[Campos de Bits e Máscaras em C]]).

---

# 🧯 9. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Usar `atoi` para validar entrada | `"abc"` vira `0`, igual a `"0"` | `strtol` (+ `fim` e `errno`) |
| Não conferir `fim == s` e `*fim` | aceita `"12x"` ou `""` | verificar nenhum dígito e lixo restante |
| Esquecer `errno = 0` antes de `strtol` | `ERANGE` antigo confunde | zerar antes da chamada |
| `strtoul` com texto negativo | `-1` vira `18446744073709551615` | rejeitar o `-` antes |
| `rand()` sem `srand` | mesma sequência toda execução | `srand(time(NULL))` **uma vez** |
| `srand(time(NULL))` dentro do laço | repete o mesmo número | chamar só no início |
| `rand()` para segurança | previsível | `getrandom` / `/dev/urandom` |
| *Callback* de `qsort` com subtração | ordem errada em valores extremos (estouro) | `(x > y) - (x < y)` |
| `bsearch` em array não ordenado | resultado errado | ordenar com o mesmo critério |
| `abs(INT_MIN)` | comportamento indefinido | usar `long`/`llabs` |
| `system` com entrada do usuário | injeção de comandos | evitar; validar; usar `exec` |
| Esquecer `-lm` | `undefined reference to 'sqrt'` | `gcc ... -lm` (no fim) |
| Esperar que `exit` rode destrutores de variáveis locais | locais **não** são limpas | liberar antes ou usar `atexit` |
| `getenv` sem checar `NULL` | `Segmentation fault` ao usar | `if (h) ...` |

---

# ✅ Resumo do Conceito

- **`<stdlib.h>`** = conversões, aleatórios, `exit`/`atexit`, `qsort`/`bsearch`, `abs`/`div`, `getenv`/`system` e `malloc`/`free`; os demais cabeçalhos padrão (`stdio`, `string`, `math`, `time`, `limits`...) formam o resto da biblioteca padrão
- **Texto → número:** `atoi` **não detecta erro** (`"abc"` ≡ `"0"`); use **`strtol(s, &fim, base)`**: `fim == s` (nenhum dígito), `*fim != '\0'` (sobrou lixo), `errno == ERANGE` (estouro; zerar `errno` antes), conferir faixa do `int`; `base 0` detecta `0x`/`0`; `strtod` para `double`; cuidado com `strtoul("-1")`
- **`rand()`** é **pseudoaleatório**: mesma **semente** = mesma sequência; sem `srand` equivale a `srand(1)`; `srand(time(NULL))` **uma vez**; faixa `min + rand() % (max-min+1)`, real `rand()/(double)RAND_MAX`; **não** serve para segurança
- **Encerrar:** `return`/`exit(n)` (código `0` = sucesso, `EXIT_FAILURE`); `exit` roda os **`atexit`** em **ordem inversa**, descarrega e fecha os streams; `abort` e `_exit` **não** descarregam
- **`qsort`/`bsearch`:** *callback* com **`(x > y) - (x < y)`**, **nunca** subtração (estoura); `bsearch` exige array **ordenado**
- **Utilitários:** `abs(INT_MIN)` é indefinido; `div` dá quociente e resto (resto com o sinal do dividendo); `getenv` pode devolver `NULL`; **`system` é perigoso** com entrada do usuário
- **Extras:** `math.h` precisa de **`-lm`**; `time.h` (`time`, `strftime`, `clock`); `limits.h`/`float.h` para limites; `stdint.h`/`stdbool.h` para tamanhos fixos

---

# 🔗 Conexões com outras anotações

- [[Tratamento de Erros em C]] — `errno`, `ERANGE`, `perror` e os códigos de retorno
- [[Entrada e Saída (stdio) em C]] — `fgets` + `strtol` para ler números com segurança; buffers e `exit`
- [[Arquivos em C]] — `exit` descarrega arquivos abertos; `remove`/`rename`
- [[Strings em C]] — `strtol`, `<ctype.h>` e `<string.h>`
- [[Funções e Ponteiros em C]] — `qsort`, `bsearch` e *callbacks*
- [[Alocação Dinâmica em C]] — `malloc`, `calloc`, `realloc` e `free`
- [[Tipos de Dados em C]] — `<limits.h>`, `<stdint.h>`, `NaN` e `inf`
- [[Conversões de Tipo em C]] — conversões e faixas dos tipos inteiros
- [[Operadores em C]] — divisão e resto de negativos
- [[Bibliotecas Estáticas e Dinâmicas em C]] — `-lm` e a ordem dos argumentos de linkagem
- [[Make e Build em C]] — o código de saída como critério de sucesso
- [[Pré-processador em C]] — `assert`, `abort` e `NDEBUG`
- [[Como C Funciona]] — o `exit` implícito ao fim de `main`
