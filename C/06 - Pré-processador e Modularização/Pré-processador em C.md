---
tags:
  - c
  - c/preprocessador
source: "Padrão ISO C (C17 §6.10: diretivas, macros, #, ##, __VA_ARGS__, predefinidas); manual do GCC (cpp); experimentos com gcc 13.3 (-E, -P, -dM, -H, -D) em Linux x86-64"
---
# Pré-processador em C

📚 **Referência:** Padrão ISO C (C17 §6.10) e o manual do `cpp` (pré-processador do GCC); todos os resultados abaixo foram **medidos** com `gcc` 13.3 | Anterior: [[Campos de Bits e Máscaras em C]] | Próxima: [[Arquivos de Cabeçalho em C]] | Visão geral das fases em [[Fases da Compilação]]

> 🧭 **Como ler esta nota:** primeiro **o que é** o pré-processador (um programa de **substituição de texto** que roda **antes** do compilador), depois as diretivas na ordem de uso: `#include`, `#define` (constantes e **macros com parâmetros**, com os **perigos** clássicos), `#` e `##`, macros variádicas, **compilação condicional** (`#if`/`#ifdef`, `-D`), macros predefinidas (`__FILE__`, `__LINE__`), `#error` e `assert`. No fim, **quando usar macro e quando usar função**. Como ver o resultado: `gcc -E`.

---

# 🧱 1. O que é o pré-processador

> 💡 **Pré-processador:** a **primeira fase** da compilação ([[Fases da Compilação]]). Ele lê o seu `.c` como **texto puro**, obedece às linhas que começam com `#` (as **diretivas**) e entrega ao compilador um novo texto. Ele **não entende C**: não sabe o que é `int`, função ou variável; só **copia, cola, troca e descarta** pedaços de texto.

Pense num **editor de texto automático** que, antes de você entregar o trabalho ao corretor (o compilador), faz **localizar-e-substituir**, **cola outros arquivos** e **apaga trechos** conforme instruções que você deixou escritas no próprio texto. O corretor só vê o resultado final.

| Diretiva | O que faz |
|---|---|
| `#include` | **cola** o conteúdo de outro arquivo |
| `#define` / `#undef` | cria / remove uma **macro** (substituição de texto) |
| `#if` / `#ifdef` / `#ifndef` / `#elif` / `#else` / `#endif` | **mantém ou descarta** trechos conforme uma condição |
| `#error` / `#warning` | **para** (ou avisa) a compilação com uma mensagem |
| `#pragma` | instrução especial para o compilador (depende dele) |
| `#line` | muda o número de linha/arquivo informado em erros (raro) |

## Como ver o que o pré-processador faz: `gcc -E`

```
$ gcc -E arquivo.c            # imprime o texto pré-processado
$ gcc -E -P arquivo.c         # idem, sem as marcações de linha (#  5 "arq.c")
$ gcc -dM -E -x c /dev/null   # lista TODAS as macros predefinidas
$ gcc -H -fsyntax-only arq.c  # mostra a árvore de #includes
```

Use `-E` sempre que uma macro produzir um erro estranho: o que o compilador reclama é o **texto expandido**, e não o que você escreveu.

---

# 📎 2. `#include`: colar arquivos

```c
#include <stdio.h>      // procura nos diretórios do SISTEMA (/usr/include ...)
#include "meu.h"        // procura primeiro na pasta do arquivo atual, depois nos do sistema
```

`#include` **cola o conteúdo inteiro** do arquivo naquele ponto: `#include <stdio.h>` faz o seu programa de 13 linhas virar centenas (a nota [[Fases da Compilação]] mediu 826 linhas). Com `gcc -H` dá para ver a cadeia: `stdio.h` inclui `features.h`, que inclui outros, e assim por diante, cada nível com um ponto a mais.

| Forma         | Quando usar                                               |
| ------------- | --------------------------------------------------------- |
| `<arquivo.h>` | cabeçalhos do **sistema** e de **bibliotecas** instaladas |
| `"arquivo.h"` | cabeçalhos do **seu projeto**                             |

Para dizer ao compilador **onde mais procurar** `"..."` e `<...>`, use `-I diretório` (`gcc -I include main.c`). O que vai **dentro** dos `.h`, como evitar a inclusão dupla e a diferença entre declarar e definir é assunto de [[Arquivos de Cabeçalho em C]].

