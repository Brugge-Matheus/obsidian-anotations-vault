---
tags:
  - c
  - c/tipos-compostos
  - c/memoria
source: "Padrão ISO C (C11: _Alignof/_Alignas, <stdalign.h>, <stddef.h> offsetof); experimentos com gcc 13.3 (-Wpadded, -fsanitize=undefined) em Linux x86-64"
---
# Alinhamento e Padding em C

📚 **Referência:** Padrão ISO C (C11/C17) e experimentos reais com `gcc` 13.3 em Linux x86-64 | Anterior: [[Structs em C]] | Próxima: [[Unions em C]] | Compare com a seção de layout em [[Structs]] (Go)

> 🧭 **Como ler esta nota:** parte do **mistério** (`sizeof` maior que a soma dos campos), explica a **regra do alinhamento**, mostra o **padding entre campos e no final**, ensina a **reordenar** campos para economizar memória, e termina com `packed` (e por que ele tem custo), `alignas`/`aligned_alloc` e as armadilhas (`memcmp`, ponteiro desalinhado). Todos os números abaixo foram **medidos** num x86-64 Linux com `gcc`; em outras plataformas eles podem mudar, e o padrão C **não** fixa esses valores.

---

# 🕵️ 1. O mistério: `sizeof` maior que a soma

```c
struct ruim { char a; int b; char c; };
// soma dos campos: 1 + 4 + 1 = 6 bytes
printf("%zu\n", sizeof(struct ruim));      // 12 !
```

Os campos somam **6** bytes, mas a struct ocupa **12**. Os 6 bytes que sobram são **padding** (enchimento): bytes **sem uso**, inseridos pelo compilador de propósito.

> 💡 **Padding:** bytes extras que o compilador coloca **entre campos** e **no final** da struct para que cada campo fique num endereço que o processador acessa de forma eficiente (e, em alguns casos, correta). Eles **não** pertencem a nenhum campo e têm **valor indefinido** (lixo).

Para ver onde cada campo caiu, use `offsetof` (de `<stddef.h>`), que devolve o **deslocamento em bytes** do campo desde o início da struct:

```c
#include <stddef.h>
offsetof(struct ruim, a)    // 0
offsetof(struct ruim, b)    // 4   ← o int não ficou no byte 1!
offsetof(struct ruim, c)    // 8
```

---

# 📐 2. A regra: alinhamento natural

> 💡 **Alinhamento (*alignment*):** exigência de que um valor fique num endereço **múltiplo de um número** (o seu alinhamento). Um `int` de 4 bytes, no nosso sistema, precisa estar num endereço **múltiplo de 4**; um `double`, **múltiplo de 8**.

A regra comum (alinhamento **natural**) é que o alinhamento de um tipo seja igual ao **seu próprio tamanho**. Medido com `sizeof` / `_Alignof` (tamanho/alinhamento):

| Tipo | Tamanho | Alinhamento |
|---|---|---|
| `char` | 1 | 1 |
| `short` | 2 | 2 |
| `int` / `float` | 4 | 4 |
| `long` / `double` / ponteiro | 8 | 8 |

**Por que existe?** A memória é lida pelo processador em **blocos** (palavras). Um `int` num endereço múltiplo de 4 é lido **de uma vez**; um que cruza a fronteira de dois blocos exige **duas leituras** e uma montagem (mais lento). Em algumas arquiteturas (certos ARM e microcontroladores), um acesso desalinhado causa **falha** (*bus error*). Pense numa **estante com prateleiras de 4 vagas**: um livro grosso que ocupa 4 vagas cabe numa prateleira; se ele começasse na vaga 2, atravessaria duas prateleiras.

O compilador então aplica **duas regras** ao montar a struct:

1. cada campo é colocado no **próximo endereço múltiplo do seu alinhamento** (sobra padding **antes** dele, se preciso);
2. o **tamanho total** é arredondado para um **múltiplo do maior alinhamento** entre os campos (padding **no final**).

---

# 🧮 3. Passo a passo com `struct ruim`

```c
struct ruim { char a; int b; char c; };
```

```
 byte:   0    1    2    3    4    5    6    7    8    9   10   11
       ┌────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┐
       │ a  │ ░░ │ ░░ │ ░░ │ b  │ b  │ b  │ b  │ c  │ ░░ │ ░░ │ ░░ │
       └────┴────┴────┴────┴────┴────┴────┴────┴────┴────┴────┴────┘
         ↑   └─ padding ─┘   ↑ múltiplo de 4          └ padding final ┘
        off 0               off 4                     off 8
```

