---
tags:
  - c
  - c/tipos-compostos
  - c/bits
source: "Padrão ISO C (C17 §6.5.3.3 ~, §6.5.7 shifts, §6.5.10-12 & ^ |; §6.3.1.1 promoções inteiras); todos os resultados abaixo foram medidos com gcc 13.3 (-Wall -Wextra) e UBSan em Linux x86-64"
---
# Operações com Bits em C

📚 **Referência:** Padrão ISO C (C17, operadores bit a bit e promoções inteiras) e experimentos reais com `gcc` 13.3 em Linux x86-64 | Anterior: [[Enums e typedef em C]] | Próxima: [[Campos de Bits e Máscaras em C]] | Resumo dos operadores em [[Operadores em C]] e base binária em [[Bits e Bytes]]

> 🧭 **Como ler esta nota:** primeiro a **base** (o que é "o bit número 3", binário e hexadecimal, seção 1); depois **um operador por vez** (`&`, `|`, `^`, `~`, `<<`, `>>`), sempre com a conta **bit a bit** desenhada (seções 2 e 3); em seguida **as armadilhas** que fazem o resultado sair diferente do esperado (promoção inteira, `>>` com sinal, precedência: seções 4 a 6) e as **quatro operações com um bit** (seção 7). As receitas prontas (par/ímpar, contar bits, empacotar cor, extrair bytes) ficam na seção 8. A nota seguinte, [[Campos de Bits e Máscaras em C]], usa tudo isso para registradores de hardware e protocolos.

---

# 🧠 1. A base: bits, posições e hexadecimal

## 1.1 Por que mexer em bits?

O `+` e o `*` trabalham com **o número inteiro**. Os operadores bit a bit trabalham com **cada bit separadamente**, como se o número fosse uma **fileira de interruptores** (ligado = 1, desligado = 0). Isso serve para:

| Uso | Exemplo |
|---|---|
| **Vários "sim/não" em uma variável só** (*flags*) | permissões de arquivo: ler, escrever, executar em 3 bits |
| **Hardware** | ligar o bit 3 de um registrador acende um LED ([[Dispositivos de IO]]) |
| **Protocolos e formatos** | um cabeçalho de rede ou uma cor `0xRRGGBB` empacota campos em bits ([[UART]], [[I2C]], [[SPI]]) |
| **Economia de memória** | 8 *flags* em 1 byte em vez de 8 `int` |
| **Contas rápidas** | multiplicar/dividir por potências de 2, testar par/ímpar |

## 1.2 Numerando os bits

Um número inteiro é guardado em binário ([[Bits e Bytes]]). Os bits são **numerados da direita para a esquerda, começando em 0**. O bit 0 (o mais à direita) é o **menos significativo** (*LSB*); o da extrema esquerda é o **mais significativo** (*MSB*). Cada posição `n` vale `2ⁿ`:

```
 posição do bit:     7    6    5    4    3    2    1    0
 peso (2ⁿ):        128   64   32   16    8    4    2    1
 o número 12:        0    0    0    0    1    1    0    0     →  8 + 4 = 12
```

Atenção ao "contar a partir de 0": o **terceiro** bit da direita é o **bit 2**, e não o bit 3.

## 1.3 Binário ↔ hexadecimal

Escrever 32 zeros e uns é ilegível, então usamos o **hexadecimal** (base 16, dígitos `0-9` e `A-F`). Ele é útil porque **1 dígito hexa = exatamente 4 bits**:

| Bin | Hex | Bin | Hex | Bin | Hex | Bin | Hex |
|---|---|---|---|---|---|---|---|
| `0000` | `0` | `0100` | `4` | `1000` | `8` | `1100` | `C` |
| `0001` | `1` | `0101` | `5` | `1001` | `9` | `1101` | `D` |
| `0010` | `2` | `0110` | `6` | `1010` | `A` | `1110` | `E` |
| `0011` | `3` | `0111` | `7` | `1011` | `B` | `1111` | `F` |

Para converter, **separe em grupos de 4 bits**: `0xB4` = `B` (1011) e `4` (0100) = `1011 0100`. Em C, o prefixo `0x` indica hexa (`0xB4` = 180). O gcc aceita também `0b10110100` (binário), que passou a ser padrão no C23 ([[Tipos de Dados em C]]).