---

# 🔤 3. `#define`: macros

## 3.1 Macro sem parâmetros (constante)

```c
#define PI 3.14159
#define TAMANHO 100

double area = PI * r * r;       // vira: 3.14159 * r * r
int v[TAMANHO];                 // vira: int v[100];
```

O pré-processador troca **cada ocorrência** do nome pelo texto. Não há tipo, escopo nem endereço (comparação com `const` e `enum` em [[Variáveis e Constantes em C]]; o `enum` em [[Enums e typedef em C]] é a melhor opção para **inteiros relacionados**). Convenção: nomes em **MAIÚSCULAS** para que se note que é macro ([[Convenções e Estilo]]).

Redefinir uma macro com **outro** valor gera aviso (`warning: "X" redefined`), e `#undef X` a remove daquele ponto em diante.

## 3.2 Macro com parâmetros (parece função, mas não é)

```c
#define QUADRADO(x) x * x
printf("%d\n", QUADRADO(2 + 1));        // esperava 9... imprime 5
```

Veja o que o pré-processador fez (`gcc -E -P`):

```c
printf("%d\n", 2 + 1 * 2 + 1);          // 2 + (1*2) + 1 = 5
```

> ⚠️ **A macro é substituição de TEXTO.** Os argumentos não são "calculados antes": o texto `2 + 1` é colado **cru**, e a precedência dos operadores ([[Operadores em C]]) faz o resto. Por isso a **regra de ouro**: coloque **parênteses** em cada parâmetro e no resultado todo.

```c
#define QUADRADO(x) ((x) * (x))
printf("%d\n", QUADRADO(2 + 1));        // ((2 + 1) * (2 + 1)) = 9
```

---

# 🪤 4. Os perigos das macros

## 4.1 Argumento com efeito colateral é avaliado mais de uma vez

```c
#define MAX(a, b) ((a) > (b) ? (a) : (b))

int i = 5, j = 3;
int m = MAX(i++, j);
// expande para: ((i++) > (j) ? (i++) : (j))    ← i++ aparece DUAS vezes
// resultado medido: m = 6, i = 7   (o i foi incrementado duas vezes!)
```

O mesmo vale para `QUADRADO(n++)`: com `n = 3`, resultou **12** (`3 * 4`) e `n = 5`; o `gcc` avisa `operation on 'n' may be undefined [-Wsequence-point]`. Com uma **função**, o argumento é avaliado **uma vez**: `max_i(k++, j)` devolve `5` e `k` vale `6` ([[Funções em C]]).

## 4.2 Macro com vários comandos quebra o `if` sem chaves

```c
#define MAU(x) printf("1\n"); printf("2\n")
if (ok) MAU(1);
puts("fim");
// expande para:  if (ok) printf("1\n");  printf("2\n");  ← o segundo printf fica FORA do if
// o gcc avisa: macro expands to multiple statements [-Wmultistatement-macros]
```

Com `ok = 0`, o programa **imprimiu `2`** mesmo assim, pois só o primeiro `printf` ficou dentro do `if`. A solução padrão é o idioma **`do { ... } while (0)`**:

```c
#define TROCA(t, a, b) do { t tmp = (a); (a) = (b); (b) = tmp; } while (0)

int a = 1, b = 2;
TROCA(int, a, b);        // a=2 b=1
if (cond) TROCA(int, a, b); else puts("nao");     // funciona com ; e else
```

O `do ... while (0)` forma **um único comando** (executa uma vez) que aceita o `;` no fim e cria um **bloco** próprio para a variável temporária `tmp` ([[Controle de Fluxo em C]]).

## 4.3 Sem tipo, sem depuração, mensagens de erro confusas

| Problema | Consequência |
|---|---|
| Não há **checagem de tipos** | `MAX("a", 3)` compila (avisos confusos) |
| Não aparece no **depurador** | não dá para fazer `print` de uma macro |
| Erros mostram o texto **expandido** | mensagens difíceis de ler |
| **Escopo global** do arquivo até o `#undef` | colisões com nomes de variáveis |
| Argumentos avaliados várias vezes | efeitos colaterais duplicados (4.1) |