- `a` (`char`) vai no byte **0**.
- `b` (`int`, alinhamento 4) **não pode** ir no byte 1: pula para o **4** (3 bytes de padding).
- `c` (`char`) vai no byte **8**.
- O maior alinhamento é 4 (`int`), então o total (9) é arredondado para **12**: mais 3 bytes de padding **no final**.

O porquê do padding **no final**: num **array** de structs, o 2º elemento começa logo após o 1º e **também** precisa ter `b` num endereço múltiplo de 4. Se o tamanho fosse 9, o segundo `b` cairia no byte 13 (desalinhado). Por isso `sizeof(struct)` é **sempre múltiplo do seu alinhamento**.

Dá para **ver** os bytes (incluindo o padding) de uma struct `{1, 2, 3}`:

```c
struct ruim r = {1, 2, 3};
unsigned char *p = (unsigned char *)&r;
for (size_t i = 0; i < sizeof r; i++) printf("%02x ", p[i]);
// 01 00 00 00 02 00 00 00 03 00 00 00
```

Atenção: aqui os bytes de padding apareceram **zerados** (`00`) porque `r` foi inicializada e o compilador zerou tudo; o padrão C **não garante** isso, e eles podem conter **lixo** (veja `memcmp` na seção 7). O compilador também avisa onde coloca padding com `-Wpadded` (`padding struct to align 'b'`, `padding struct size to alignment boundary with 3 bytes`).

---

# ♻️ 4. Reordenar os campos economiza memória

Como o padding depende da **ordem**, trocar a ordem pode reduzir o tamanho. A regra prática: **do maior alinhamento para o menor**.

```c
struct ruim { char a; int b; char c; };     // 12 bytes
struct bom  { int b; char a; char c; };     //  8 bytes   (b em 0, a em 4, c em 5, 2 de padding no final)
```

Medidas:

| Struct | Ordem dos campos | `sizeof` |
|---|---|---|
| `ruim` | `char, int, char` | **12** |
| `bom` | `int, char, char` | **8** |
| `g1` | `char, double, char` | **24** |
| `g2` | `double, char, char` | **16** |
| `g3` | `char, short, int, double` (já crescente) | **16** (`b` em 2, `c` em 4, `d` em 8) |

`g1` e `g2` têm os **mesmos** campos, mas `g1` desperdiça **8 bytes** por instância (7 de padding antes do `double` e 7 no final). Num array de **um milhão** de structs, isso são **8 MB** a mais, e **menos** structs cabem na *cache* do processador (mais lento). É o mesmo princípio que aparece em Go ([[Structs]], seção de layout).

> ⚠️ **Reordenar nem sempre é possível ou desejável:** a ordem pode ser exigida por um formato de arquivo/protocolo, ou fazer sentido para quem lê o código (campos relacionados juntos). Reordene em structs com **muitas instâncias**; em structs usadas poucas vezes, a **clareza** vale mais que 4 bytes.

## Structs aninhadas e arrays

- Uma struct **dentro** de outra obedece ao **alinhamento da interna**: em `struct emb { char a; struct ruim r; }`, `r` começa no byte **4** (alinhamento 4 de `ruim`), e o total é **16**.
- Um array de `struct vazio_fim { double d; char c; }` (9 bytes de dados, mas **16** de `sizeof`) com 2 elementos ocupa **32**: cada elemento paga o seu padding final.

---

# 📏 5. Consultando e controlando o alinhamento

| Ferramenta | O que faz | Exemplo |
|---|---|---|
| `sizeof(T)` | tamanho **com** padding | `sizeof(struct ruim)` → 12 |
| `offsetof(T, campo)` | posição do campo (`<stddef.h>`) | `offsetof(struct ruim, b)` → 4 |
| `_Alignof(T)` (ou `alignof`) | alinhamento exigido pelo tipo (`<stdalign.h>`) | `_Alignof(struct ruim)` → 4 |
| `_Alignas(n)` (ou `alignas(n)`) | exige alinhamento **maior** numa variável | `alignas(16) char buf[16];` |
| `aligned_alloc(n, tam)` | `malloc` com alinhamento escolhido | `aligned_alloc(64, 128)` |

