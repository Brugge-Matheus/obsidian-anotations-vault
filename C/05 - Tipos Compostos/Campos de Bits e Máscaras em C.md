---
tags:
  - c
  - c/tipos-compostos
  - c/bits
  - c/hardware
source: "Padrão ISO C (C17: bit-fields §6.7.2.1, volatile); experimentos com gcc 13.3 (-Wall -Wextra, -O2 -S) em Linux x86-64"
---
# Campos de Bits e Máscaras em C

📚 **Referência:** Padrão ISO C (C17) e experimentos reais com `gcc` 13.3 em Linux x86-64 | Anterior: [[Enums e typedef em C]] | Próxima: *O Pré-processador* | Operadores bit a bit em [[Operadores em C]]

> 🧭 **Como ler esta nota:** há **duas formas** de mexer em bits dentro de um número. A primeira, **campos de bits** (*bit-fields*), deixa o compilador cuidar de tudo: você declara `unsigned modo:3;` e usa `r.modo = 5`. A segunda, **máscaras e *shifts***, faz isso à mão com `|`, `&`, `<<`, `>>` ([[Operadores em C]]). A nota mostra as duas, **compara**, e aplica em **protocolos** (empacotar/desempacotar cabeçalhos) e **registradores de hardware** (`volatile`). As quatro operações básicas de máscara já estão em [[Operadores em C]] e aqui são só **aplicadas**.

---

# 🧩 1. Campos de bits (*bit-fields*)

> 💡 **Campo de bits:** um membro de struct cujo tamanho é dado **em bits**, com `: largura` depois do nome. Vários campos pequenos são **empacotados** dentro de um mesmo inteiro.

Pense numa **caixa de ovos** em vez de uma caixa por ovo: vários valores minúsculos dividem o mesmo espaço.

```c
struct flags { unsigned a:1; unsigned b:3; unsigned c:4; };    // 1 + 3 + 4 = 8 bits

struct flags f = {0};
f.a = 1;      // cabe em 1 bit  (0 ou 1)
f.b = 5;      // cabe em 3 bits (0 a 7)
f.c = 9;      // cabe em 4 bits (0 a 15)
```

Medido neste sistema: `sizeof(struct flags)` = **4** (o compilador usa uma unidade `unsigned` de 4 bytes, mesmo usando só 8 bits), e os bytes ficam `0x9b`:

```
 bit:   7   6   5   4 | 3   2   1 | 0
       ┌───────────────┬───────────┬───┐
       │   c = 9 (4b)  │  b = 5(3b)│a=1│  =  1001 | 101 | 1  =  0x9B
       └───────────────┴───────────┴───┘
```

O primeiro campo ocupa os **bits menos significativos** (no `gcc` x86). Isso é um **detalhe da implementação**, não do padrão C (seção 3).

## Regras e comportamentos medidos

| Situação | Resultado medido |
|---|---|
| `f.b = 9;` (9 = `1001`, não cabe em 3 bits) | **truncado** para `001` = **1** (aviso `-Woverflow`) |
| `int s:3` e `s = 5` (5 = `101`, bit de sinal ligado) | vira **-3** (o bit mais alto é o de sinal) |
| `unsigned u:3` e `u = 9` | vira **1** (`9 & 7`) |
| `&f.a` (endereço de um campo) | **erro de compilação**: `cannot take address of bit-field` |
| `unsigned a:20; unsigned b:20;` | `sizeof` = **8** (os dois não cabem juntos numa unidade de 32 bits) |
| `unsigned a:3; unsigned :0; unsigned b:3;` | `sizeof` = **8**: largura `0` obriga o próximo campo a **começar numa nova unidade** |
| Campo sem nome (`unsigned :8;`) | **reserva** 8 bits (para pular bits que não usamos) |

Como o campo pode começar no meio de um byte, **não existe endereço** dele: por isso **não** se usa `&` nem se passa a campo para função que espera ponteiro (passe o **valor**).

> ⚠️ **Use `unsigned` (ou `bool`) nos campos.** Com `int` simples, **o padrão não define** se o campo tem sinal; com `unsigned` o comportamento é previsível. Use campos com sinal só se você **de fato** precisa de valores negativos, e teste.

---

# ⚠️ 2. Por que muita gente evita bit-fields

O padrão deixa **muita coisa à escolha do compilador** (*implementation-defined*):

| Aspecto | Fica a critério do compilador |
|---|---|
| **Ordem** dos campos na unidade | do bit **menos** significativo para o **mais** (GCC x86) ou o contrário |
| **Tamanho da unidade** de armazenamento | `char`? `int`? |
| Campos que **atravessam** a fronteira da unidade | permitido ou não |
| Sinal de `int x:3` | não definido |
| Layout com **endianness** | muda de máquina para máquina |

