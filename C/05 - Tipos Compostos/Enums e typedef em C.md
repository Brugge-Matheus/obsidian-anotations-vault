---
tags:
  - c
  - c/tipos-compostos
source: "Padrão ISO C (C17/C23: enum, typedef, tipos incompletos/opacos); experimentos com gcc 13.3 (-Wall -Wextra, -Wswitch) em Linux x86-64"
---
# Enums e `typedef` em C

📚 **Referência:** Padrão ISO C (C17/C23) e experimentos reais com `gcc` 13.3 | Anterior: [[Unions em C]] | Próxima: [[Campos de Bits e Máscaras em C]] | Introdução rápida ao `enum` em [[Variáveis e Constantes em C]]

> 🧭 **Como ler esta nota:** duas ferramentas que servem para **dar nomes**: o `enum` dá nomes a **valores** (constantes legíveis em vez de "números mágicos") e o `typedef` dá nomes a **tipos** (apelidos). A primeira parte cobre o `enum` (valores, `switch` verificado, **flags**), a segunda o `typedef` (structs, ponteiros para função, **tipos opacos**) e a última junta os dois, com armadilhas e exercícios.

---

# 🔢 1. `enum`: nomes para valores

Imagine um programa que guarda o estado de um semáforo como `0`, `1` ou `2`. Daqui a um mês, o que significa `estado = 2`? Esse é o problema dos **números mágicos**. O `enum` resolve dando **nome** a cada valor:

> 💡 **`enum` (enumeração):** um tipo formado por um **conjunto de constantes inteiras com nome** (os *enumeradores*). O compilador numera sozinho: o primeiro vale **0**, e cada seguinte vale **o anterior + 1**, a menos que você escolha o valor.

```c
enum cor { VERMELHO, VERDE = 5, AZUL };      // VERMELHO=0  VERDE=5  AZUL=6
enum dia { SEG = 1, TER, QUA, QUI, SEX, SAB, DOM, N_DIAS = DOM };   // SEG=1 ... DOM=7, N_DIAS=7

enum cor c = AZUL;                           // o tipo é "enum cor" (as duas palavras)
```

Medido: `VERMELHO=0 VERDE=5 AZUL=6` e `SEG=1 DOM=7 N_DIAS=7`. O truque do `N_DIAS` (um último enumerador que repete ou conta o total) serve para dimensionar arrays: `double horas[N_DIAS + 1];`. Valores **repetidos** são permitidos.

## O que um enum **é** (e não é) em C

| Característica | Em C |
|---|---|
| Enumeradores | são constantes do tipo **`int`**, e podem ser usados em qualquer lugar onde se espera constante (`case`, tamanho de array) |
| Tamanho de `enum cor` | geralmente **4** bytes (medido), isto é, o de um `int` (o C23 permite escolher o tipo: `enum big : unsigned char {...}` dá **1** byte, medido com `-std=c2x`) |
| Segurança de tipos | **fraca**: `enum cor c = 42;` **compila** (nem aviso com `-Wall -Wextra`), e `AZUL + 1` é só `7` |
| Escopo dos nomes | os enumeradores ficam no **escopo ao redor**, não dentro do enum |

Ou seja, o `enum` é, na prática, **um grupo de `#define`s numerados com escopo e que o depurador conhece**, não um tipo "fechado" como em Go, Rust ou Java. Mesmo assim ele ajuda muito, porque o **compilador** e as **ferramentas** passam a entender o conjunto.

## Colisão de nomes

Como os enumeradores caem no escopo ao redor, **dois enums não podem usar o mesmo nome**:

```c
enum a { X, Y };
enum b { X, Z };       // erro: redeclaration of enumerator 'X'
```

Por isso se usa um **prefixo** (`COR_VERMELHO`, `STATUS_OK`) ou o estilo `MAIÚSCULAS`, as mesmas convenções de [[Convenções e Estilo]].

## `enum` + `switch`: o compilador confere

O melhor uso do `enum` é junto com `switch` ([[Controle de Fluxo em C]]). Se faltar algum valor, **`-Wall` avisa**:

```c
enum cor { VERMELHO, VERDE, AZUL };
switch (c) {
case VERMELHO: puts("v"); break;
case VERDE:    puts("g"); break;
}
// aviso: enumeration value 'AZUL' not handled in switch [-Wswitch]
```

Acrescentou uma cor nova no enum? O compilador aponta **todos** os `switch` que esqueceram dela. **Dica:** em `switch` sobre enum, **evite** o `default:` quando quer esse aviso, porque o `default` o silencia.

---

# 🚩 2. Flags: um enum de bits

Quando cada opção é um **sim/não** independente (permissões, opções), usa-se **potências de 2**, para que cada uma ocupe **um bit** e dê para combinar com `|` ([[Operadores em C]], seção de bits):

