---
tags:
  - c
  - c/modularizacao
  - c/preprocessador
source: "Padrão ISO C (C17: declaração × definição, tipos incompletos, linkagem); experimentos com gcc 13.3 e GNU ld (-Wall -Wextra, -E, -I) em Linux x86-64"
---
# Arquivos de Cabeçalho em C

📚 **Referência:** Padrão ISO C (C17) e experimentos reais com `gcc` 13.3 e `ld` | Anterior: [[Pré-processador em C]] | Próxima: [[static, extern e Linkagem em C]] | Visão geral em [[Arquivos de Cabeçalho e o Modelo de Execução]]

> 🧭 **Como ler esta nota:** parte do **problema** (um programa que não cabe num arquivo só), apresenta a divisão **`.h` × `.c`** e a regra central, **declaração × definição**, e depois os problemas que o `#include` traz e suas soluções: **inclusão dupla** (*include guards*), **dependência circular** (declaração antecipada), cabeçalhos **autossuficientes** e **o que nunca colocar num `.h`**. Termina com um projeto completo em módulos.

---

# 🧩 1. Por que dividir o programa

Programas reais não cabem em um `.c` só: ficam difíceis de ler, demoram a compilar (qualquer mudança recompila **tudo**) e não podem ser **reaproveitados**. A solução é a **compilação separada**: cada `.c` vira um `.o` à parte ([[Fases da Compilação]]) e o *linker* junta tudo.

Mas surge um problema: quando o `main.c` chama `soma(2, 3)`, que está **em outro arquivo**, o compilador (que olha **um arquivo por vez**) precisa saber **como é** a função `soma` (quantos parâmetros, de que tipos, o que devolve) para checar a chamada e gerar o código certo. A resposta é o **arquivo de cabeçalho**.

> 💡 **Arquivo de cabeçalho (`.h`, *header*):** um arquivo com as **declarações** do que um módulo oferece (protótipos de funções, tipos, constantes, macros). Quem quer **usar** o módulo faz `#include` dele. É a **interface** (o "cardápio"); o `.c` é a **implementação** (a "cozinha").

---

# 📋 2. Declaração × definição

Esta é a distinção mais importante da nota ([[Variáveis e Constantes em C]] já a mostrou para variáveis):

> 💡 **Declaração:** informa ao compilador que um nome **existe** e qual é o seu **tipo** (a "assinatura"). **Não reserva memória** nem gera código.
> 💡 **Definição:** **cria** de fato o objeto: reserva a memória da variável ou gera o código da função. Cada objeto deve ter **exatamente uma** definição em todo o programa (a **regra da definição única**), mas pode ter **várias** declarações idênticas.

| | **Declaração** | **Definição** |
|---|---|---|
| Função | `int soma(int a, int b);` (protótipo) | `int soma(int a, int b) { return a + b; }` |
| Variável global | `extern int chamadas;` | `int chamadas = 0;` |
| Tipo (`struct`, `typedef`, `enum`) | — (o tipo é a própria "definição") | `struct ponto { int x, y; };` |
| Quantas podem existir | **várias** (devem concordar) | **uma** só |
| Vai no... | **`.h`** | **`.c`** |

A palavra **`extern`** em `extern int chamadas;` significa "esta variável **existe em outro lugar**": é uma **declaração**, sem reservar memória. Sem o `extern`, `int chamadas;` num `.h` seria uma **definição** em cada `.c` que o incluísse (seção 6; detalhes em [[static, extern e Linkagem em C]]).

---

# 📁 3. Um módulo completo: `.h` + `.c` + `main.c`

```c
/* matematica.h : a INTERFACE (o que o módulo oferece) */
#ifndef MATEMATICA_H
#define MATEMATICA_H

int soma(int a, int b);          // declarações (protótipos)
int fatorial(int n);
extern int chamadas;             // declaração da variável global

#endif
```

```c
/* matematica.c : a IMPLEMENTAÇÃO */
#include "matematica.h"          // confere que as definições batem com as declarações

int chamadas = 0;                // DEFINIÇÃO (reserva a memória)
int soma(int a, int b)   { chamadas++; return a + b; }
int fatorial(int n)      { chamadas++; return n <= 1 ? 1 : n * fatorial(n - 1); }
```

```c
/* main.c : o usuário do módulo */
#include <stdio.h>
#include "matematica.h"

int main(void) {
    int s = soma(2, 3);
    int f = fatorial(5);
    printf("%d %d chamadas=%d\n", s, f, chamadas);     // 5 120 chamadas=6
    return 0;
}
```

```
$ gcc -std=c17 -Wall -Wextra -o app main.c matematica.c && ./app
5 120 chamadas=6
```

