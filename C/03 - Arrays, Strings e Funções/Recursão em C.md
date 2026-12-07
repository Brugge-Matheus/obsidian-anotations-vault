---
tags:
  - c
  - c/funcoes
  - c/recursao
source: "Padrão ISO C (C17/C23: chamadas de função e recursão); todos os rastreios, endereços e tempos abaixo foram medidos com gcc 13.3 (-O0 e -O2) em Linux x86-64"
---
# Recursão em C

📚 **Referência:** Padrão ISO C (C17/C23) e experimentos reais com `gcc` 13.3 em `-O0` e `-O2` | Anterior: [[Funções em C]] | Próxima: [[Funções Variádicas em C]] | Veja também [[Big O Notation]] e [[Complexidade de Algoritmos]]

> 🧭 **Como ler esta nota:** recursão confunde quase todo mundo no começo, e o motivo é sempre o mesmo: tentar **acompanhar tudo de uma vez na cabeça**. Esta nota vai **devagar**: primeiro a ideia com uma analogia do dia a dia (seção 1), depois um exemplo que mostra **o que acontece na ida e na volta** (seção 3, a mais importante), depois o fatorial **rastreado chamada por chamada** (seção 4) e a pilha de memória (seção 5). Só então vem o **método para pensar** recursivamente (seção 6) e uma série de exemplos do simples ao mais difícil (seção 7). Se travar, volte à seção 3: ela é a chave.

---

# 🧅 1. A ideia em um minuto

Imagine que você está **numa fila** e quer saber **quantas pessoas existem na fila, contando com você**. Você não consegue ver o começo. O que você faz?

> Pergunta para a pessoa **da frente**: "quantas pessoas há na fila a partir de você?". Ela faz **a mesma coisa**: pergunta para a da frente dela. E assim por diante, até chegar na **primeira pessoa**, que não tem ninguém na frente e responde direto: "**1**" (só eu). Aí a resposta **volta**: a segunda diz "1 + 1 = 2", a terceira "2 + 1 = 3"... até chegar em você.

Isso é **recursão**:

> 💡 **Recursão:** uma função que **chama a si mesma** para resolver um problema **um pouco menor** do mesmo tipo, até chegar num caso tão simples que dá para responder **sem perguntar para ninguém**.

Três coisas aconteceram na fila, e elas são **as três ideias** de toda recursão:

| Na fila | Em programação |
|---|---|
| "pergunte para quem está na frente" | **chamar a si mesma** com um problema **menor** |
| "a primeira pessoa responde direto: 1" | **caso base**: a resposta que não precisa de nova chamada |
| "cada um soma 1 à resposta recebida e devolve" | **combinar** o resultado da chamada menor para montar o seu |

Em C **não existe sintaxe nova**: é só uma função cujo corpo contém uma chamada ao próprio nome.

---

# 🧱 2. A anatomia: caso base e caso recursivo

Toda função recursiva correta tem **duas partes**:

| Parte | Papel | Pergunta que ela responde |
|---|---|---|
| **Caso base** | resolve **direto**, sem chamar a si mesma | "quando eu **paro**?" |
| **Caso recursivo** | chama a si mesma com um problema **menor** (mais perto do caso base) | "como eu **reduzo** o problema?" |

O molde de quase toda função recursiva:

```c
tipo funcao(parâmetros) {
    if (situação_mais_simples)          // CASO BASE: responde direto e PARA
        return resposta_direta;

    return combina( ..., funcao(problema_menor) );   // CASO RECURSIVO: reduz e chama
}
```

Um exemplo mínimo, a soma de 1 até `n` (`soma(4) = 4 + 3 + 2 + 1 = 10`):

```c
int soma(int n) {
    if (n == 0) return 0;          // caso base: soma de "nada" é 0
    return n + soma(n - 1);        // caso recursivo: n + (soma de tudo o que é menor)
}
```

Leia o `return n + soma(n - 1)` **em português**: "a soma até `n` é `n` mais a soma até `n - 1`". É uma **definição**, e não uma sequência de passos. Compare com a fila: "o tamanho da fila é 1 mais o tamanho da fila da frente".