> 💡 **Regra prática:** se der para escrever como **função** (`static inline`), escreva como função. Use macros para o que uma função **não** consegue fazer (seções 5, 6 e 7).

---

# 🔧 5. Operadores `#` e `##`

Dentro do corpo de uma macro com parâmetros existem dois operadores:

| Operador                   | O que faz                                    | Exemplo                          |
| -------------------------- | -------------------------------------------- | -------------------------------- |
| **`#x`** (*stringify*)     | transforma o argumento em **string literal** | `STR(ola mundo)` → `"ola mundo"` |
| **`a##b`** (*token paste*) | **cola** dois pedaços em um só nome          | `COLA(x, y)` → `xy`              |

```c
#define STR(x)  #x
#define COLA(a, b) a##b

printf("%s\n", STR(ola mundo));       // ola mundo
int xy = 7;
printf("%d\n", COLA(x, y));           // 7   (virou a variável xy)
```

## Pegadinha: expandir a macro **antes** de transformar em texto

```c
#define VERSAO 3
#define STR(x)  #x
#define XSTR(x) STR(x)

printf("%s | %s\n", STR(VERSAO), XSTR(VERSAO));      // VERSAO | 3
```

`STR(VERSAO)` aplica o `#` direto no **nome** e dá `"VERSAO"`. Com um nível extra (`XSTR`), o argumento é **expandido primeiro** (vira `3`) e depois transformado em texto: `"3"`. Esse truque de **dois níveis** é a forma padrão de converter o valor de uma macro em string.

## Uso poderoso: o *X-macro* (uma lista, vários usos)

Quando a **mesma lista** precisa gerar um `enum` **e** um array de nomes, escreve-se a lista **uma só vez**:

```c
#define CORES(X) X(VERMELHO) X(VERDE) X(AZUL)

#define COMO_ENUM(n) n,
#define COMO_STR(n)  #n,

enum cor { CORES(COMO_ENUM) N_CORES };                 // VERMELHO, VERDE, AZUL, N_CORES
static const char *nomes[] = { CORES(COMO_STR) };       // "VERMELHO", "VERDE", "AZUL"
// saída: 0=VERMELHO 1=VERDE 2=AZUL
```

Acrescentar uma cor é mexer em **um** lugar, e o `enum` e a tabela de nomes **nunca ficam dessincronizados** ([[Enums e typedef em C]]).

---

# 📋 6. Macros variádicas e macros predefinidas

## Número variável de argumentos

Como em [[Funções Variádicas em C]], `...` aceita argumentos extras, que a macro acessa por `__VA_ARGS__`:

```c
#define LOG(fmt, ...) printf("[%s:%d] " fmt "\n", __FILE__, __LINE__, __VA_ARGS__)

LOG("valor=%d", 42);        // saída medida: [pp1.c:21] valor=42
```

(Atenção: com **zero** argumentos extras, a vírgula antes de `__VA_ARGS__` fica sobrando em C padrão; o GCC tem a extensão `##__VA_ARGS__`, e o C23 traz `__VA_OPT__` para resolver.)

## Macros predefinidas

Alguns nomes já existem, preenchidos pelo compilador:

| Macro                                 | Valor                                                                      |
| ------------------------------------- | -------------------------------------------------------------------------- |
| `__FILE__`                            | nome do arquivo (`"pp1.c"`)                                                |
| `__LINE__`                            | número da linha atual (inteiro)                                            |
| `__DATE__`, `__TIME__`                | data e hora da compilação                                                  |
| `__STDC_VERSION__`                    | versão do padrão: **`201710L`** com `-std=c17`                             |
| `__func__`                            | nome da **função** atual (não é macro, é variável do compilador; `"main"`) |
| `__GNUC__`, `__linux__`, `__x86_64__` | compilador, SO e arquitetura (extensões do GCC; veja `gcc -dM -E`)         |

`__FILE__` e `__LINE__` são o que torna o `LOG` e o `assert` úteis: **cada chamada** informa **onde** ela está. Uma **função** não saberia de qual linha foi chamada; esse é o principal caso em que a macro **ganha** da função.

---

# 🔀 7. Compilação condicional

As diretivas `#if` e companhia **mantêm ou descartam** blocos **antes** da compilação; o trecho descartado **nem é compilado** (por isso não pode ter erro de tipos, mas precisa ter *tokens* válidos).