(`chamadas=6` = 1 chamada de `soma` + 5 de `fatorial`. Detalhe: se você colocasse tudo dentro de **um** `printf`, a ordem de avaliação dos argumentos é **não especificada** e o `gcc` leu `chamadas` **antes** das chamadas, imprimindo `0`; por isso as chamadas foram separadas, como em [[Funções em C]].)

```
   main.c ──(#include)──► matematica.h ◄──(#include)── matematica.c
      │                                                     │
   gcc -c                                                gcc -c
      ▼                                                     ▼
   main.o  ─────────────── linker (ld) ───────────────► matematica.o
                                 │
                                 ▼
                                app
```

Os dois `.c` são compilados **separadamente**; o `main.o` contém uma **referência pendente** a `soma` (símbolo `U`) que o linker liga à definição em `matematica.o` ([[Fases da Compilação]]). O cabeçalho é a **garantia** de que os dois lados concordam.

## Por que o `.c` inclui o seu próprio `.h`

`matematica.c` faz `#include "matematica.h"` para que o **compilador compare** as declarações com as definições. Se você mudar o tipo de `soma` num lado e esquecer o outro, **dá erro de compilação** na hora, em vez de um bug misterioso na execução.

## O que acontece sem o cabeçalho

| Situação | Resultado medido |
|---|---|
| Chamar `soma(2, 3)` **sem** declarar nada | `warning: implicit declaration of function 'soma' [-Wimplicit-function-declaration]` (e em C99+ isso é um erro conceitual: o compilador **adivinha** o tipo) |
| Declarar **à mão, errado** (`double soma(double, double);`) e linkar com a `int soma(int, int)` | compila **sem erro**, e imprime **`2.000000`** (lixo!): o linker não confere tipos; só o `.h` compartilhado impede isso |

Por isso a regra: **a declaração de uma função vive em UM `.h`**, incluído **tanto** por quem a define **quanto** por quem a usa. Nunca copie protótipos à mão em vários `.c`.

---

# 🔁 4. Inclusão dupla e *include guards*

Como `#include` **cola** o texto ([[Pré-processador em C]]), incluir o mesmo `.h` duas vezes (direta ou indiretamente) repete o conteúdo. Para `struct`, `typedef` ou `enum`, isso é erro:

```c
/* ponto.h */
struct ponto { int x, y; };

/* a.h */
#include "ponto.h"
struct ponto a_origem(void);

/* main.c */
#include "ponto.h"        // 1ª vez
#include "a.h"            // a.h inclui ponto.h de novo: 2ª vez!
```

```
ponto.h:1:8: error: redefinition of 'struct ponto'
```

Isso é muito comum: `main.c` inclui `ponto.h` **e** `a.h` (que também inclui `ponto.h`). Quanto maior o projeto, mais caminhos de inclusão se cruzam.

## Solução 1: *include guard* (padrão ISO)

```c
/* ponto.h */
#ifndef PONTO_H           // "se PONTO_H NÃO estiver definido..."
#define PONTO_H           // "...defina-o e leia o conteúdo"
struct ponto { int x, y; };
#endif                    // fim: nas inclusões seguintes, PONTO_H já existe e tudo é pulado
```

Na **1ª** inclusão, `PONTO_H` não existe: o conteúdo entra e a macro é definida. Nas **seguintes**, ela já existe e o pré-processador **descarta tudo** até o `#endif`. Testado: com a guarda, `main.c` compila sem erro.

**O nome da guarda:** use algo **único** do projeto, em geral o nome do arquivo em maiúsculas (`PONTO_H`, ou `PROJ_PONTO_H` em projetos grandes). Dois cabeçalhos com a mesma guarda fariam um deles ser **ignorado** silenciosamente.

## Solução 2: `#pragma once`

```c
#pragma once
struct ponto { int x, y; };
```

Mais curto, sem risco de nome repetido, e suportado por **GCC, Clang e MSVC**. Também funcionou no teste. Não é do padrão ISO (mas é universalmente aceito), e pode confundir em casos raros (arquivo copiado/ligado por *symlink* em dois caminhos). Use **um** dos dois de forma consistente no projeto.

---

# 🔄 5. Dependência circular e declaração antecipada

Dois tipos que se referem um ao outro (`pessoa` tem uma `empresa`, `empresa` tem um chefe `pessoa`) formam um **ciclo** de `#include`. O que fazer depende de **como** um tipo usa o outro:

| Uso | Precisa da definição completa do outro? |
|---|---|
| **Ponteiro** (`struct empresa *emp;`) | **Não**: basta saber que `struct empresa` **existe** |
| **Por valor** (`struct empresa emp;`) | **Sim**: o compilador precisa do **tamanho** |