## 1.4 Ver os bits na tela

O `printf` clássico não imprime em binário, então vale ter uma função auxiliar para **enxergar** o que cada operação faz (usada em todos os resultados desta nota):

```c
void bin(const char *rotulo, unsigned v, int largura) {
    printf("%-10s ", rotulo);
    for (int i = largura - 1; i >= 0; i--) {       // do bit mais alto até o bit 0
        putchar('0' + ((v >> i) & 1u));            // desloca o bit i para a posição 0 e isola
        if (i % 4 == 0 && i) putchar('_');         // separador a cada 4 bits
    }
    printf("  = %u (0x%X)\n", v, v);
}
```

---

# ⚙️ 2. Os operadores bit a bit, um por vez

Regra geral: **cada operador compara os bits que estão na mesma posição** dos dois números, e o resultado em cada posição **só depende daquele par de bits**. Todos os exemplos usam `a = 12` e `b = 10`:

```
bit:    7 6 5 4 3 2 1 0
a  =    0 0 0 0 1 1 0 0   (12)
b  =    0 0 0 0 1 0 1 0   (10)
```

## 2.1 `&` (E): "os dois precisam ser 1"

| a | b | `a & b` |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | **1** |

```
a      =  0000_1100  (12)
b      =  0000_1010  (10)
a & b  =  0000_1000  (8)       ← só o bit 3 é 1 nos dois
```

> 💡 **Para que serve:** **filtrar** (manter só alguns bits e zerar o resto) e **testar** um bit. O `&` com um `0` **apaga** o bit; com um `1` **deixa passar**. Por isso o segundo operando costuma ser uma **máscara** (um número cujos `1`s marcam os bits de interesse).

## 2.2 `|` (OU): "basta um ser 1"

| a | b | `a \| b` |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | **1** |
| 1 | 0 | **1** |
| 1 | 1 | **1** |

```
a      =  0000_1100  (12)
b      =  0000_1010  (10)
a | b  =  0000_1110  (14)      ← 1 onde qualquer um tem 1
```

> 💡 **Para que serve:** **ligar** bits. O `|` com um `1` **liga** o bit; com um `0` **não mexe**.

## 2.3 `^` (OU exclusivo, XOR): "só se forem diferentes"

| a | b | `a ^ b` |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | **1** |
| 1 | 0 | **1** |
| 1 | 1 | 0 |

```
a      =  0000_1100  (12)
b      =  0000_1010  (10)
a ^ b  =  0000_0110  (6)       ← 1 onde os bits diferem
```

> 💡 **Para que serve:** **inverter** bits selecionados. O `^` com um `1` **troca** o bit (0→1, 1→0); com `0` **não mexe**. E tem uma propriedade especial: **`x ^ x = 0`** e **`(x ^ k) ^ k = x`**, aplicar duas vezes devolve o original (usada na seção 8).

## 2.4 `~` (NÃO): "inverte todos os bits"

É o único **unário** (um operando só): cada `0` vira `1` e cada `1` vira `0`.

```
a      =  0000_1100  (12)
~a     =  1111_0011  (243, SE só considerarmos 8 bits)
```

O "SE" é uma armadilha séria, explicada na seção 4: o `~` trabalha na largura de um `int` (32 bits), e não nos 8 bits do `uint8_t`.

## 2.5 Resumo dos quatro

| Operador | Nome | Regra por posição | `12 op 10` |
|---|---|---|---|
| `&` | E (*AND*) | 1 só se **ambos** 1 | `0000_1000` = **8** |
| `\|` | OU (*OR*) | 1 se **algum** 1 | `0000_1110` = **14** |
| `^` | XOR | 1 se **diferentes** | `0000_0110` = **6** |
| `~` | NÃO (*NOT*) | inverte | `~12` = `1111_0011` (em 8 bits) |

---

# ↔️ 3. Os deslocamentos: `<<` e `>>`

Os deslocamentos **empurram** todos os bits para a esquerda ou para a direita. A quantidade vem do operando da direita.

## 3.1 `<<` (esquerda): bits sobem, entram zeros pela direita

```
5      =  0000_0101  (5)
5 << 1 =  0000_1010  (10)      ← tudo andou 1 casa para a esquerda
5 << 2 =  0001_0100  (20)      ← andou 2 casas
```