> ⚠️ **As duas regras de ouro:** (1) **sempre** exista um caso base; (2) **cada chamada recursiva deve chegar mais perto dele** (aqui, `n - 1` chega perto de `0`). Quebrar qualquer uma faz a recursão **nunca parar** (seção 9).

---

# ↕️ 3. A parte que mais confunde: a **ida** e a **volta**

Este é o ponto onde a maioria das pessoas se perde, então vamos com **um exemplo em que dá para ver tudo**. A função abaixo imprime uma mensagem **antes** e outra **depois** da chamada recursiva:

```c
void contagem(int n) {
    if (n == 0) { puts("DECOLAR!"); return; }     // caso base
    printf("indo:     n=%d\n", n);                // ① roda ANTES da chamada recursiva
    contagem(n - 1);                              // ② chama a si mesma
    printf("voltando: n=%d\n", n);                // ③ roda DEPOIS que a chamada recursiva termina
}
```

Resultado medido de `contagem(3)`:

```
indo:     n=3
indo:     n=2
indo:     n=1
DECOLAR!
voltando: n=1
voltando: n=2
voltando: n=3
```

Repare no que isso revela:

```
contagem(3)  ── imprime "indo 3" ──► contagem(2) ── imprime "indo 2" ──► contagem(1) ── imprime "indo 1" ──► contagem(0)
                                                                                                              │ "DECOLAR!" (base: NÃO chama mais ninguém)
contagem(3) ◄── "voltando 3" ◄────── contagem(2) ◄── "voltando 2" ◄────── contagem(1) ◄── "voltando 1" ◄──────┘
```

| Fase | O que acontece | Linha do código |
|---|---|---|
| **Descida** (ida) | cada chamada faz o que está **antes** do `contagem(n-1)` e **chama a próxima**; ninguém terminou ainda | ① e ② |
| **Fundo** | o caso base responde direto e **não chama ninguém** | `if (n == 0)` |
| **Subida** (volta) | cada chamada **retoma de onde parou** (logo **depois** do `contagem(n-1)`) e executa o que vem depois | ③ |

A ideia central:

> 💡 Quando `contagem(3)` chama `contagem(2)`, **ela fica esperando**, **pausada exatamente naquela linha**. Quando `contagem(2)` termina, `contagem(3)` **continua da linha seguinte**. Por isso o `"voltando"` aparece na ordem **inversa**: a última a ser chamada é a primeira a terminar.

**Tudo que você escreve depois da chamada recursiva só roda na volta.** O que você escreve antes roda na ida. Essa distinção explica, por exemplo, por que inverter um texto é tão fácil com recursão (seção 7).

---

# 🔬 4. O fatorial, rastreado chamada por chamada

O **fatorial** de `n` (`n!`) é `n × (n-1) × ... × 1`. Por exemplo `4! = 4 × 3 × 2 × 1 = 24`. A definição recursiva é natural:

> `n! = n × (n-1)!`  e  `0! = 1! = 1`

```c
unsigned long long fat(unsigned n) {
    if (n <= 1) return 1;            // caso base
    return n * fat(n - 1);           // caso recursivo
}
// fat(0..5) → 1 1 2 6 24 120      fat(20) → 2432902008176640000
```

Para enxergar o que acontece, instrumentei a função para **imprimir cada chamada** (com recuo proporcional à profundidade). Resultado medido de `fat(4)`:

```
fat(4) chamado
  fat(3) chamado
    fat(2) chamado
      fat(1) chamado
      fat(1) caso base -> 1
    fat(2) = 2 * ... = 2
  fat(3) = 3 * ... = 6
fat(4) = 4 * ... = 24
```

A mesma execução, **como uma tabela** (cada linha é um instante; quem está "em espera" aguarda a chamada de baixo):