Se os dois se contêm **por valor**, é impossível (tamanho infinito, como na nota [[Structs em C]]); o teste confirma: `error: field 'chefe' has incomplete type`.

Mas se pelo menos um lado usa **ponteiro**, a solução é a **declaração antecipada** (*forward declaration*): anunciar o nome do tipo **sem** definir os campos, no lugar de incluir o outro cabeçalho.

```c
/* pessoa.h */
#ifndef PESSOA_H
#define PESSOA_H
struct empresa;                                   // declaração antecipada: "existe uma struct empresa"
struct pessoa { char nome[10]; struct empresa *emp; };   // só ponteiro: basta
#endif

/* empresa.h */
#ifndef EMPRESA_H
#define EMPRESA_H
struct pessoa;
struct empresa { char nome[10]; struct pessoa *chefe; };
#endif
```

> 💡 **Tipo incompleto:** um tipo declarado (`struct empresa;`) mas ainda **não definido**. Pode-se criar **ponteiros** para ele, mas não variáveis, nem `sizeof`, nem acessar campos. É também a base do **tipo opaco** de [[Enums e typedef em C]].

Vantagem extra: um `.h` que usa só `struct x *` pode **evitar** o `#include` do outro cabeçalho, deixando o projeto **compilando mais rápido** (menos texto para processar) e as dependências mais claras. O `.c` correspondente inclui o cabeçalho completo quando precisar dos campos.

---

# 🧪 6. O que colocar (e o que nunca colocar) num `.h`

| ✅ Coloque no `.h` | ❌ Não coloque no `.h` |
|---|---|
| **Protótipos** das funções públicas | **Definições** de funções (corpo) |
| `struct`, `union`, `enum`, `typedef` | **Definições** de variáveis globais (`int x = 0;`) |
| `extern int x;` (declaração de globais) | Variáveis `static` (cada `.c` ganha uma cópia) |
| Macros e constantes (`#define`, `enum`) | Código executável solto (fora de função) |
| Funções `static inline` **pequenas** | Detalhes **internos** (que o usuário não deveria ver) |
| `#include` do que o **próprio `.h` precisa** | `#include` desnecessários (inflam a compilação) |

## O erro clássico: definição no cabeçalho

```c
/* util.h  (ERRADO) */
#ifndef UTIL_H
#define UTIL_H
int contador = 0;               // DEFINIÇÃO de variável
int dobro(int x) { return 2 * x; }   // DEFINIÇÃO de função
#endif
```

Se **dois** `.c` (`a.c` e `b.c`) incluem `util.h`, **cada um** gera sua própria `contador` e sua própria `dobro`, e o linker reclama (a *include guard* **não** ajuda: ela vale **por arquivo**, e cada `.c` é compilado sozinho):

```
multiple definition of `contador'; ... first defined here
multiple definition of `dobro'; ... first defined here
```

A correção:

```c
/* util.h  (CERTO) */
#ifndef UTIL_H
#define UTIL_H
extern int contador;                                    // declaração
static inline int dobro(int x) { return 2 * x; }        // cada .c fica com uma cópia privada: sem conflito
#endif

/* util.c */
int contador = 0;                                       // a ÚNICA definição
```

Testado: com `extern` no `.h` e a definição só em `util.c`, `a.c`, `b.c` e `util.c` linkam sem erro. Funções pequenas que **devem** ser *inlined* em todos os arquivos vão no `.h` como **`static inline`** (a palavra `static` dá a cada `.c` a sua cópia: [[static, extern e Linkagem em C]]).

## `static` num `.h`: cada `.c` ganha uma cópia

```c
/* h.h */
static int n = 0;       // CADA .c que incluir terá o seu próprio n
```

Num teste, `a.c` incrementou `n` duas vezes (`ler_a()` devolveu `2`) e `main.c` leu o **seu** `n` e viu `0`: são **variáveis diferentes** com o mesmo nome. Quase sempre isso **não** é o que se quer. Para uma global compartilhada, use `extern` + uma definição.

---

# 🧰 7. Cabeçalho autossuficiente e `-I`

## Autossuficiente (*self-contained*)

Um `.h` bem escrito **compila sozinho**, sem depender de quem o inclui ter incluído algo antes. Exemplo de um que **não** é:

```c
/* fila.h  (ERRADO) */
size_t fila_tamanho(void);          // usa size_t sem incluir <stddef.h>
```

```
fila.h:3:1: error: unknown type name 'size_t'
```

Corrigindo: `#include <stddef.h>` **dentro** do `fila.h`. A regra: **cada `.h` inclui tudo de que ele próprio precisa**, e nada além. Um bom teste é a primeira linha do `fila.c` ser `#include "fila.h"` (**antes** dos cabeçalhos do sistema): se o `.h` depender de algo, o erro aparece na hora.