Deslocar `n` casas para a esquerda **multiplica por 2ⁿ** (como acrescentar zeros à direita no decimal multiplica por 10): `5 << 1 = 10`, `5 << 2 = 20`, `7 << 3 = 56` (igual a `7 × 8`, medido).

O caso mais usado: `1 << n` cria um número com **só o bit `n` ligado**, a máscara de 1 bit:

| Expressão | Binário | Valor |
|---|---|---|
| `1u << 0` | `0000_0001` | 1 |
| `1u << 1` | `0000_0010` | 2 |
| `1u << 2` | `0000_0100` | 4 |
| `1u << 3` | `0000_1000` | 8 |
| `1u << 4` | `0001_0000` | 16 |

## 3.2 O que sai pela esquerda **se perde**

Num tipo de **tamanho fixo**, os bits que passam do limite **desaparecem**. Em 8 bits:

```
200          =  1100_1000
200 << 1     = 1_1001_0000   ← em int (32 bits) cabe: 400
         em uint8_t:  1001_0000 = 144    ← o bit "extra" foi perdido
```

Medido: `200 << 1` como `int` deu **400**, mas gravado em `uint8_t` virou **144**. É a mesma ideia do overflow ([[Tipos de Dados em C]]).

## 3.3 `>>` (direita): bits descem, os de baixo caem fora

```
0xB4      =  1011_0100  (180)
0xB4 >> 2 =  0010_1101  (45)      ← andou 2 casas; os dois bits "00" da direita sumiram
```

Deslocar `n` casas para a direita **divide por 2ⁿ, descartando o resto**: `26 >> 1 = 13`, `26 >> 2 = 6` (26÷4 = 6,5 → 6) e `27 >> 1 = 13` (13,5 → 13): o `1` que sai é perdido.

## 3.4 `>>` com número **negativo**: o que entra pela esquerda?

Em `>>`, os bits que "faltam" à esquerda precisam ser preenchidos com algo. Há duas escolhas:

| Tipo | Preenche com | Nome | Medido |
|---|---|---|---|
| **sem sinal** (`unsigned`) | **zeros** | deslocamento **lógico** | `(unsigned)-8` = `0xFFFFFFF8`; `>> 1` = **`0x7FFFFFFC`** |
| **com sinal**, negativo | **cópia do bit de sinal** (no `gcc`) | deslocamento **aritmético** | `-8 >> 1` = **`-4`** |

Com o preenchimento do bit de sinal, o número continua negativo e a divisão por 2 continua "certa". Mas atenção: esse comportamento é **definido pela implementação** (depende do compilador), e o `>>` **arredonda para baixo**, diferente da divisão `/` (que **trunca em direção a zero**): `-5 / 2 = -2`, mas `-5 >> 1 = -3` (medido).

> ✅ **Regra prática:** faça manipulação de bits em **tipos sem sinal** (`unsigned`, `uint8_t`, `uint32_t`). Aí tudo é previsível.

---

# ⚠️ 4. A armadilha da promoção inteira (por que `~` "falha" em `uint8_t`)

Em C, antes de fazer uma conta, valores menores que `int` (`char`, `uint8_t`, `short`) são **promovidos a `int`** (32 bits) ([[Conversões de Tipo em C]]). Isso muda o resultado do `~`:

```c
uint8_t a = 12;
printf("%d\n", ~a);                       // -13   (e não 243!)
```

O que acontece, passo a passo:

```
a            =                          0000_1100    (8 bits)
promovido a int:   0000_0000_0000_0000_0000_0000_0000_1100
~a           :     1111_1111_1111_1111_1111_1111_1111_0011   = -13 (0xFFFFFFF3)
```

Os **24 bits de cima** também foram invertidos e viraram `1`. Consequência prática (medida):

| Expressão | Resultado | Por quê |
|---|---|---|
| `~a == 0xF3` | **0** (falso) | `~a` é `0xFFFFFFF3`, e não `0xF3` |
| `(uint8_t)~a == 0xF3` | **1** (verdadeiro) | o `cast` descarta os 24 bits de cima |

(O `gcc -Wextra` até avisa: *comparison of promoted bitwise complement of an unsigned value with constant*.) A mesma ideia vale ao gravar de volta: `r &= ~(1u << 3);` funciona porque o resultado é truncado ao ser guardado no `uint8_t`. **Se for comparar o `~` direto, faça o `cast`** para o tipo pequeno.