```c
enum perm { P_LER = 1u << 0,        // 001  (1)
            P_ESCREVER = 1u << 1,   // 010  (2)
            P_EXEC = 1u << 2 };     // 100  (4)

unsigned p = P_LER | P_ESCREVER;                 // 011 = 3  (liga duas flags)
int pode_escrever = (p & P_ESCREVER) != 0;       // 1   (testa)
int pode_exec     = (p & P_EXEC) != 0;           // 0
p &= ~P_ESCREVER;                                // 001 = 1  (desliga)
p ^= P_EXEC;                                     // 101      (inverte)
```

Medido: `perm=3 pode escrever=1 pode exec=0`, e depois de limpar a flag, `1`. Guarde o conjunto numa variável **`unsigned`** (e não no tipo `enum perm`), pois `P_LER | P_ESCREVER` **não é** nenhum enumerador. Os detalhes das quatro operações com máscaras (ligar, desligar, inverter, testar) estão em [[Campos de Bits e Máscaras em C]].

---

# 🏷️ 3. `typedef`: nomes para tipos

Escrever `struct pessoa` toda hora cansa, e declarações como `int (*)(const void *, const void *)` são ilegíveis. O `typedef` cria um **apelido** para um tipo **que já existe**.

> 💡 **`typedef`:** declara um **novo nome para um tipo**. Ele **não cria um tipo novo** (nem checagem extra): `byte` e `unsigned char` são **exatamente o mesmo tipo**.

A forma de ler: escreva como se fosse **declarar uma variável** e coloque `typedef` na frente; o nome da variável vira o **nome do tipo**:

```c
unsigned char b;              // declara uma VARIÁVEL b
typedef unsigned char byte;   // agora "byte" é um TIPO equivalente a unsigned char

byte x = 255;
```

## Aplicações

| Uso | Exemplo |
|---|---|
| **Abreviar `struct`** | `typedef struct ponto { int x, y; } ponto_t;` → `ponto_t p = {1, 2};` |
| **Tipo de função** | `typedef int (*cmp_fn)(const void *, const void *);` → `cmp_fn f = cmp;` ([[Funções e Ponteiros em C]]) |
| **Array** | `typedef int vec3[3];` → `vec3 v = {3, 1, 2};` (`sizeof(vec3)` = 12) |
| **Tipo "do domínio"** | `typedef unsigned int id_t;` (se mudar para 64 bits, muda **num** lugar) |
| **Portabilidade** | os tipos `uint8_t`, `size_t`, `int32_t` são `typedef`s do sistema ([[Tipos de Dados em C]]) |

Os exemplos, juntos, rodaram sem aviso: `byte=255 p=(1,2) n=7 v=1 2 3 sizeof vec3=12`.

## `typedef struct`: as formas comuns

```c
// Forma 1: nome da struct + apelido (recomendada quando a struct se refere a si mesma)
typedef struct no {
    int        v;
    struct no *prox;           // aqui o apelido ainda NÃO existe: use "struct no"
} no_t;

// Forma 2: struct anônima (sem nome de struct, só o apelido)
typedef struct { int x, y; } ponto_t;      // não pode ter "struct ponto_t *" dentro dela

no_t   n = {7, NULL};
ponto_t p = {1, 2};
```

Para uma **lista encadeada** ([[Structs em C]], seção 6) mantenha o nome `struct no`, pois o campo `prox` precisa dele **antes** de o apelido existir. A convenção de nomes: o sufixo **`_t`** (`ponto_t`) é comum, mas o padrão **POSIX reserva** `*_t` para o sistema, então muitos projetos usam `PascalCase` (`Ponto`) ou um prefixo do módulo (`geo_ponto`); escolha **uma** convenção e mantenha.

---

# 🔒 4. Tipo opaco: esconder a struct

O `typedef` é a base de um padrão importante: o **tipo opaco**. O `.h` só **anuncia** o tipo (sem os campos), e o `.c` define o conteúdo, de modo que quem usa a biblioteca **não consegue** mexer nos campos:

```c
/* pilha.h  (o que o usuário vê) */
typedef struct pilha pilha_t;              // declara o tipo, sem definir os campos
pilha_t *pilha_nova(void);
void     pilha_push(pilha_t *p, int v);
int      pilha_pop(pilha_t *p);
void     pilha_libera(pilha_t *p);

/* pilha.c  (a implementação) */
struct pilha { int *d; size_t n, cap; };   // a definição só existe aqui
```

Testado (compilado com ASan/UBSan, sem erros; `main` empilha `1` e `2` e desempilha `2 1`). Quem tentar acessar o campo de fora recebe um **erro de compilação**:

```c
pilha_t *p = pilha_nova();
return p->n;      // erro: invalid use of incomplete typedef 'pilha_t'
```

O usuário só tem **ponteiros** para `pilha_t` e só usa as **funções**; o autor pode **mudar a struct** (renomear campos, trocar o array por lista) sem quebrar ninguém. É o **encapsulamento** em C. É o mesmo modelo de `FILE *` da `stdio` (você usa `fopen`/`fclose` sem ver o que há dentro de `FILE`). O custo: o tipo só pode ser usado por **ponteiro** e precisa de funções de criar e **destruir** ([[Alocação Dinâmica em C]]).