Consequência: **o layout em bits de uma struct com campos de bits pode mudar de compilador para compilador e de CPU para CPU**. Isso é **ótimo** para código que só usa os campos **internamente** (economizar memória em muitas flags) e **péssimo** para **mapear bytes de um protocolo, arquivo ou registrador**, onde o layout precisa ser **exato** ([[Alinhamento e Padding em C]], [[Unions em C]]).

A regra prática:

- **Uso interno** (flags, estados pequenos, economizar memória em milhões de structs): bit-fields são **cômodos e seguros**.
- **Layout externo** (protocolos, formatos de arquivo, registradores): prefira **máscaras e *shifts*** (seção 3), que **você controla**.

---

# 🎭 3. Máscaras e *shifts*: o controle total

> 💡 **Máscara (*mask*):** um número cujos bits "escolhem" quais bits de outro número você quer **ler, ligar, desligar ou inverter**, com os operadores `&`, `|`, `^`, `~` e os deslocamentos `<<`, `>>` ([[Operadores em C]]).

As quatro operações sobre **um** bit `n` (já detalhadas em [[Operadores em C]]):

| Operação | Código |
|---|---|
| Ligar | `reg \|= (1u << n);` |
| Desligar | `reg &= ~(1u << n);` |
| Inverter | `reg ^= (1u << n);` |
| Testar | `(reg >> n) & 1u` |

## Campos com mais de 1 bit

Um **campo** de `w` bits que começa no bit `p`: crie a máscara `((1u << w) - 1)` (que dá `w` bits 1) e desloque.

```c
#define MASC(w)        ((1u << (w)) - 1u)        // w bits 1: MASC(3) = 0b111

// LER o campo (bits p .. p+w-1):
unsigned campo = (reg >> p) & MASC(w);

// ESCREVER valor v no campo (limpa os bits antigos e coloca os novos):
reg = (reg & ~(MASC(w) << p)) | ((v & MASC(w)) << p);
```

Dois cuidados importantes: **mascarar o valor** (`v & MASC(w)`) para um `v` grande **não invadir** os campos vizinhos; e usar sufixo **`u`** em `1u` para **não** deslocar um `int` com sinal ([[Operadores em C]], *shifts*: comportamento indefinido ao atingir o bit de sinal).

Aplicação: o registrador de 32 bits `[canal:8 | -:8 | div:4 | modo:3 | en:1 ]` com `en` no bit 0, `modo` nos bits 1..3, `div` nos bits 4..7 e `canal` nos bits 16..23:

```c
uint32_t m = 0;
m |= 1u << 0;                       // en    = 1
m |= (5u    & 0x7u) << 1;           // modo  = 5
m |= (9u    & 0xFu) << 4;           // div   = 9
m |= (0xABu & 0xFFu) << 16;         // canal = 0xAB      →  m = 0x00AB009B

unsigned modo  = (m >> 1)  & 0x7u;  // 5
unsigned div   = (m >> 4)  & 0xFu;  // 9
unsigned canal = (m >> 16) & 0xFFu; // 0xAB
```

## A mesma coisa com bit-fields e union

```c
union reg {
    uint32_t raw;                                   // a palavra inteira
    struct { uint32_t en:1, modo:3, div:4, :8, canal:8, :8; } f;     // campos (os ":8" pulam bits)
};

union reg r = {0};
r.f.en = 1; r.f.modo = 5; r.f.div = 9; r.f.canal = 0xAB;
printf("0x%08x\n", r.raw);                          // 0x00ab009b  (o MESMO valor da versão com máscaras)
```

Testado: as duas versões deram **exatamente** `0x00ab009b` **neste compilador**. A diferença é que a versão com máscaras dá o **mesmo resultado em qualquer compilador**, e a versão com campos pode **mudar** (seção 2).

| | **Bit-fields** | **Máscaras e shifts** |
|---|---|---|
| Legibilidade | `r.f.modo = 5` (ótima) | `reg = (reg & ~(7u<<1)) \| ...` (mais verboso; use macros/funções) |
| Portabilidade do layout | ❌ definido pela implementação | ✅ **total** |
| Acesso a vários campos de uma vez | ❌ um campo por vez | ✅ uma operação muda vários bits |
| Endereço do campo | ❌ não existe | — (é um valor) |
| Quando usar | flags **internas**, economia de memória | protocolos, arquivos, **registradores** |

---

# 📦 4. Empacotar e desempacotar (protocolos)