---

# ➖ 5. O complemento de dois: como `~` e o negativo se relacionam

Os inteiros **com sinal** são guardados em **complemento de dois**: para obter `-x`, **inverta todos os bits e some 1**: **`-x == ~x + 1`**. Medido com `x = 5`:

| Expressão | Resultado | Em 8 bits |
|---|---|---|
| `5` | 5 | `0000_0101` |
| `~5` | **-6** | `1111_1010` |
| `~5 + 1` | **-5** | `1111_1011` |
| `-5` | -5 | `1111_1011` (= 251 se lido sem sinal) |

Por isso `~x` vale **`-x - 1`** (`~5 = -6`, `~0 = -1`). E por isso um `-1` tem **todos os bits em 1** (`0xFFFFFFFF`), um truque comum para "todos os bits ligados". Em tipos sem sinal, `~0u` dá o mesmo.

O bit mais alto de um inteiro com sinal é o **bit de sinal** (1 = negativo), o que explica o preenchimento do `>>` na seção 3.4.

---

# 🎛️ 6. As precedências que enganam

Os operadores bit a bit têm **precedência baixa**, **menor** que a dos de comparação. Isso gera erros clássicos ([[Operadores em C]]):

```c
int y = 6;
if (y & 1 == 0) ...          // lido como  y & (1 == 0)  →  y & 0  →  SEMPRE 0 (falso)
if ((y & 1) == 0) ...        // correto: testa se o bit 0 é 0 (número par)
```

Medido: `y & 1 == 0` deu **0**, e `(y & 1) == 0` deu **1** para `y = 6`.

O outro caso: `+` tem precedência **maior** que `<<`:

```c
1 << 3 + 1       // lido como 1 << (3 + 1)  =  16    (e não 9)
(1 << 3) + 1     // = 9
```

> ✅ **Regra de ouro:** com operadores bit a bit, **use parênteses** em volta de cada operação. O `gcc -Wall` avisa nesses dois casos (`suggest parentheses around comparison in operand of '&'`).

## `&` × `&&`, `|` × `||`, `~` × `!`

São operadores **diferentes**:

| | Opera sobre | Resultado | `1 op 2` | `~` / `!` com 5 |
|---|---|---|---|---|
| `&&`, `\|\|`, `!` | o valor **inteiro** como "verdadeiro/falso" | sempre `0` ou `1` | `1 && 2` = **1** | `!5` = **0** |
| `&`, `\|`, `~` | cada **bit** | um número | `1 & 2` = **0** | `~5` = **-6** |

`1 && 2` é verdadeiro (ambos diferentes de zero), mas `1 & 2` é **0** (nenhum bit em comum: `01` e `10`). Trocar um pelo outro é um bug silencioso.

---

# 🔧 7. As quatro operações com **um** bit

São as operações que você mais usa. Seja `reg` uma variável sem sinal e `n` o número do bit (começando em 0). A ideia é **criar uma máscara de 1 bit** com `1u << n` e combiná-la com `reg`.

Medido, com `reg` de 8 bits começando em `0000_0000`:

| Operação | Código | Máscara usada | `reg` depois |
|---|---|---|---|
| **Ligar** (*set*) o bit 3 e o bit 0 | `reg \|= (1u << 3); reg \|= (1u << 0);` | `0000_1000`, `0000_0001` | `0000_1001` = `0x09` |
| **Desligar** (*clear*) o bit 3 | `reg &= ~(1u << 3);` | `~(0000_1000)` = `1111_0111` | `0000_0001` = `0x01` |
| **Inverter** (*toggle*) o bit 5 | `reg ^= (1u << 5);` | `0010_0000` | `0010_0001` = `0x21` |
| **Testar** o bit `n` | `(reg >> n) & 1u` | (desloca e isola) | `1` ou `0` |

Entenda **por que cada um funciona**, usando as tabelas da seção 2:

**Ligar** → `|` com `1` liga o bit e `|` com `0` não altera nada. A máscara tem `1` **só** no bit desejado, então **só ele muda**:

```
reg        =  0000_0001
máscara    =  0000_1000     (1u << 3)
reg | mask =  0000_1001     ← o bit 3 ligou; o resto ficou igual
```

**Desligar** → `&` com `0` zera o bit e `&` com `1` deixa passar. A máscara precisa ter `0` **só** no bit desejado, ou seja, é a **inversão** de `1u << n`:

```
reg           =  0000_1001
1u << 3       =  0000_1000
~(1u << 3)    =  1111_0111     ← 0 só no bit 3
reg & ~máscara=  0000_0001     ← o bit 3 foi para 0; o resto passou
```

**Inverter** → `^` com `1` troca o bit. Fazer duas vezes **volta ao original** (medido: `0x21` → `0x01`).

**Testar** → empurre o bit `n` para a posição 0 com `>> n` e isole com `& 1`:

```
reg = 0000_1001, n = 3
reg >> 3      =  0000_0001
(reg >> 3) & 1 =  1          ← o bit 3 está ligado
```

> 💡 **Variante comum:** `reg & (1u << n)` testa sem deslocar, mas devolve **a máscara** (por exemplo, `8`), e não `1`. Serve em `if`, onde "diferente de zero" já é verdadeiro.

Essas quatro operações são a base da programação de **registradores** e de **flags** (por exemplo, `permissoes |= PODE_ESCREVER;`, com as constantes de [[Enums e typedef em C]]). O passo seguinte, **vários bits de uma vez** (campos de largura `w`), está em [[Campos de Bits e Máscaras em C]].

---

# 🧪 8. Receitas prontas (todas testadas)

## 8.1 Par ou ímpar: `n & 1`

O bit 0 diz se o número é ímpar (peso 1) ou par. `(n & 1) == 0` é par. Medido para `n = 0..8`: pares em 0, 2, 4, 6, 8.

## 8.2 É potência de 2? `n != 0 && (n & (n - 1)) == 0`

Uma potência de 2 tem **um único bit ligado** (`8 = 1000`). Subtrair 1 inverte esse bit e liga todos os de baixo (`7 = 0111`), então o `&` dá **zero**. Medido: `1, 2, 4, 8` → verdadeiro; `0, 3, 5, 6, 7` → falso.

## 8.3 Apagar o bit ligado mais baixo: `v & (v - 1)`

```
v         =  0010_1100  (44)
v - 1     =  0010_1011  (43)       ← o bit mais baixo ligado (bit 2) virou 0 e os de baixo viraram 1
v&(v-1)   =  0010_1000  (40)       ← o bit 2 foi apagado
```

## 8.4 Isolar o bit ligado mais baixo: `v & -v`

```
v         =  0010_1100  (44)
-v        =  1101_0100             (complemento de dois: seção 5)
v & -v    =  0000_0100  (4)        ← só o bit mais baixo que estava ligado
```

## 8.5 Contar bits ligados (*popcount*)

Repetir "apagar o bit mais baixo" até zerar; cada volta elimina **um** bit, então o número de voltas é a contagem:

```c
int contar(unsigned v) {
    int n = 0;
    for (; v; v &= v - 1) n++;      // v & (v-1) tira um bit por volta
    return n;
}
// contar(0xB5) → 5     (0xB5 = 1011_0101 tem 5 bits ligados)
```

O `gcc` oferece `__builtin_popcount(v)`, que deu o mesmo `5` (extensão do `gcc`, compila para uma instrução do processador quando existe).

## 8.6 Extrair bytes e *nibbles* (meios bytes)

Com `>>` (traz o campo até a posição 0) e `&` (corta o resto):

```c
uint32_t w = 0x12345678u;
(w >> 24) & 0xFF      // 0x12   byte mais alto
(w >> 16) & 0xFF      // 0x34
(w >>  8) & 0xFF      // 0x56
 w        & 0xFF      // 0x78   byte mais baixo

uint8_t b = 0xA7;
b >> 4                // 0xA    nibble alto
b & 0xF               // 0x7    nibble baixo
```

Isso independe da ordem de bytes da máquina (*endianness*), porque usa **valores** e não endereços ([[Unions em C]], [[Bits e Bytes]]).

## 8.7 Empacotar e desempacotar uma cor `0xRRGGBB`