`malloc` devolve memória alinhada para **qualquer** tipo comum (no teste, o endereço era múltiplo de 16), por isso `malloc(sizeof *p)` serve para qualquer struct ([[Alocação Dinâmica em C]]). Um alinhamento maior (64 bytes, a linha de *cache*; ou 16/32 para instruções vetoriais SIMD) é pedido com `alignas` (variáveis) ou `aligned_alloc` (heap, em que `tam` deve ser múltiplo do alinhamento).

## Verificando a suposição em tempo de compilação

Se o seu código **depende** do layout (um protocolo, um registrador), proteja-o com `static_assert` (C11): a compilação **falha** se o layout mudar:

```c
#include <assert.h>
static_assert(sizeof(struct bom) == 8, "layout de bom mudou");
static_assert(offsetof(struct bom, a) == 4, "offset de a mudou");
```

---

# 🗜️ 6. `packed`: tirar o padding (e o preço)

Às vezes o padding **atrapalha**: ao mapear um **cabeçalho de protocolo** ou um formato de arquivo byte a byte, a struct precisa ter **exatamente** o tamanho dos campos. Duas formas (extensões, não C padrão):

```c
struct pk { char a; int b; char c; } __attribute__((packed));    // GCC/Clang

#pragma pack(push, 1)                                            // GCC/Clang/MSVC
struct pk2 { char a; int b; char c; };
#pragma pack(pop)
```

Resultado medido: `sizeof` = **6** (sem padding) e `_Alignof` = **1**; `b` fica no offset **1** (desalinhado). O **preço**:

| Problema | Detalhe |
|---|---|
| **Acesso mais lento** | o `int` desalinhado pode exigir duas leituras |
| **Falha em algumas CPUs** | ARM antigos/microcontroladores podem dar *bus error* ao acessar `int` desalinhado |
| **Ponteiros perigosos** | `int *p = &s.b;` gera aviso `taking address of packed member ... may result in an unaligned pointer` (`-Waddress-of-packed-member`) |
| **Não portável** | `__attribute__`/`#pragma pack` não são C padrão; o layout de campos além do tamanho (endianness) continua a depender da máquina |

> ⚠️ **Usar `packed` para serializar é frágil.** Mesmo com `packed`, os bytes de um `int` dependem da **ordem de bytes** da máquina ([[Bits e Bytes]], [[Unions em C]]). A forma portável de ler/escrever um formato binário é **montar os bytes à mão** (com `shifts`: [[Campos de Bits e Máscaras em C]]) ou copiar com `memcpy`.

## Lendo um valor desalinhado do jeito certo

Se você tem um *buffer* de bytes e precisa de um `uint32_t` que começa num endereço **qualquer**, **não** converta o ponteiro:

```c
unsigned char buf[8] = {0, 0x44, 0x33, 0x22, 0x11, 0, 0, 0};

uint32_t *p = (uint32_t *)(buf + 1);   // ERRADO: ponteiro desalinhado = comportamento indefinido
printf("%08x\n", *p);
// UBSan: "load of misaligned address ... for type 'uint32_t', which requires 4 byte alignment"

uint32_t v;
memcpy(&v, buf + 1, sizeof v);          // CERTO: copia byte a byte para uma variável alinhada
printf("%08x\n", v);                    // 11223344 (em máquina little-endian)
```

`memcpy` com tamanho constante é otimizada pelo compilador para **uma** instrução quando a CPU permite, então não há custo e **não há risco**.

---

# 🧯 7. Armadilhas

## `memcmp` em struct: o padding atrapalha

```c
struct s { char a; int b; };               // 3 bytes de padding entre a e b
struct s x, y;
memset(&x, 0xAA, sizeof x);                 // preenche TUDO (inclusive padding) com AA
memset(&y, 0x55, sizeof y);                 // outro valor de enchimento
x.a = 1; x.b = 2;  y.a = 1; y.b = 2;
// campos iguais: sim     memcmp(&x, &y, sizeof x) == 0: não!
```

Os campos são **iguais**, mas `memcmp` olha **todos os bytes**, inclusive o padding (`AA` × `55`), e diz que diferem. Por isso, **compare campo a campo**. O mesmo vale para **calcular um *hash*** ou **gravar a struct em arquivo** com `fwrite(&s, sizeof s, 1, f)`: o padding (lixo) vai junto, e o arquivo muda de uma máquina/compilador para outro (e pode vazar dados que estavam na memória).

## Resumo das armadilhas

