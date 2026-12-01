---
tags:
  - c
  - c/tipos-compostos
  - c/memoria
source: "Padrão ISO C (C11/C17: union, type punning §6.5.2.3, strict aliasing); experimentos com gcc 13.3, -fsanitize=address,undefined e -Wstrict-aliasing em Linux x86-64"
---
# Unions em C

📚 **Referência:** Padrão ISO C (C11/C17) e experimentos reais com `gcc` 13.3 em Linux x86-64 | Anterior: [[Alinhamento e Padding em C]] | Próxima: [[Enums e typedef em C]]

> 🧭 **Como ler esta nota:** primeiro **o que é** uma `union` e como ela difere da `struct`, depois o **tamanho** e o **acesso**; em seguida o uso mais importante, a ***tagged union*** (struct + union + etiqueta), e o **type punning** (ver os mesmos bytes como outro tipo), incluindo o **teste de *endianness***. Termina com as armadilhas e exercícios.

---

# 🧱 1. O que é uma union

Numa `struct`, **cada campo tem o seu espaço**, e todos existem ao mesmo tempo ([[Structs em C]]). Numa `union`, **todos os membros ocupam o MESMO espaço**, e **só um é válido por vez**.

> 💡 **`union`:** um tipo cujos membros **compartilham a mesma memória**. O seu tamanho é o do **maior** membro (mais padding de alinhamento), e escrever em um membro **sobrescreve** os bytes dos outros.

Pense num **cabide de uma vaga só**: cabe um casaco **ou** uma bolsa **ou** um chapéu, nunca os três. O que está pendurado hoje é o único que "existe"; para pendurar outro, tira-se o anterior. Você usa uma `union` quando um valor é **de um tipo OU de outro**, e quer **economizar memória** ou **olhar os mesmos bytes de formas diferentes**.

```c
union u { char c; int i; double d; };       // mesmo layout de declaração de struct

union u x;
x.i = 65;
printf("%d %c\n", x.i, x.c);                 // 65 A   (o char lê o primeiro byte do int)
```

| | **struct** | **union** |
|---|---|---|
| Memória dos membros | cada um no seu lugar (soma + padding) | **todos no mesmo endereço** |
| `sizeof` | ≥ soma dos campos | = **maior** membro (arredondado ao alinhamento) |
| Membros válidos ao mesmo tempo | **todos** | **só o último escrito** |
| Uso típico | agrupar dados que coexistem | alternativas excludentes; ver bytes de outro jeito |

---

# 📏 2. Tamanho e endereços

```c
union u { char c; int i; double d; };
sizeof(union u)        // 8   (o maior membro é o double; alinhamento 8)
```

Medido: `sizeof(union u)` = **8** e os três membros têm o **mesmo endereço** (`&x.c == &x.i == &x.d`). Outro exemplo: `union v { char s[5]; int i; }` tem **8** bytes, e não 5: o `int` exige alinhamento 4, então o tamanho (5) é arredondado para um múltiplo de 4 ([[Alinhamento e Padding em C]]).

```
 union u (8 bytes)
 byte:   0    1    2    3    4    5    6    7
       ┌────┬────┬────┬────┬────┬────┬────┬────┐
  c    │ ██ │    │    │    │    │    │    │    │
  i    │ ██ │ ██ │ ██ │ ██ │    │    │    │    │
  d    │ ██ │ ██ │ ██ │ ██ │ ██ │ ██ │ ██ │ ██ │
       └────┴────┴────┴────┴────┴────┴────┴────┘
```

## O que acontece ao trocar de membro

```c
union u x;
x.i = 65;      // i=65, c='A'
x.d = 3.5;     // escreve 8 bytes: o int (primeiros 4 bytes de 3.5) agora vale outra coisa
printf("%d\n", x.i);       // 0 neste teste (os 4 bytes baixos de 3.5 são zero)
```

Ao escrever `x.d`, os bytes de `x.i` foram **substituídos**. Ler `x.i` agora devolve um valor **sem relação** com o `65` anterior. A regra de uso: **leia o mesmo membro que você escreveu por último** (ou use o *type punning* controlado da seção 4).

## Inicialização

```c
union u y = {7};              // inicializa o PRIMEIRO membro (c = 7)
union u z = {.d = 2.5};       // designada: escolhe o membro (C99)
union u w = {0};              // zera
```

Só **um** membro é inicializado: o primeiro (ou o designado). Por isso, se a ordem importar, **use a forma designada**.

---

# 🏷️ 3. *Tagged union*: o uso mais importante

O problema da union: **quem lê não sabe qual membro está valendo**. A solução padrão é **guardar uma etiqueta** (*tag*) ao lado, dizendo o tipo atual. Juntando **struct + enum + union**:

```c
enum tipo { T_INT, T_DOUBLE, T_TEXTO };           // a etiqueta (Enums e typedef em C)

struct valor {
    enum tipo tipo;                               // qual membro está valendo
    union {                                       // union ANÔNIMA (C11): membros acessados direto
        int    i;
        double d;
        char   s[16];
    } u;
};
```

```c
struct valor a = {T_INT,    {.i = 42}};
struct valor b = {.tipo = T_DOUBLE, .u.d = 2.5};
struct valor c = {.tipo = T_TEXTO};
strcpy(c.u.s, "oi");

void mostra(const struct valor *v) {
    switch (v->tipo) {                            // a etiqueta decide o membro certo
    case T_INT:    printf("int %d\n",    v->u.i); break;
    case T_DOUBLE: printf("double %.2f\n", v->u.d); break;
    case T_TEXTO:  printf("texto %s\n",  v->u.s); break;
    }
}
// saída: int 42 / double 2.50 / texto oi
```

```
   struct valor (24 bytes)
   ┌──────────┬──────────┬────────────────────┐
   │  tipo    │ (padding)│  u  (16 bytes)     │   ← a union ocupa o espaço do MAIOR (s[16])
   │ 4 bytes  │ 4 bytes  │ i OU d OU s        │
   └──────────┴──────────┴────────────────────┘
```

Medido: `sizeof(struct valor)` = **24** (4 da etiqueta + 4 de padding + 16 da union). Sem union, os três campos separados ocupariam mais; com ela, o espaço é o do **maior**. Esse é o padrão por trás de **valores dinâmicos** (como em interpretadores de linguagens), **mensagens/eventos** com formatos diferentes e **nós de uma árvore sintática** (número, operador, texto). Em Go, a mesma ideia é coberta por interfaces e *type switches*; em Rust, por `enum` com dados.

> 💡 **A regra de ouro da tagged union:** **sempre** altere a etiqueta junto com o membro, e **sempre** consulte a etiqueta antes de ler. O `switch` sobre um `enum` ainda ganha o aviso `-Wswitch` se você esquecer um caso ([[Enums e typedef em C]]).

---

# 🔍 4. *Type punning*: olhar os mesmos bytes como outro tipo

> 💡 ***Type punning*:** ler a **mesma sequência de bytes** como se fosse **de outro tipo**. Útil para ver os bits de um `float`, os bytes de um inteiro ou um registrador por "pedaços".

## Com union (permitido em C)

```c
union fl  { float f; uint32_t bits; };
union fl a = {.f = 1.0f};
printf("0x%08x\n", a.bits);          // 0x3f800000   (o padrão IEEE 754 de 1.0)
```

Ler um membro **diferente** do último escrito é **permitido em C** (o resultado é a reinterpretação dos bytes); em **C++ isso é indefinido**, então código compartilhado com C++ não deve depender disso.

## Com `memcpy` (a forma portável e sempre válida)

```c
float g = 1.0f;
uint32_t bits;
memcpy(&bits, &g, sizeof bits);       // 0x3f800000, o mesmo resultado
```

O compilador otimiza `memcpy` de tamanho constante para uma instrução, sem custo.

## Com cast de ponteiro (ERRADO)

```c
float f = 1.0f;
uint32_t *p = (uint32_t *)&f;         // aviso: dereferencing type-punned pointer will break strict-aliasing rules
printf("0x%08x\n", *p);
```

O `gcc -Wstrict-aliasing` avisa. Isso viola a regra de ***strict aliasing***: o compilador **assume** que ponteiros de tipos diferentes **não** apontam para o mesmo lugar, e, com otimização (`-O2`), pode reordenar ou eliminar leituras e **produzir resultado errado**, mesmo que num teste simples funcione. Resumo: **union** ou **`memcpy`** para punning, **nunca** cast de ponteiro.

## Vendo os bytes de um valor: a ordem dos bytes (*endianness*)

```c
union reg { uint32_t w; uint8_t b[4]; };
union reg r = {.w = 0x11223344};
printf("%02x %02x %02x %02x\n", r.b[0], r.b[1], r.b[2], r.b[3]);
// 44 33 22 11
```

O byte menos significativo (`44`) está no **menor endereço**: a máquina é ***little-endian*** (x86 e a maioria dos ARM). Em ***big-endian*** (protocolos de rede, algumas arquiteturas) a saída seria `11 22 33 44`. Teste clássico de uma linha:

```c
union { uint16_t w; uint8_t b[2]; } e = {.w = 1};
int little = (e.b[0] == 1);           // 1 em little-endian
```

Veja a explicação completa da ordem dos bytes em [[Bits e Bytes]]. Ela importa ao enviar inteiros por [[UART]], [[I2C]], [[SPI]] ou pela rede: converta com *shifts* (`(v >> 8) & 0xFF`) em vez de depender do layout em memória ([[Campos de Bits e Máscaras em C]]).

---

# 🎛️ 5. Outros usos