```c
uint32_t cor = 0x3A7BD5u;
unsigned r = (cor >> 16) & 0xFF;    // 58
unsigned g = (cor >>  8) & 0xFF;    // 123
unsigned b =  cor        & 0xFF;    // 213

uint32_t de_novo = ((uint32_t)r << 16) | ((uint32_t)g << 8) | b;   // 0x3A7BD5
```

Para **empacotar**, desloca-se cada componente para a sua posição e junta-se com `|`. O `cast` para `uint32_t` antes do `<<` garante que o deslocamento ocorra em 32 bits.

## 8.8 Girar (*rotate*) bits

Diferente do `<<`, a rotação **não perde** os bits: os que saem de um lado entram do outro.

```c
uint32_t rotl1(uint32_t x) { return (x << 1) | (x >> 31); }
// rotl1(0x80000001) → 0x00000003    (o bit mais alto "deu a volta" e virou o bit 0)
```

## 8.9 Trocar duas variáveis com XOR (curiosidade)

```c
p ^= q;  q ^= p;  p ^= q;      // p = 7, q = 9 → p = 9, q = 7
```

Funciona por causa de `(x ^ k) ^ k = x`. **Na prática, evite:** é menos legível que usar uma variável auxiliar e **zera** os valores se `p` e `q` forem **a mesma variável** (`x ^ x = 0`: medido, `6 ^ 6 = 0`).

## 8.10 Cifra XOR (só para entender, **não é segura**)

Aplicar o XOR com uma chave **embaralha**; aplicar de novo **desembaralha**:

```c
unsigned char msg[] = "Oi", chave = 0x5A;
// cifrado: 'O' ^ 0x5A = 0x15 ; 'i' ^ 0x5A = 0x33     →  15 33
// aplicar a chave de novo →  "Oi"
```

Medido: `15 33` e, de volta, `Oi`. É a ideia base de várias cifras reais, mas **uma chave fixa de 1 byte é trivial de quebrar**.

## 8.11 Multiplicar e dividir por potência de 2

`x << n` = `x × 2ⁿ` e `x >> n` = `x ÷ 2ⁿ` (sem sinal). Medido: `7 << 3 = 56 = 7 × 8` e `100 >> 2 = 25 = 100 / 4`. Os compiladores modernos já fazem essa troca sozinhos quando você escreve `* 8` ou `/ 4`, então escreva o que é **mais legível** para a intenção (conta ou manipulação de bits).

---

# ☠️ 9. Deslocamentos perigosos (comportamento indefinido)

| Caso | Resultado |
|---|---|
| Quantidade **negativa** ou **≥ largura do tipo** (`1 << 32` em `int`) | **UB** |
| `<<` de valor **negativo** com sinal | **UB** |
| `<<` que não cabe no tipo com sinal (`1 << 31` em `int`) | **UB** |
| `>>` de negativo com sinal | definido pela implementação (seção 3.4) |

Com o **UBSan** (`-fsanitize=undefined`), `1 << n` com `n = 32` acusou `shift exponent 32 is too large for 32-bit type 'int'`; e o resultado impresso foi **`1`** (o processador x86 usa só os 5 bits baixos da quantidade, então `32` virou `0`). Esse "resultado" **não é garantido** em outras máquinas ([[Erros Clássicos de Memória em C]] mostra mais sobre UB que "funciona").

A correção é usar o **tipo certo** com sufixo:

```c
1u  << 31      // 0x80000000  ✔ (unsigned, 32 bits)
1ULL << 40     // 1099511627776  ✔ (64 bits); "1 << 40" em int seria UB
```

`sizeof(1)` é 4 bytes e `sizeof(1ULL << 40)` é 8: o tipo do **literal** define a largura do deslocamento.

---