Em protocolos e formatos binários, vários valores pequenos dividem poucos bytes. Exemplo: um cabeçalho de **16 bits** com `versão (4) | tipo (4) | tamanho (8)`:

```c
uint16_t empacota(unsigned v, unsigned t, unsigned n) {
    return (uint16_t)(((v & 0xFu) << 12) | ((t & 0xFu) << 8) | (n & 0xFFu));
}
void desempacota(uint16_t h, unsigned *v, unsigned *t, unsigned *n) {
    *v = (h >> 12) & 0xFu;
    *t = (h >>  8) & 0xFu;
    *n =  h        & 0xFFu;
}

uint16_t h = empacota(2, 7, 200);              // 0x27C8
```

Saída medida: `h=0x27c8 v=2 t=7 n=200`. Para **enviar** por rede/serial ([[UART]], [[I2C]], [[SPI]]), converta em **bytes numa ordem definida pelo protocolo**, e **não** pela ordem da máquina:

```c
uint8_t out[2] = { (uint8_t)(h >> 8), (uint8_t)(h & 0xFF) };     // big-endian: byte alto primeiro → 27 c8
uint16_t lido  = (uint16_t)((out[0] << 8) | out[1]);              // reconstrói: 0x27c8 (== h)
```

Esse é o jeito **portável** de lidar com a ordem dos bytes ([[Bits e Bytes]], [[Unions em C]]); em vez de copiar a struct inteira para o buffer (com padding e endianness da máquina: [[Alinhamento e Padding em C]]), você monta **byte a byte**, com *shifts*.

---

# 🔌 5. Registradores de hardware e `volatile`

Em microcontroladores e *drivers* ([[Dispositivos de IO]]), os periféricos são controlados por **registradores mapeados em endereços de memória**: escrever num endereço **liga um LED**, ler outro **traz o estado de um botão**. Cada bit do registrador costuma ter um significado. O padrão de código:

```c
#define BIT(n)  (1u << (n))
#define REG     (*(volatile uint32_t *)0x40020014u)      // endereço do registrador (exemplo)

REG |= BIT(5);                       // liga o bit 5
REG &= ~BIT(5);                      // desliga
REG ^= BIT(7);                       // inverte
if ((REG >> 2) & 1u) { /* bit 2 ligado */ }

REG = (REG & ~(0x7u << 2)) | ((5u & 0x7u) << 2);         // escreve o valor 5 no campo bits 2..4
```

(Nos testes, usei uma variável comum no lugar do endereço de hardware; o resultado do exemplo acima foi `REG=0x84` depois de ligar o bit 2, ligar e desligar o 5 e inverter o 7, e `REG=0x94` depois de escrever 5 no campo dos bits 2 a 4.)

## O que é `volatile` e por que é obrigatório aqui

> 💡 **`volatile`:** avisa o compilador de que o valor **pode mudar por fora do programa** (hardware, interrupção) e que **cada leitura e cada escrita precisam acontecer de verdade**, na ordem escrita, sem serem otimizadas.

Sem `volatile`, o compilador **pode** ler o registrador **uma vez** e reaproveitar o valor, ou **eliminar** escritas "repetidas". Medido com `gcc -O2 -S` numa função que lê duas vezes o mesmo ponteiro:

| Função | Leituras na memória geradas |
|---|---|
| `uint32_t *r` (sem `volatile`) | **1** (o compilador reaproveita o primeiro valor) |
| `volatile uint32_t *r` | **2** (as duas leituras acontecem) |

Para um registrador de **status** que muda sozinho (`while (!(STATUS & PRONTO)) {}`), a leitura repetida **é** o objetivo: sem `volatile`, o laço poderia virar um laço infinito (leu uma vez, "sabe" o valor). `volatile` **não** torna o acesso atômico nem cria sincronização entre *threads* ou núcleos: ele só proíbe que o compilador **otimize os acessos**. Veja também a seção sobre `volatile` em [[Variáveis e Constantes em C]].

---

# 🧯 6. Armadilhas