```c
#ifdef DEBUG                    // existe a macro DEBUG?
    puts("modo debug");
#else
    puts("modo release");
#endif

#if defined(__linux__) && !defined(_WIN32)      // condições com && || ! e defined()
    puts("linux");
#elif defined(_WIN32)
    puts("windows");
#else
#   error "sistema nao suportado"
#endif
```

| Diretiva | Significado |
|---|---|
| `#ifdef X` / `#if defined(X)` | X **está definida** |
| `#ifndef X` / `#if !defined(X)` | X **não** está definida |
| `#if EXPR` | EXPR (inteiro constante, com macros) é **diferente de zero** |
| `#elif`, `#else`, `#endif` | alternativas e fechamento |

## Definir macros pela linha de comando: `-D`

Em vez de editar o código, passe a macro ao compilar:

```
$ gcc -std=c17 pp1.c -o pp1            →  modo release
$ gcc -std=c17 -DDEBUG pp1.c -o pp1d   →  modo debug
$ gcc -DVERSAO=3 -DNOME='"abc"' ...    →  macros com valor
```

(`-DX` equivale a `#define X 1`; `-UX` faz `#undef X`.) É assim que se liga/desliga **depuração**, **recursos opcionais** e **código específico de plataforma**, sem alterar os fontes. Os pacotes e *Makefiles* de [[Make e Build em C]] fazem isso o tempo todo.

## `#error` e `#warning`

Servem para **barrar** configurações inválidas na hora de compilar:

```c
#if X > 1
#error "X nao pode ser > 1"        // a compilação PARA com esta mensagem
#endif
```

## `assert`: verificação que some em produção

`assert(condição)` (de `<assert.h>`) é uma macro que **aborta** com a linha da falha se a condição for falsa:

```c
#include <assert.h>
int x = 5;
assert(x > 10);
// pp7: pp7.c:3: main: Assertion `x > 10' failed.     (e o programa aborta)
```

Compilando com **`-DNDEBUG`**, o `assert` **vira nada** e o programa segue (`passou`). Por isso: **nunca** coloque código com **efeito necessário** dentro de um `assert` (`assert(fclose(f) == 0)` deixaria de fechar o arquivo em produção). É a **compilação condicional** em ação, e usa `__FILE__`, `__LINE__` e `__func__`.

---

# ⚖️ 8. Macro × função × `enum` × `const`

| Preciso de... | Melhor opção | Por quê |
|---|---|---|
| Constante **inteira** (tamanho de array, códigos) | `enum` | tem escopo, aparece no depurador |
| Constante **de outro tipo** (double, string) | `const` / `static const` (ou `#define` para string literal) | tem tipo e escopo |
| Operação pequena com **tipo** e sem surpresas | **`static inline`** função | argumentos avaliados **uma vez**, checagem de tipos |
| Operação **genérica** (funciona para qualquer tipo) | macro (ou `_Generic`) | função não é genérica em C |
| Usar `__FILE__`/`__LINE__` do **chamador** | macro | função não sabe de onde foi chamada |
| Gerar **código repetitivo** (X-macro, `#`, `##`) | macro | só o pré-processador faz |
| Ligar/desligar **trechos** por plataforma/configuração | `#if` / `-D` | o trecho nem é compilado |
| Evitar **inclusão dupla** de cabeçalho | `#ifndef` ou `#pragma once` | veja [[Arquivos de Cabeçalho em C]] |

### Um exemplo de armadilha clássica: tamanho de array

```c
#define ARRAY_LEN(a) (sizeof(a) / sizeof((a)[0]))

int v[10];
printf("%zu\n", ARRAY_LEN(v));          // 10   (correto)

void f(int v[]) { printf("%zu\n", ARRAY_LEN(v)); }     // dentro: 2 (!)
// aviso: 'sizeof' on array function parameter 'v' will return size of 'int *'
```

Dentro de `f`, `v` **é um ponteiro** (8 bytes, 2 ints): o array "decaiu" ([[Arrays e Ponteiros em C]], [[Arrays em C]]). A macro funciona só onde o `sizeof` enxerga o **array de verdade**. É o tipo de sutileza que as macros escondem: ela **parece** segura em todo lugar.

---