# 🧯 10. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| `if (x & 1 == 0)` | lido como `x & (1 == 0)`: sempre falso | `if ((x & 1) == 0)` |
| `1 << 3 + 1` | vira `1 << 4` | parênteses: `(1 << 3) + 1` |
| Trocar `&` por `&&` (ou `\|` por `\|\|`) | `1 & 2` = 0, mas `1 && 2` = 1 | saber qual o objetivo: bits ou verdadeiro/falso |
| `~a == 0xF3` com `uint8_t` | falso: `~a` é `0xFFFFFFF3` | `(uint8_t)~a == 0xF3` |
| `1 << 31` ou `1 << 32` em `int` | UB | `1u << 31`; tipo maior (`1ULL`) |
| `>>` em tipo **com sinal** negativo | preenchimento depende do compilador; `-5>>1` ≠ `-5/2` | usar `unsigned` |
| Bits perdidos ao guardar em tipo pequeno (`200 << 1` em `uint8_t`) | `144`, e não `400` | tipo com largura suficiente |
| Contar os bits a partir de **1** | máscara um bit ao lado do esperado | o primeiro bit é o **bit 0** |
| Esquecer o `~` em *clear* (`reg &= (1u << n)`) | apaga **todos exceto** o bit | `reg &= ~(1u << n)` |
| Usar `^` achando que é potência (`2 ^ 3`) | dá `1` (XOR), e não `8` | `pow(2, 3)` ou `1 << 3` |
| Máscara sem `cast` num `<<` grande | calculado em `int` e estoura | `(uint32_t)r << 16` |
| XOR para trocar com a mesma variável | zera o valor | usar variável auxiliar |

---

# ✅ Resumo do Conceito

- Os operadores bit a bit tratam o número como uma **fileira de bits**, **numerados da direita, a partir de 0** (bit `n` vale `2ⁿ`); **1 dígito hexa = 4 bits** (`0xB4` = `1011_0100`)
- **`&`** (E): 1 se ambos 1 → **filtrar/testar**; **`|`** (OU): 1 se algum 1 → **ligar**; **`^`** (XOR): 1 se diferentes → **inverter** (`x^x = 0`, `(x^k)^k = x`); **`~`** (NÃO): inverte tudo
- **`<<`** empurra à esquerda (**× 2ⁿ**, os bits que passam do limite **se perdem**); **`>>`** à direita (**÷ 2ⁿ**, descarta o resto); `1u << n` é a **máscara de 1 bit**
- **`>>`** em `unsigned` preenche com **zeros**; em negativo com sinal, no `gcc`, copia o **bit de sinal** (`-8 >> 1 = -4`) e **arredonda para baixo** (`-5>>1 = -3`, mas `-5/2 = -2`)
- **Promoção inteira:** `~` em `uint8_t` opera em 32 bits (`~12` = `-13`, e não `243`); compare com **cast**
- **Complemento de dois:** `-x == ~x + 1`; `~x == -x - 1`; `-1` tem todos os bits ligados
- **As 4 operações com um bit:** ligar `reg |= 1u << n`; desligar `reg &= ~(1u << n)`; inverter `reg ^= 1u << n`; testar `(reg >> n) & 1u`
- **Receitas:** par `n & 1`; potência de 2 `(n & (n-1)) == 0`; apagar bit baixo `v & (v-1)`; isolar `v & -v`; contar bits (Kernighan / `__builtin_popcount`); extrair bytes `(w >> s) & 0xFF`; empacotar com `<<` e `|`; rotacionar
- **Precedência baixa:** `x & 1 == 0` está **errado**; use **parênteses**; `1 << 3 + 1` = 16
- **UB:** quantidade de deslocamento ≥ largura, `<<` de negativo, estourar o sinal; trabalhe com **tipos sem sinal** e literais `1u` / `1ULL`

---

# 🔗 Conexões com outras anotações

- [[Campos de Bits e Máscaras em C]] — a continuação: campos de vários bits, *bit-fields*, protocolos, `volatile` e registradores
- [[Operadores em C]] — a visão geral de todos os operadores, a tabela de precedência e os deslocamentos
- [[Bits e Bytes]] — o que é um bit, o byte e a base 2 por trás de tudo
- [[Tipos de Dados em C]] — tamanho dos tipos, `uint8_t`/`uint32_t`, com e sem sinal, *overflow*
- [[Conversões de Tipo em C]] — a promoção inteira que faz o `~` "falhar"
- [[Enums e typedef em C]] — constantes de *flags* para usar com `|` e `&`
- [[Unions em C]] — ver os bytes de um valor e a ordem de bytes (*endianness*)
- [[Alinhamento e Padding em C]] — como os campos ficam posicionados em bytes
- [[Erros Clássicos de Memória em C]] — comportamento indefinido que "funciona"
- [[Dispositivos de IO]], [[UART]], [[I2C]] e [[SPI]] — onde os bits aparecem no hardware real