| Uso | Ideia |
|---|---|
| **Registrador por partes** | `union { uint32_t w; uint8_t b[4]; }` acessa a palavra inteira **ou** cada byte |
| **Registrador com campos de bits** | `union { uint32_t raw; struct { unsigned en:1, mode:3, ... } f; }` ([[Campos de Bits e Máscaras em C]]) |
| **Economia de memória** | quando só **um** dos dados existe de cada vez (valor dinâmico, mensagem) |
| **Buffer genérico** | reservar espaço para o **maior** de vários formatos de mensagem |

Em estruturas de hardware ([[Dispositivos de IO]]), a mesma palavra de controle é vista ora como número, ora como campos: o layout de bits dentro de uma struct é **definido pela implementação**, então verifique no seu compilador.

---

# 🧯 6. Armadilhas

| Armadilha | Efeito | Correção |
|---|---|---|
| Ler um membro diferente do último escrito sem querer | valor sem sentido | *tagged union*: consultar a etiqueta antes |
| Esquecer de atualizar a etiqueta | `switch` lê o membro errado | encapsular num construtor (`valor_int(42)`) |
| Cast de ponteiro (`(uint32_t *)&f`) para fazer punning | `strict aliasing`: resultado errado com `-O2` | `union` ou `memcpy` |
| Supor *endianness* | resultado diferente entre máquinas | converter com *shifts*; testar com a union |
| Supor `sizeof(union)` = soma | é o **maior** membro (mais alinhamento) | `sizeof` |
| Guardar ponteiros para memória dinâmica numa union sem etiqueta | vazamento ou `free` do membro errado | etiqueta + função `destroi` que decide |
| Inicializar `{7}` achando que preenche outro membro | só o **primeiro** é inicializado | forma designada `.d = 2.5` |
| Usar union para *punning* em código que também é C++ | indefinido em C++ | `memcpy` |

---

# 🧪 7. Para praticar

1. Declare `union num { int i; float f; unsigned char b[4]; }`, escreva `f = 1.5f` e imprima `i` em hexadecimal e os 4 bytes; compare com o resultado de `memcpy`.
2. Escreva uma função que **testa a ordem dos bytes** da máquina e retorna `1` para little-endian.
3. Implemente `struct valor` (int, double, texto) com as funções `valor_int`, `valor_double`, `valor_texto` e `imprime`, e acrescente `T_NULO`; observe o aviso `-Wswitch` ao esquecer o caso novo no `switch`.
4. Faça uma função `uint32_t troca_bytes(uint32_t v)` (de little para big-endian) usando a union `{uint32_t w; uint8_t b[4]}` e outra usando só *shifts*; verifique que dão o mesmo resultado.
5. Mostre com `-O2 -Wstrict-aliasing=2` o aviso do cast de ponteiro e reescreva com `memcpy`.
6. Crie uma *tagged union* de **mensagens** (`T_LIGA`, `T_DESLIGA`, `T_VOLUME` com um `int`) e uma função `processa(const struct msg *m)`.

---

# ✅ Resumo do Conceito

- **`union`**: membros **no mesmo endereço**; `sizeof` = **maior membro** (arredondado ao alinhamento); só o **último escrito** é válido
- **Inicializa** só o **primeiro** membro (`{7}`) ou o designado (`{.d = 2.5}`)
- **Tagged union** = `struct { enum tipo; union {...} u; }`: a **etiqueta** diz qual membro vale; **sempre** consulte-a antes de ler e atualize-a ao escrever; combina com `switch` e `-Wswitch`
- ***Type punning***: ler os mesmos bytes como outro tipo; use **union** (válido em C, indefinido em C++) ou **`memcpy`** (portável); **nunca** cast de ponteiro (*strict aliasing*)
- **Endianness**: `union {uint32_t w; uint8_t b[4];}` mostra a ordem dos bytes (**little-endian**: o byte menos significativo no menor endereço); em protocolos, converta com *shifts*
- Usos: valores dinâmicos, mensagens, registradores vistos por partes; **economia** só quando os dados são mutuamente exclusivos

---

# 🔗 Conexões com outras anotações

- [[Structs em C]] — a struct que envolve a union na *tagged union*
- [[Alinhamento e Padding em C]] — por que `sizeof(union)` pode passar do maior membro
- [[Enums e typedef em C]] — a etiqueta (`enum tipo`) e o `switch` verificado pelo compilador
- [[Campos de Bits e Máscaras em C]] — registradores como union de palavra e campos de bits
- [[Bits e Bytes]] — *endianness* e representação de números
- [[Tipos de Dados em C]] — tamanhos e representação de `float`/inteiros
- [[Operadores em C]] — *shifts* e máscaras para montar bytes de forma portável
- [[Alocação Dinâmica em C]] — union com ponteiros e a regra de quem libera
- [[Dispositivos de IO]], [[UART]], [[I2C]], [[SPI]] — registradores e formatos de bytes em hardware/protocolos