## Onde o `gcc` procura os cabeçalhos

```c
#include <lib.h>        // erro se lib.h não está nos diretórios do sistema ou em -I
```

```
$ gcc -c src/main.c
src/main.c:1:10: fatal error: lib.h: No such file or directory
$ gcc -I include -c src/main.c        # adiciona a pasta include/ à busca
```

A organização habitual de um projeto:

```
projeto/
├── include/      ← cabeçalhos PÚBLICOS (a interface)
│   └── lib.h
├── src/          ← implementações (.c) e cabeçalhos privados
│   ├── main.c
│   └── lib.c
└── Makefile      ← automatiza a compilação (Make e Build em C)
```

---

# 🧯 8. Erros comuns

| Erro | Exemplo | Efeito | Correção |
|---|---|---|---|
| Sem *include guard* | `.h` sem `#ifndef` | `redefinition of 'struct x'` | guarda ou `#pragma once` |
| Mesma guarda em dois `.h` | `#ifndef UTIL_H` repetido | um `.h` é **ignorado** | nomes únicos |
| Definição de variável/função no `.h` | `int x = 0;` | `multiple definition` ao linkar | `extern` no `.h`, definição no `.c` |
| Protótipo copiado à mão em vários `.c` | `double soma(double, double);` | compila e dá **lixo** em execução | um `.h` incluído por todos |
| `.c` não inclui o seu próprio `.h` | divergência de assinaturas | erro só em execução | `#include "x.h"` no início do `x.c` |
| `.h` não autossuficiente | usa `size_t` sem `<stddef.h>` | `unknown type name` | incluir o que se usa |
| `#include` de `.c` | `#include "util.c"` | definições duplicadas | só `.h`; compilar o `.c` à parte |
| Ciclo de includes com tipos por valor | `pessoa` ⟷ `empresa` | `field has incomplete type` | ponteiros + declaração antecipada |
| `static` no `.h` esperando compartilhar | `static int n;` | cada `.c` tem a sua `n` | `extern` + definição no `.c` |
| `<arq.h>` para arquivo do projeto | `#include <lib.h>` | `No such file` sem `-I` | `"lib.h"` ou `-I` |
| Expor detalhes internos no `.h` | campos de struct internos | o usuário depende deles | tipo opaco |

---

# ✅ Resumo do Conceito

- **`.h`** = **interface** (declarações); **`.c`** = **implementação** (definições); a compilação separada gera um `.o` por `.c`, e o *linker* os une
- **Declaração** (nome + tipo; sem memória; várias permitidas) × **definição** (cria o objeto; **uma só**); `extern int x;` declara, `int x = 0;` define
- O `.c` inclui o **seu próprio** `.h` para o compilador **conferir** as assinaturas; protótipo **copiado à mão** pode compilar e dar lixo (medido: `2.000000`)
- **Inclusão dupla** quebra tipos (`redefinition of 'struct ponto'`): use ***include guard*** (`#ifndef/#define/#endif`, nome único) ou `#pragma once`
- **Ciclos**: tipos incompletos e **declaração antecipada** (`struct empresa;`) quando se usa só **ponteiro**; por valor exige a definição completa
- **No `.h` vão**: protótipos, tipos, `extern`, macros, `static inline` pequenas; **nunca** definições de variáveis ou funções comuns (erro `multiple definition`)
- **Autossuficiente**: o `.h` inclui o que usa; `-I pasta` ensina o `gcc` onde achar cabeçalhos; separar `include/` (público) de `src/`

---

# 🔗 Conexões com outras anotações

- [[Pré-processador em C]] — `#include`, `#ifndef` e `#pragma once` como diretivas
- [[static, extern e Linkagem em C]] — o que `extern` e `static` fazem com a visibilidade entre arquivos
- [[Bibliotecas Estáticas e Dinâmicas em C]] — empacotar vários `.o` com seus `.h` numa biblioteca
- [[Make e Build em C]] — recompilar só o que mudou, inclusive quando um `.h` muda
- [[Fases da Compilação]] — compilação separada, símbolos `U`/`T` e o *linker*
- [[Structs em C]] — tipos incompletos e ponteiros para o próprio tipo
- [[Enums e typedef em C]] — tipo opaco: `typedef struct x x_t;` no `.h`
- [[Funções em C]] — protótipos e declaração × definição de funções
- [[Variáveis e Constantes em C]] — declaração × definição de variáveis
- [[Arquivos de Cabeçalho e o Modelo de Execução]] — a visão do Tanenbaum sobre cabeçalhos e grandes projetos
- [[Convenções e Estilo]] — nomes de guardas e organização de arquivos