| Passo | O que ocorre | Chamadas esperando (de fora para dentro) |
|---|---|---|
| 1 | chama `fat(4)`: `4 * fat(3)` — precisa de `fat(3)` | `fat(4)` |
| 2 | `fat(3)`: `3 * fat(2)` — precisa de `fat(2)` | `fat(4)`, `fat(3)` |
| 3 | `fat(2)`: `2 * fat(1)` — precisa de `fat(1)` | `fat(4)`, `fat(3)`, `fat(2)` |
| 4 | `fat(1)`: **caso base**, devolve `1` | `fat(4)`, `fat(3)`, `fat(2)` |
| 5 | `fat(2)` recebe 1 e conclui `2 × 1 = 2`, devolve `2` | `fat(4)`, `fat(3)` |
| 6 | `fat(3)` recebe 2 e conclui `3 × 2 = 6`, devolve `6` | `fat(4)` |
| 7 | `fat(4)` recebe 6 e conclui `4 × 6 = 24`, devolve `24` | (nenhuma) |

**Nenhuma multiplicação acontece na descida.** Todas ficam **pendentes**: `4 × (?)`, `3 × (?)`, `2 × (?)`. Só quando o caso base devolve o primeiro valor concreto (`1`) é que as contas **se resolvem em cadeia, de dentro para fora**:

```
fat(4) = 4 × fat(3)
       = 4 × (3 × fat(2))
       = 4 × (3 × (2 × fat(1)))
       = 4 × (3 × (2 × 1))        ← aqui o caso base entra com seu valor
       = 4 × (3 × 2)
       = 4 × 6
       = 24
```

Esse "ir expandindo até o fundo e depois resolver de volta" é **exatamente o que a seção 3 mostrou**, só que agora com um valor retornado.

---

# 📚 5. Por trás dos panos: a pilha de chamadas

Como o computador "lembra" que `fat(4)` está esperando enquanto `fat(3)` roda? Pela **pilha de chamadas** (*call stack*), que já aparece em [[Funções em C]] e [[Stack vs Heap em C]]:

> 💡 **Stack frame (quadro de pilha):** o bloco de memória que **cada chamada** recebe para guardar **seus próprios** parâmetros, variáveis locais e o ponto para onde voltar. Ao terminar, o quadro é **descartado**.

O detalhe decisivo para a recursão: **cada chamada tem o seu `n`**. Não existe "o `n`", existem vários `n` diferentes ao mesmo tempo, um por quadro:

```
   memória (a pilha cresce para baixo)

   ┌──────────────────────┐  ← fat(4)  n = 4   (esperando a resposta de fat(3))
   │ quadro de fat(4)     │
   ├──────────────────────┤  ← fat(3)  n = 3   (esperando fat(2))
   │ quadro de fat(3)     │
   ├──────────────────────┤  ← fat(2)  n = 2   (esperando fat(1))
   │ quadro de fat(2)     │
   ├──────────────────────┤  ← fat(1)  n = 1   (caso base; está rodando agora)
   │ quadro de fat(1)     │
   └──────────────────────┘  ◄── topo da pilha: quem está executando
```

- Cada chamada **empilha** um quadro novo (descida).
- Quando uma chamada **retorna**, o seu quadro é **desempilhado** e a execução volta ao quadro de baixo, **exatamente na linha em que ele parou** (subida).

Prova de que existem vários `n` separados: uma função recursiva que imprime o **endereço** do seu `n` (medido, `-O0`):

```
n=3  &n=0x7ffdcc8796bc
n=2  &n=0x7ffdcc87969c
n=1  &n=0x7ffdcc87967c
```

Os três `n` moram em **endereços diferentes**, cada um **32 bytes abaixo** do anterior (`0x...bc` → `0x...9c` → `0x...7c`, diferença de `0x20` = 32): a pilha cresce **para baixo**, um quadro por chamada. O tamanho do quadro varia com a função e o nível de otimização (nos testes, de 32 a 48 bytes em `-O0`).

> **Memória usada = profundidade da recursão × tamanho do quadro.** É isso que limita a recursão (seção 9).

---

# 🧠 6. Como pensar (e escrever) uma função recursiva