---

# 🧯 5. Armadilhas

| Armadilha | Exemplo | Efeito | Correção |
|---|---|---|---|
| Esconder ponteiro num `typedef` | `typedef char *str; const str s = "abc";` | `const` vale para o **ponteiro**, não para o texto: `s[0] = 'X'` **compila sem aviso** | não esconder `*`; usar `const char *` |
| Esperar que `typedef` crie tipo seguro | `typedef int metro_t; typedef int seg_t;` | `metro_t m = seg;` compila | só documentação; para tipo "forte", use uma `struct` embrulhando |
| `char *a, b;` sem `typedef` | só `a` é ponteiro, `b` é `char` | (medido: `sizeof` 8 e 1) | `char *a; char *b;` |
| Atribuir qualquer inteiro a um enum | `enum cor c = 42;` | compila e vale `42` | validar a entrada; `switch` com `-Wswitch` |
| Duas `enum` com o mesmo nome de constante | `X` em dois enums | erro de redeclaração | prefixar (`COR_X`, `FORMA_X`) |
| `default:` em `switch` de enum | esconde `-Wswitch` | esquece valor novo | tratar todos os casos, sem `default` |
| Enum de flags guardado como `enum` | `perm = P_LER \| P_EXEC` | o resultado não é um enumerador | variável `unsigned` |
| `typedef` com sufixo `_t` em excesso | colisão com nomes do POSIX | confusão/conflito | prefixo do módulo |
| Usar o apelido da struct dentro dela mesma | `typedef struct { no_t *prox; } no_t;` | erro: o apelido ainda não existe | nomear a struct: `struct no *prox` |

---

# 🧪 6. Para praticar

1. Crie `enum dia` (`DOM`…`SAB`) e uma função `const char *nome_dia(enum dia d)` com `switch` **sem** `default`; acrescente `FERIADO` e veja o aviso `-Wswitch`.
2. Defina flags `OPT_VERBOSE`, `OPT_FORCE`, `OPT_DRY` (potências de 2) e escreva `liga`, `desliga`, `inverte` e `testa` com máscaras; imprima o estado em binário.
3. Faça `typedef struct { double re, im; } complexo_t;` e as funções `soma` e `mod` (por valor/ponteiro: [[Structs em C]]).
4. Declare `typedef int (*op_fn)(int, int);` e uma tabela `struct { const char *nome; op_fn f; } ops[] = {...}` com soma, subtração e multiplicação; escolha por nome.
5. Implemente um **tipo opaco** `contador_t` (`.h` e `.c` separados) com `contador_novo`, `incrementa`, `valor` e `libera`; verifique que acessar o campo de `main.c` não compila.
6. Mostre o problema de `typedef char *str; const str s = "abc";` e escreva a versão correta com `const char *`.

---

# ✅ Resumo do Conceito

- **`enum`**: nomes para **valores inteiros** (começa em 0, soma 1; dá para fixar valores); os enumeradores são constantes `int` no **escopo ao redor** (precisam de prefixo para não colidir); `sizeof` típico = 4; **não há checagem forte** (`enum cor c = 42;` compila)
- **`switch` sobre `enum`** sem `default` faz o `-Wswitch` apontar casos esquecidos
- **Flags**: enumeradores em **potências de 2** (`1u << n`), combinadas com `|`, testadas com `&`, desligadas com `&= ~`; guardar em `unsigned`
- **`typedef`**: apelido para um tipo **existente** (não cria tipo novo); a forma é "declarar uma variável com `typedef` na frente"; serve para `struct`, ponteiros para função, arrays e tipos de domínio
- **Struct auto-referente** mantém `struct no *prox` dentro, mesmo com `typedef`; **não esconda `*`** em `typedef` (`const` engana)
- **Tipo opaco**: `typedef struct x x_t;` no `.h` e a definição no `.c`: o usuário só usa ponteiros e funções (encapsulamento, como `FILE *`)

---

# 🔗 Conexões com outras anotações

- [[Variáveis e Constantes em C]] — o `enum` apresentado como constante, `#define` e `const`
- [[Structs em C]] — `typedef struct`, listas e a etiqueta de uma *tagged union*
- [[Unions em C]] — `enum tipo` como etiqueta + `switch`
- [[Campos de Bits e Máscaras em C]] — as operações de máscara usadas nas flags
- [[Funções e Ponteiros em C]] — `typedef` de ponteiro para função e *callbacks*
- [[Operadores em C]] — `|`, `&`, `~`, `^` e *shifts*
- [[Controle de Fluxo em C]] — `switch` e o aviso `-Wswitch`
- [[Tipos de Dados em C]] — `uint8_t`, `size_t` e outros apelidos de tipo da biblioteca padrão
- [[Convenções e Estilo]] — nomes de constantes, tipos e prefixos
- [[Alocação Dinâmica em C]] — criar/destruir tipos opacos
- [[Fases da Compilação]] — o `.h` e o `.c` de um tipo opaco (compilação separada)