| Armadilha | Efeito | Correção |
|---|---|---|
| Supor `sizeof(struct)` = soma dos campos | `malloc` ou buffer do tamanho errado | `sizeof(struct x)` / `malloc(sizeof *p)` |
| `memcmp`/hash/`fwrite` da struct inteira | padding com lixo: resultados instáveis | campo a campo; serializar cada campo |
| Mapear bytes de rede/arquivo numa struct normal | padding e *endianness* diferentes | ler campo a campo (`memcpy`/*shifts*) |
| `packed` + ponteiro para o campo | acesso desalinhado: lento ou *crash* | copiar o valor (`memcpy`) |
| Converter `char *` para `int *` sem checar | comportamento indefinido (UBSan avisa) | `memcpy` para variável |
| Reordenar campos de struct de um **protocolo** | quebra a compatibilidade | manter a ordem e usar `static_assert` |
| Assumir os mesmos tamanhos em outra plataforma | `long` é 8 no Linux 64 bits e 4 no Windows | tipos de tamanho fixo (`uint32_t`) |

---

# 🧪 8. Para praticar

1. Sem rodar, calcule `sizeof` e os `offsetof` de `struct { char a; double b; short c; int d; }` e depois confirme com `printf`. Reordene para **minimizar** o tamanho e compare.
2. Compile uma struct com `-Wpadded` e identifique cada aviso (`padding struct to align`, `padding struct size to alignment boundary`) e a quantidade de bytes.
3. Escreva um programa que imprime os **bytes** de uma struct com `memset(&s, 0xAA, sizeof s)` antes de atribuir os campos e **mostre** onde está o padding.
4. Mostre com `memcmp` e com comparação campo a campo que duas structs "iguais" podem diferir; depois corrija escrevendo `int igual(const struct s *x, const struct s *y)`.
5. Declare um cabeçalho `packed` de 6 bytes (`uint8_t tipo; uint32_t tamanho; uint8_t flags;`) e use `static_assert` para garantir o tamanho; depois **leia** o campo `tamanho` de um *buffer* com `memcpy` e imprima o valor.
6. Provoque o aviso de UBSan lendo um `uint32_t *` desalinhado e depois conserte com `memcpy`.

---

# ✅ Resumo do Conceito

- **Alinhamento:** um tipo precisa ficar num endereço **múltiplo do seu alinhamento** (normalmente o próprio tamanho: `short` 2, `int` 4, `double`/ponteiro 8); a CPU lê mais rápido (e em algumas arquiteturas só funciona) com valores alinhados
- **Padding:** bytes de enchimento **entre** campos (para alinhar o próximo) e **no final** (para o `sizeof` ser múltiplo do maior alinhamento, e arrays continuarem alinhados); têm valor **indefinido**
- `struct { char; int; char; }` = **12**, soma 6; reordenar **do maior para o menor** (`int, char, char`) = **8**; `char, double, char` = 24 × `double, char, char` = 16
- **Ferramentas:** `sizeof` (com padding), `offsetof` (posição), `_Alignof`, `alignas`, `aligned_alloc`, `static_assert` para travar o layout, `-Wpadded` para ver o enchimento
- **`packed`** (`__attribute__((packed))`, `#pragma pack`) remove o padding, mas **desalinha**: mais lento, perigoso (*bus error*, ponteiro desalinhado) e **não padrão**
- **Não use** `memcmp`/hash/`fwrite` na struct inteira nem mapeie bytes de rede direto numa struct; leia campo a campo e use `memcpy` para valores desalinhados
- Nunca suponha tamanhos fixos entre plataformas: use `sizeof` e tipos de tamanho fixo

---

# 🔗 Conexões com outras anotações

- [[Structs em C]] — o tipo que sofre o padding; `malloc(sizeof *p)`
- [[Unions em C]] — o tamanho da union segue o **maior** campo e o maior alinhamento
- [[Campos de Bits e Máscaras em C]] — montar/ler formatos binários sem depender do layout da struct
- [[Alocação Dinâmica em C]] — `malloc` alinhado, `aligned_alloc`
- [[Tipos de Dados em C]] — tamanhos dos tipos (`sizeof`) e tipos de tamanho fixo
- [[Bits e Bytes]] — bytes, palavras e ordem dos bytes (*endianness*)
- [[Erros Clássicos de Memória em C]] — acesso desalinhado e *undefined behavior* (UBSan)
- [[Arrays em C]] — arrays de structs: cada elemento paga o seu padding final
- [[Structs]] — o mesmo conceito em Go (seção de layout e a regra de reordenação)
- [[Dispositivos de IO]] — registradores e dispositivos que exigem acesso alinhado