A confusão costuma vir de **tentar simular** a recursão inteira na cabeça. O caminho certo é o oposto: **confie** que a chamada recursiva já funciona, e só pense **um nível**.

> 💡 **O "salto de fé":** ao escrever `soma(n)`, **suponha** que `soma(n - 1)` **já devolve a resposta correta** para o problema menor. Sua única tarefa é: *"dada a resposta do menor, como eu monto a resposta do meu?"*

## O método em 4 perguntas

| # | Pergunta | Em `soma(n)` (soma de 1 até `n`) |
|---|---|---|
| 1 | **Qual o caso mais simples**, que eu respondo sem pensar? | `n == 0` → a soma é `0` |
| 2 | **Como reduzo** o problema para um menor do mesmo tipo? | trocar `n` por `n - 1` |
| 3 | **Supondo que o menor está resolvido**, como monto a minha resposta? | `n + (resposta do menor)` |
| 4 | **Todo caminho chega ao caso base?** | `n` diminui 1 a cada vez até `0` ✅ |

Depois de responder as quatro, o código **escreve-se sozinho**:

```c
int soma(int n) {
    if (n == 0) return 0;          // pergunta 1
    return n + soma(n - 1);        // perguntas 2 e 3
}
```

**Teste mental em tamanho mínimo:** verifique **só** o caso base e **um** passo. `soma(0) = 0` ✅. `soma(1) = 1 + soma(0) = 1` ✅. Se o passo funciona para qualquer `n` supondo `n - 1` correto, funciona para todos (é a mesma lógica da **indução matemática**: se o primeiro dominó cai, e cada dominó derruba o próximo, **todos** caem). Não é preciso simular `soma(1000)`.

---

# 🧩 7. Exemplos do mais simples ao mais difícil

Todos os resultados abaixo foram executados e conferidos. Em cada um, use as 4 perguntas da seção 6.

## 7.1 Soma de um vetor

Problema: somar `{4, 8, 15, 16, 23, 42}`.

- Caso base: vetor **vazio** (`n == 0`) → soma `0`.
- Redução: "primeiro elemento" + "soma **do resto**".

```c
int soma_vet(const int *v, int n) {
    if (n == 0) return 0;                       // vetor vazio
    return v[0] + soma_vet(v + 1, n - 1);       // 1º elemento + soma do resto
}
```

`v + 1` é um ponteiro para **o segundo elemento em diante** ([[Aritmética de Ponteiros em C]]): o "resto" do vetor, **sem copiar nada**. Resultado: `4+8+15+16+23+42 = 108` ✅.

## 7.2 Tamanho de uma string (o `strlen` recursivo)

Uma string em C acaba no `'\0'` ([[Strings em C]]).

```c
int tam(const char *s) {
    if (*s == '\0') return 0;      // caso base: string vazia tem tamanho 0
    return 1 + tam(s + 1);         // 1 (este caractere) + tamanho do resto
}
// tam("recursao") → 8
```

É a **fila da seção 1**: "o tamanho é 1 mais o tamanho de quem vem depois".

## 7.3 Inverter um texto (o poder da "volta")

```c
void inverte(const char *s) {
    if (*s == '\0') return;        // caso base: nada a imprimir
    inverte(s + 1);                // primeiro vai até o FIM (descida)
    putchar(*s);                   // só na VOLTA imprime o caractere
}
// inverte("abc123") imprime  321cba
```

Aqui está a seção 3 em ação. O `putchar` fica **depois** da chamada recursiva, então roda **na volta**, quando as chamadas se desfazem **na ordem inversa**: a última (`'3'`) imprime primeiro. Se você **trocasse a ordem** das duas linhas (`putchar` **antes** do `inverte`), imprimiria `abc123`, a ordem normal. Mover **uma linha** muda a ordem inteira.

## 7.4 Soma dos dígitos de um número

Problema: `9275` → `9 + 2 + 7 + 5 = 23`. Em um número, `n % 10` é o **último dígito** e `n / 10` é o **número sem o último dígito**:

```c
int soma_dig(int n) {
    if (n < 10) return n;                   // um dígito só: a soma é ele mesmo
    return n % 10 + soma_dig(n / 10);       // último dígito + soma dos demais
}
// soma_dig(9275): 5 + soma_dig(927)  →  5 + 7 + soma_dig(92)  →  5 + 7 + 2 + soma_dig(9) = 23 ✅
```

## 7.5 Potência rápida: dividir o problema **pela metade**

Calcular `2¹⁰` com um laço faz 10 multiplicações. Existe um truque: `2¹⁰ = (2⁵)²`, e `2⁵ = (2²)² × 2`... O problema **cai pela metade** a cada chamada:

```c
long pot(long b, int e) {
    if (e == 0) return 1;                    // qualquer número elevado a 0 é 1
    long m = pot(b, e / 2);                  // calcula a METADE do expoente (uma vez só)
    return e % 2 ? m * m * b : m * m;        // expoente ímpar: sobra um fator b
}
// pot(2,10) = 1024     pot(3,5) = 243
```

Rastreio de `pot(2, 10)`: `e` vai `10 → 5 → 2 → 1 → 0` (só **5 níveis**, e não 10):

| Chamada | `m` (resultado da chamada de baixo) | Devolve |
|---|---|---|
| `pot(2,0)` | (caso base) | `1` |
| `pot(2,1)` | `m = 1` | ímpar: `1·1·2 = 2` |
| `pot(2,2)` | `m = 2` | par: `2·2 = 4` |
| `pot(2,5)` | `m = 4` | ímpar: `4·4·2 = 32` |
| `pot(2,10)` | `m = 32` | par: `32·32 = 1024` ✅ |

Este é o padrão **dividir e conquistar**: reduzir o problema **por um fator** (aqui, metade), e não **de um em um**, derruba a quantidade de passos de `n` para **log₂ n** ([[Big O Notation]]).

## 7.6 Busca binária

Procurar `x` num vetor **ordenado**: olhe o **meio**; se for maior, procure só na metade de cima; se menor, na de baixo. Cada chamada **descarta metade**:

```c
int busca(const int *v, int ini, int fim, int x) {
    if (ini > fim) return -1;                          // caso base 1: faixa vazia → não achou
    int m = ini + (fim - ini) / 2;                     // índice do meio
    if (v[m] == x) return m;                           // caso base 2: achou
    return v[m] < x ? busca(v, m + 1, fim, x)          // x está na metade de CIMA
                    : busca(v, ini, m - 1, x);         // x está na metade de BAIXO
}
// em {4, 8, 15, 16, 23, 42}:  busca(23) → índice 4     busca(5) → -1
```

Repare que há **dois casos base** (achou / faixa vazia): é comum e perfeitamente válido. Para `x = 23`: faixa `[0..5]`, meio `15` (menor) → faixa `[3..5]`, meio `23` ✅ → **2 chamadas**, em vez de varrer o vetor.

## 7.7 Torres de Hanoi: um problema que **só** a recursão resolve com elegância

Há 3 pinos (`A`, `B`, `C`) e `n` discos empilhados em `A` (o maior embaixo). Objetivo: levar todos para `C`, movendo **um disco por vez** e **nunca** pondo um maior sobre um menor.

A recursão resolve com uma **ideia simples** (use o salto de fé!):

> Para mover `n` discos de `A` para `C`: (1) **mova os `n-1` de cima** de `A` para `B` (usando `C` de apoio); (2) **mova o disco maior** de `A` para `C`; (3) **mova os `n-1`** de `B` para `C` (usando `A` de apoio).

```c
void hanoi(int n, char origem, char destino, char apoio) {
    if (n == 0) return;                                     // sem discos: nada a fazer
    hanoi(n - 1, origem, apoio, destino);                   // (1) tira os de cima do caminho
    printf("mover disco %d: %c -> %c\n", n, origem, destino);   // (2) move o maior
    hanoi(n - 1, apoio, destino, origem);                   // (3) recoloca os de cima
}
```