# 🧯 9. Erros comuns

| Erro | Exemplo | Efeito | Correção |
|---|---|---|---|
| Faltam parênteses nos parâmetros | `#define Q(x) x*x` | `Q(2+1)` = 5 | `((x) * (x))` |
| Argumento com efeito colateral | `MAX(i++, j)` | `i` incrementado duas vezes | função `static inline` |
| Macro de vários comandos sem `do-while(0)` | `if (c) MAU();` | só o 1º comando fica no `if` | `do { ... } while (0)` |
| `;` no fim do `#define` | `#define N 10;` | `int v[N];` vira `int v[10;];` | sem `;` |
| Espaço entre nome e `(` | `#define F (x) ...` | vira macro **sem** parâmetros | `#define F(x)` (sem espaço) |
| Macro no lugar de constante tipada | `#define PI 3` | sem tipo nem escopo | `static const double` |
| `STR(MACRO)` achando que expande | `#VERSAO` | texto `"VERSAO"` | dois níveis (`XSTR`) |
| Efeito necessário dentro de `assert` | `assert(f() == 0)` | some com `-DNDEBUG` | executar fora e testar o resultado |
| `#include` dentro de função ou depois do uso | cabeçalho tardio | erros de declaração | cabeçalhos no topo |
| Nome de macro igual a variável/função | `#define count 5` | troca onde não deve | prefixo e MAIÚSCULAS |
| Esperar que `#if` veja variáveis C | `#if x > 3` | `x` vira `0` | `#if` só enxerga macros e literais |

---

# ✅ Resumo do Conceito

- O **pré-processador** é a 1ª fase: **substituição de texto** antes do compilador; **não entende C**; `gcc -E` mostra o resultado (`-P` sem marcações, `-dM -E` lista macros predefinidas, `-H` mostra a árvore de includes)
- **`#include`**: cola o arquivo (`<>` sistema, `""` projeto; `-I` adiciona pastas)
- **`#define`**: constante (`#define N 10`) ou macro com parâmetros; **parênteses em cada parâmetro e no todo**; argumentos com efeito colateral são avaliados **várias vezes** (`MAX(i++, j)` incrementa duas vezes)
- **Macro de vários comandos**: use `do { ... } while (0)`; **`#x`** vira string, **`a##b`** cola nomes; **dois níveis** (`XSTR`) para expandir antes; **X-macro** gera `enum` e tabela de nomes de uma lista só
- **Macros variádicas** (`__VA_ARGS__`) e **predefinidas** (`__FILE__`, `__LINE__`, `__STDC_VERSION__`, `__func__`): úteis para *logs* e `assert`
- **Compilação condicional**: `#if`/`#ifdef`/`#elif`/`#else`/`#endif`, `-DNOME`/`-UNOME`, `#error`; **`assert`** some com `-DNDEBUG`
- **Prefira**: `enum` (inteiros), `const` (outros tipos), `static inline` (funções pequenas); macro **só** para o que ninguém mais faz (`__LINE__` do chamador, geração de código, genéricos, condicionais)

---

# 🔗 Conexões com outras anotações

- [[Arquivos de Cabeçalho em C]] — `#include`, *header guards* e o que vai nos `.h`
- [[Make e Build em C]] — `-D`, `-I` e flags de compilação automatizadas
- [[Fases da Compilação]] — o pré-processamento dentro da cadeia (`gcc -E`)
- [[O Compilador]] — flags, `-Wall` e `-std`
- [[Variáveis e Constantes em C]] — `#define` × `const` × `enum`
- [[Enums e typedef em C]] — `enum` como alternativa às macros e o X-macro
- [[Funções em C]] — função × macro; `static inline`
- [[Funções Variádicas em C]] — `...` e `va_list` (equivalente em macros: `__VA_ARGS__`)
- [[Operadores em C]] — precedência: por que os parênteses são obrigatórios
- [[Controle de Fluxo em C]] — o `do ... while` do idioma `do-while(0)`
- [[Arrays e Ponteiros em C]] — o *decay* que quebra `ARRAY_LEN` em funções
- [[Convenções e Estilo]] — nomes de macros em MAIÚSCULAS
- [[Arquivos de Cabeçalho e o Modelo de Execução]] — a visão do Tanenbaum sobre macros e `#include`