| Armadilha | Exemplo | Efeito | Correção |
|---|---|---|---|
| `1 << 31` com `int` | `reg \|= 1 << 31;` | comportamento **indefinido** (bit de sinal) | `1u << 31` |
| Esquecer de **limpar** antes de escrever o campo | `reg \|= v << p;` | bits antigos permanecem misturados | `reg = (reg & ~(MASC(w) << p)) \| ...` |
| Valor maior que o campo | `(v << p)` sem máscara | invade o campo vizinho | `(v & MASC(w)) << p` |
| `~` em tipo pequeno | `~mask8` vira `int` | promoção de inteiros muda o resultado | converter/limitar o tipo ([[Conversões de Tipo em C]]) |
| Mapear protocolo com bit-fields | struct de campos para um cabeçalho de rede | layout depende do compilador | máscaras e *shifts* |
| `&campo` | `&f.a` | erro de compilação | passar o **valor** |
| Campo `int` sem `unsigned` | `int m:3` | sinal não definido | `unsigned m:3` |
| Registrador sem `volatile` | `uint32_t *r` | leituras e escritas otimizadas | `volatile uint32_t *r` |
| Ler-modificar-escrever em registrador compartilhado | `REG \|= BIT(n)` com interrupção | não é atômico (condição de corrida) | seções críticas ou registradores de *set/clear* do hardware |
| Supor a ordem dos bytes ao enviar | `write(&h, 2)` | endianness da máquina vai pro fio | montar bytes com `>> 8` |

---

# 🧪 7. Para praticar

1. Escreva `struct perm { unsigned ler:1, escrever:1, exec:1; }`, imprima `sizeof` e os bytes com `memcpy`; compare com uma `unsigned` e as máscaras `P_LER`, `P_ESCREVER`, `P_EXEC` ([[Enums e typedef em C]]).
2. Implemente `uint32_t le_campo(uint32_t reg, unsigned p, unsigned w)` e `uint32_t escreve_campo(uint32_t reg, unsigned p, unsigned w, uint32_t v)`; teste com o registrador `0x00AB009B` e garanta que um `v` grande **não** invade outros campos.
3. Empacote **data** em 16 bits (`dia:5 | mês:4 | ano-2000:7`), desempacote e valide intervalos.
4. Envie o cabeçalho de `empacota` por um *buffer* de 2 bytes e **reconstrua** (big-endian); depois mostre o problema de copiar `uint16_t` direto com `memcpy` numa máquina little-endian.
5. Reescreva um registrador usando `union` com bit-fields **e** com máscaras; mostre que dão o mesmo valor e explique por que só a segunda é portável.
6. Escreva `contar_bits(uint32_t v)` (contagem de bits 1) com `v &= v - 1` (remove o bit 1 mais baixo) e teste com `0`, `1`, `0xFF`, `0xFFFFFFFF`.

---

# ✅ Resumo do Conceito

- **Campo de bits:** `unsigned modo:3;` define um membro com **largura em bits**; vários compartilham uma unidade; truncam valores grandes (`9` em 3 bits vira `1`, com `-Woverflow`); **sem endereço** (`&campo` não compila); `:0` força nova unidade e `unsigned :8;` reserva bits
- **Uso `unsigned`** nos campos; o **layout** (ordem, unidade, sinal) é **definido pela implementação**: bom para uso **interno**, ruim para **protocolo/arquivo/registrador**
- **Máscara de `w` bits** = `(1u << w) - 1u`; **ler** `(reg >> p) & MASC(w)`; **escrever** `reg = (reg & ~(MASC(w) << p)) | ((v & MASC(w)) << p)`; **sempre** `1u` (não `1`) e **mascarar o valor**
- A versão com **máscaras** dá o **mesmo resultado em qualquer compilador**; a com bit-fields é mais legível, mas o layout pode variar
- **Protocolos:** empacotar com `<<` e `|`, desempacotar com `>>` e `&`, enviar **byte a byte** na ordem do protocolo (big-endian: `h >> 8` primeiro), nunca copiar a struct inteira
- **Hardware:** registradores via ponteiro **`volatile`** (leituras e escritas **não** podem ser otimizadas: medido 1 × 2 leituras); `volatile` **não** é atômico

---

# 🔗 Conexões com outras anotações

- [[Operadores em C]] — as operações `|`, `&`, `~`, `^`, `<<`, `>>` e o perigo dos *shifts*
- [[Structs em C]] — a struct que hospeda os campos de bits
- [[Alinhamento e Padding em C]] — por que não copiar a struct para o fio, e `static_assert` do layout
- [[Unions em C]] — o registrador visto como palavra e como campos; *endianness*
- [[Enums e typedef em C]] — flags como enum em potências de 2 e `typedef` para registradores
- [[Bits e Bytes]] — bits, bytes e a ordem dos bytes
- [[Conversões de Tipo em C]] — promoções que afetam `~` e *shifts*
- [[Tipos de Dados em C]] — `uint8_t`, `uint16_t`, `uint32_t` (tamanhos fixos)
- [[Variáveis e Constantes em C]] — o qualificador `volatile`
- [[Dispositivos de IO]] — registradores de dispositivo e E/S mapeada em memória
- [[UART]], [[I2C]] e [[SPI]] — protocolos em que se empacotam bytes e bits de cabeçalho