Resultado medido para 3 discos (7 movimentos):

```
mover disco 1: A -> C
mover disco 2: A -> B
mover disco 1: C -> B
mover disco 3: A -> C
mover disco 1: B -> A
mover disco 2: B -> C
mover disco 1: A -> C
```

Você não precisa entender **todos** os 7 movimentos: só que cada nível **supõe** que os `n-1` discos já sabem se mover. A quantidade de movimentos é `2ⁿ - 1` (medido: 1 disco → 1; 4 → 15; 7 → 127; 10 → 1023), então recursão correta pode, ainda assim, ser **inevitavelmente cara**: 64 discos precisariam de mais de 10¹⁹ movimentos.

---

# 🔀 8. Tipos de recursão

| Tipo | Descrição | Exemplo |
|---|---|---|
| **Direta** | a função chama a si mesma | `soma`, `fat`, `fib` |
| **Indireta (mútua)** | `A` chama `B`, que chama `A` | `par(n)` ↔ `impar(n)` (precisa de **protótipo** da segunda: [[Funções em C]]) |
| **Linear** | **uma** chamada recursiva por vez | `soma`, `tam`, `fat` |
| **Em árvore / múltipla** | **duas ou mais** chamadas por nível | `fib`, `hanoi` |
| **De cauda** (*tail*) | a chamada recursiva é a **última** coisa; **nada sobra para fazer** depois dela | `mdc` abaixo |

Diferença visual entre "com pendência" e "de cauda":

```c
return n * fat(n - 1);               // NÃO é de cauda: depois da chamada ainda falta multiplicar por n
return mdc(b, a % b);                // É de cauda: o resultado da chamada é devolvido como está
```

Exemplo de cauda, o **algoritmo de Euclides** (máximo divisor comum), testado: `mdc(48, 18) = 6` e `mdc(17, 5) = 1`:

```c
int mdc(int a, int b) { return b == 0 ? a : mdc(b, a % b); }
```

Na recursão **de cauda**, o quadro atual **não precisa mais existir** quando a próxima chamada começa: por isso um compilador pode **reaproveitá-lo** e transformar a recursão em um **laço** (seção 9).

---

# 💥 9. Quando dá errado: sem base e estouro de pilha

## 9.1 Esquecer o caso base (ou não avançar até ele)

```c
int semBase(int n) { return n + semBase(n - 1); }     // não tem if: nunca para!
```

Executando `semBase(3)`: o programa morreu com **`Segmentation fault`** (código de saída **139**). Cada chamada empilha um quadro e **nenhuma retorna**, até a pilha acabar.

A mesma coisa acontece se o caso base **existe** mas **nunca é alcançado**, por exemplo chamando `soma(-1)` na função da seção 2: `-1, -2, -3...` nunca vira `0`.

## 9.2 Estouro de pilha (*stack overflow*)

Mesmo uma função **correta** pode estourar se a profundidade for grande. A pilha é **finita**: **8 MiB** por padrão no Linux (`ulimit -s` = 8192, [[Arrays em C]]). Teste real com `soma(n) = n + soma(n - 1)` em `-O0` (quadro de ~32 bytes, teto de ≈ 8 MiB ÷ 32 ≈ 260 mil níveis):

| `n` | Resultado em `-O0` |
|---|---|
| 10 000 | ✅ funciona |
| 200 000 | ✅ funciona |
| **300 000** | ❌ `Segmentation fault` |
| **1 000 000** | ❌ `Segmentation fault` |

Com **`-O2`**, o mesmo `soma(10 000 000)` **funcionou**, pois o `gcc` **transformou a recursão em um laço**. É uma **otimização**, e **não** uma garantia da linguagem:

> ⚠️ **C não garante a eliminação da recursão de cauda** (*tail call optimization*), diferentemente de linguagens funcionais. A versão com **acumulador** `soma_acc(n, acc)` (de cauda) também **estourou com `-O0`** para `n = 10 000 000`. Um programa correto **não pode depender** de uma flag de otimização para não travar. Para profundidade **grande ou desconhecida**, escreva um **laço**.

Resumindo as duas falhas: **sem caso base** é um **bug de lógica** (nunca para, qualquer entrada); **estouro de pilha** é um **limite de recursos** (a lógica está certa, mas a profundidade não cabe).

---

# 🐢 10. O custo da recursão ingênua

Recursão elegante pode ser **muito cara** se o mesmo subproblema é **recalculado** várias vezes. O exemplo clássico é Fibonacci (`0, 1, 1, 2, 3, 5, 8...`, cada número é a soma dos dois anteriores):

```c
unsigned long long fib(unsigned n) {
    return n < 2 ? n : fib(n - 1) + fib(n - 2);     // DUAS chamadas por nível
}
```

Por que é lento? `fib(5)` chama `fib(4)` **e** `fib(3)`; mas `fib(4)` **também** chama `fib(3)`, que é calculado **de novo**:

```
                      fib(5)
                    /        \
               fib(4)         fib(3)       ← fib(3) aparece 2 vezes
              /      \        /     \
          fib(3)   fib(2)  fib(2)  fib(1)  ← fib(2) aparece 3 vezes...
```

Contando as chamadas (testado):

| `n` | `fib(n)` | Chamadas à função | Versão com laço |
|---|---|---|---|
| 10 | 55 | **177** | `n` iterações |
| 20 | 6 765 | **21 891** | 20 |
| 30 | 832 040 | **2 692 537** | 30 |

O número de chamadas **cresce exponencialmente** (≈ O(2ⁿ), [[Big O Notation]]), enquanto o laço é **O(n)**. Medido em `-O0`, `fib(40)` recursivo levou **0,70 s**; o iterativo, **0,001 s**. (O `-O2` reduz o tempo, mas **não muda a complexidade**.)

Duas saídas: **trocar por um laço** ou **guardar os resultados já calculados** (**memoização**, técnica de *programação dinâmica*). Note a diferença para a seção 7: em `soma`, `pot` e `busca` há **uma** chamada por nível (ou o problema cai **pela metade**); o problema do `fib` é **duas chamadas sobre quase o mesmo problema**.

---

# ⚖️ 11. Recursão × iteração: quando usar cada uma

Tudo que se faz com recursão se faz com **laço** (e o contrário). Escolha por **clareza e risco**:

| Prefira **recursão** quando... | Prefira **laço** quando... |
|---|---|
| o problema é **naturalmente recursivo**: árvores, pastas dentro de pastas, *divide e conquista* (ordenações, busca binária), Hanoi | a profundidade pode ser **grande** ou desconhecida |
| a solução recursiva é **muito mais clara** | o **desempenho** importa (sem custo de chamada e de pilha) |
| a profundidade é **pequena e limitada** (ex.: log₂ n) | existe versão **iterativa simples** (fatorial, Fibonacci, soma) |

A mesma soma, nas duas formas (veja como o laço guarda o resultado parcial numa variável, e a recursão **na pilha**):

```c
int soma_laco(int n)  { int s = 0; for (int i = 1; i <= n; i++) s += i; return s; }   // iterativa
int soma(int n)       { return n == 0 ? 0 : n + soma(n - 1); }                         // recursiva
```

Cada chamada recursiva tem **custo**: empilhar o quadro, passar argumentos e retornar ([[Funções em C]]). Por fim, lembre dos **limites dos tipos** ([[Tipos de Dados em C]]): `fat(20)` cabe em `unsigned long long`, mas **`fat(21)` estoura** (deu `14197454024290336768`, resultado **errado**, por volta do módulo 2⁶⁴). Com `int` (com sinal) seria **UB**.

---

# 🧯 12. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| **Sem caso base** | nunca para → `Segmentation fault` (139) | sempre um `if` que **retorna** sem chamar |
| Caso base **inalcançável** (`soma(-1)`) | nunca chega ao `0` | validar a entrada; garantir que o argumento **converge** |
| Chamar com o **mesmo** problema (`soma(n)` em vez de `soma(n-1)`) | recursão infinita | **reduzir** o argumento |
| **Esquecer o `return`** da chamada (`soma(n-1);` sem `return`) | devolve lixo/UB | `return n + soma(n - 1);` |
| Tentar **simular tudo** na cabeça | confusão | salto de fé + só **um** nível (seção 6) |
| Colocar a ação **antes** em vez de **depois** (ou o contrário) | ordem invertida (seção 7.3) | lembrar: antes = ida; depois = volta |
| Recursão **profunda** (centenas de milhares) | estouro de pilha | laço ou limitar a profundidade |
| Mesmo subproblema recalculado (`fib`) | tempo exponencial | laço ou memoização |
| Overflow do tipo (`fat(21)`) | resultado errado em silêncio | tipo maior, validar `n` |
| Confiar na otimização de cauda | funciona em `-O2`, quebra em `-O0` | não depender dela |

---

# ✅ Resumo do Conceito

- **Recursão** = função que **chama a si mesma** para resolver um problema **menor** do mesmo tipo; imagine a **fila**: pergunto à pessoa da frente, ela pergunta à da frente dela, até a primeira responder direto
- Duas partes obrigatórias: **caso base** (responde direto e **para**) e **caso recursivo** (reduz o problema e **chama a si mesma**, chegando **mais perto** do base)
- **Ida e volta:** o que vem **antes** da chamada recursiva roda na **descida**; o que vem **depois** roda na **subida**, em ordem **inversa** (a última chamada é a primeira a terminar); mover uma linha muda a ordem (`inverte`)
- No `fat(4)`, as multiplicações ficam **pendentes** na descida e só se resolvem **de dentro para fora**, depois que o caso base devolve o primeiro valor
- Cada chamada tem seu **próprio *stack frame*** (e seu próprio `n`), a pilha **cresce para baixo** (quadros 32 bytes abaixo uns dos outros no teste); **memória = profundidade × tamanho do quadro**
- **Como pensar:** 4 perguntas (caso simples, redução, montar a resposta supondo o menor resolvido, converge?) e o **salto de fé**: não simule tudo, confie na chamada menor
- **Padrões:** linear (`soma`, `tam`), "volta" (`inverte`), **dividir e conquistar** (`pot`, `busca`: log₂ n), múltipla (`hanoi`: 2ⁿ−1, `fib`), **de cauda** (`mdc`)
- **Falhas:** **sem caso base** → `Segmentation fault` (139); **estouro de pilha** com 8 MiB (`soma` quebrou entre 200 mil e 300 mil níveis em `-O0`); C **não garante** otimização de cauda
- **Custo:** `fib` ingênuo = **O(2ⁿ)** chamadas (`fib(30)` = 2,7 milhões; 0,70 s × 0,001 s para `fib(40)`); use laço ou memoização
- Recursão para problemas **naturalmente recursivos** e de profundidade **limitada**; **laço** quando a profundidade é grande ou o desempenho importa; cuidado com **overflow** (`21!`)

---

# 🔗 Conexões com outras anotações

- [[Funções em C]] — *stack frame*, chamada e retorno, protótipos
- [[Stack vs Heap em C]] — a pilha de chamadas e o tamanho dos quadros
- [[Arrays em C]] — o limite de 8 MiB da pilha (também estoura com arrays locais grandes)
- [[Aritmética de Ponteiros em C]] — `v + 1` e `s + 1` para "o resto" do vetor/string
- [[Strings em C]] — o `'\0'` como caso base de `tam` e `inverte`
- [[Tipos de Dados em C]] — limites de `unsigned long long` e overflow
- [[Controle de Fluxo em C]] — o laço como alternativa à recursão
- [[O Compilador]] — `-O2` e a transformação de recursão em laço
- [[Como C Funciona]] — regiões de memória e a pilha do processo
- [[Erros Clássicos de Memória em C]] — o estouro de pilha entre os erros de memória
- [[Big O Notation]] e [[Complexidade de Algoritmos]] — por que O(2ⁿ) × O(n) × O(log n) importa
