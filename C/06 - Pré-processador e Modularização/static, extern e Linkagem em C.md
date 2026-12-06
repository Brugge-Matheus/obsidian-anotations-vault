---
tags:
  - c
  - c/modularizacao
  - c/linkagem
source: "Padrão ISO C (C17 §6.2: escopo, tempo de vida, linkagem; §6.7.1: classes de armazenamento); experimentos com gcc 13.3, nm, size e GNU ld em Linux x86-64"
---
# `static`, `extern` e Linkagem em C

📚 **Referência:** Padrão ISO C (C17 §6.2 e §6.7.1) e experimentos reais com `gcc` 13.3, `nm` e `ld` | Anterior: [[Arquivos de Cabeçalho em C]] | Próxima: [[Bibliotecas Estáticas e Dinâmicas em C]] | Escopo e blocos em [[Sintaxe, Blocos e Escopo em C]]

> 🧭 **Como ler esta nota:** o assunto confunde porque a palavra `static` faz **duas coisas diferentes** conforme onde aparece. Por isso a nota separa **três ideias** que se misturam: **escopo** (onde o nome **vale** no código), **tempo de vida** (por quanto tempo o objeto **existe**) e **linkagem** (se **outros arquivos** enxergam o nome). Depois vêm `static` local, `static` global/função, `extern`, o que o `nm` mostra e as armadilhas.

---

# 🧭 1. Três conceitos que não se misturam

| Conceito                               | Pergunta que responde                                                      | Exemplos de respostas                                                                                  |
| -------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Escopo** (*scope*)                   | **Onde no código** o nome pode ser usado?                                  | bloco `{ }`, função, arquivo                                                                           |
| **Tempo de vida** (*storage duration*) | **Por quanto tempo** o objeto existe na memória?                           | **automático** (durante o bloco), **estático** (o programa inteiro), **alocado** (`malloc` até `free`) |
| **Linkagem** (*linkage*)               | O **mesmo nome** em **arquivos diferentes** refere-se ao **mesmo objeto**? | **externa** (sim, compartilhado), **interna** (só neste arquivo), **nenhuma** (locais)                 |

> 💡 **Linkagem:** a regra que diz se um nome declarado em um arquivo `.c` **é visível para o linker** e, portanto, **pode ser usado por outros arquivos**. Com **linkagem externa**, todos os `.c` que declaram o nome falam do **mesmo** objeto. Com **linkagem interna**, cada `.c` tem o **seu próprio** objeto, que ninguém de fora enxerga.

Um prédio ajuda: uma variável **local** é uma coisa dentro de um **apartamento** (só quem mora ali vê); uma global com linkagem **interna** é da **área comum do andar** (só o seu `.c`); uma global com linkagem **externa** é da **portaria do prédio** (todos os `.c` enxergam, e é **uma só**).

Os valores de **tempo de vida** já apareceram em [[Stack vs Heap em C]]: locais comuns vivem **na pilha** (e morrem ao sair do bloco), o *heap* vive de `malloc` a `free`, e o que tem **tempo de vida estático** mora nas seções `.data`/`.bss` e existe **do início ao fim** do programa.

---

# 📍 2. `static` dentro de função: a variável que lembra

Em uma variável **local**, `static` muda o **tempo de vida**, **não** o escopo:

```c
int conta(void)      { static int n = 0; return ++n; }    // n SOBREVIVE entre chamadas
int conta_auto(void) {        int n = 0; return ++n; }    // n nasce e morre a cada chamada
```

Chamando cada uma três vezes (em instruções separadas):

```
conta:      1 2 3        ← o static lembra
conta_auto: 1 1 1        ← a automática recomeça sempre em 0
```

| Característica | Local comum (`int n`) | Local `static` |
|---|---|---|
| Escopo | só dentro da função | só dentro da função (igual) |
| Tempo de vida | durante a execução do bloco | **o programa inteiro** |
| Onde mora | **pilha** | `.data` / `.bss` ([[Stack vs Heap em C]]) |
| Inicialização | **a cada** entrada no bloco | **uma única vez** (antes de `main`) |
| Sem inicializador | **lixo** | **zero** |

Outro teste da inicialização única:

```c
int f(void) { static int x = 5; x *= 2; return x; }
// chamadas sucessivas: 10, 20, 40   (o "= 5" só vale na 1ª vez)
```

O inicializador de uma `static` local precisa ser uma **constante**: `static int s = k;` com `k` variável dá `error: initializer element is not constant`.

## Usos e riscos

```c
const char *nome_dia(int d) {
    static const char *n[] = {"dom", "seg", "ter"};     // tabela criada UMA vez, não a cada chamada
    return n[d];
}

int *bom(void) { static int v = 42; return &v; }        // devolver ENDEREÇO de static é seguro
char *mal(void) { char buf[16]; strcpy(buf, "oi"); return buf; }
// aviso: function returns address of local variable [-Wreturn-local-addr]    ← buf morre ao sair
```

Devolver o endereço de uma **local comum** é o erro clássico de [[Erros Clássicos de Memória em C]] (pilha reaproveitada); devolver o de uma **`static`** é seguro, porque ela **continua existindo**. Mas há um preço: a mesma variável é **compartilhada por todas as chamadas**:

```c
const char *fmt(int n) { static char buf[32]; snprintf(buf, sizeof buf, "n=%d", n); return buf; }
const char *a = fmt(1), *b = fmt(2);
printf("a=%s b=%s mesmo=%d\n", a, b, a == b);     // a=n=2 b=n=2 mesmo=1
```

`a` e `b` apontam para **o mesmo buffer**: a segunda chamada **sobrescreveu** o resultado da primeira. Além disso, o `static` torna a função **não reentrante** (não é segura com várias *threads*). É o motivo de `strtok` e outras funções antigas serem problemáticas, e de existirem versões como `strtok_r`. Quando precisar de vários resultados, **o chamador deve fornecer o buffer**.

---

# 🔒 3. `static` no nível do arquivo: esconder

Fora de qualquer função, `static` muda a **linkagem**: de externa para **interna**. O nome passa a ser **privado do arquivo**.

```c
/* a.c */
int global = 10;                  // linkagem EXTERNA: outros .c podem usar
static int privada = 20;          // linkagem INTERNA: só a.c enxerga
static int interna(void) { return 1; }      // função privada do arquivo
```

```c
/* b.c */
extern int global;                // "existe em outro .c": usa o MESMO global
int privada = 99;                 // outra variável 'privada': sem conflito com a de a.c!
static int interna(void) { return 2; }      // outra função 'interna': também sem conflito
```

Resultado medido da execução (`b.c` imprime):

```
global=10 privada(b)=99 publica=30
interna(b)=2 usa_interna(a)=1
```

- `global` é **a mesma** nos dois arquivos (`10`);
- `privada` existe **duas vezes**, uma em cada arquivo (`publica()` de `a.c` usou a **sua** `privada = 20`: `10 + 20 = 30`);
- `interna` também: cada `.c` chama a sua.

## Por que isso importa

| Benefício | Explicação |
|---|---|
| **Encapsulamento** | o que **não** faz parte da interface fica privado, como os métodos `private` de outras linguagens |
| **Sem colisão de nomes** | dois `.c` podem ter `static int contador;` ou `static void ajuda()` sem conflito |
| **Otimização** | o compilador sabe que **ninguém de fora** usa a função: pode **inlinar** e até **remover** |
| **Avisos úteis** | `static` **não usada** gera aviso (`-Wunused-function`, `-Wunused-variable`), o que ajuda a limpar código morto |

**Regra prática:** em um `.c`, **tudo** que não é declarado no `.h` deve ser `static`. Sem `static`, uma função ou variável tem linkagem **externa**, e nomes como `soma` ou `contador` podem colidir com outro arquivo (ou biblioteca!) do projeto.

## Colisão sem `static`: o erro do linker

```c
/* e.c */  int valor = 1;
/* f.c */  int valor = 2;   int main(void) { return valor; }
```

```
multiple definition of `valor'; ... first defined here
```

Duas **definições** externas do mesmo nome no programa são erro (a regra da definição única, em [[Arquivos de Cabeçalho em C]]). Com `static int valor` em cada arquivo, o problema some.

---

# 🔗 4. `extern`: "isto existe em outro lugar"

`extern` declara um nome com **linkagem externa** **sem criar** o objeto:

```c
extern int global;            // declaração: não reserva memória; o objeto está em outro .c
int global = 10;              // definição (em exatamente UM .c)
```

Funções são `extern` **por padrão** (`int soma(int, int);` já tem linkagem externa; escrever `extern` é opcional). Para **variáveis**, o `extern` é o que faz a diferença entre **declarar** e **definir**, e por isso o `.h` usa `extern int chamadas;` e o `.c` define `int chamadas = 0;` ([[Arquivos de Cabeçalho em C]]).

## `extern` não vê o que é `static`

```c
/* c.c */ extern int privada_a;   int main(void) { return privada_a; }
/* d.c */ static int privada_a = 1;
```

```
c.c:(.text+0xa): undefined reference to `privada_a'
```

O `static` em `d.c` **escondeu** a variável do linker: do ponto de vista de `c.c`, ela **não existe**. O erro aparece na fase de **linkagem** ([[Fases da Compilação]]): `undefined reference`.

## Escopo de bloco com `extern` (raro)

Dá para declarar `extern` **dentro** de um bloco para acessar a global **escondida** por uma local de mesmo nome:

```c
int g = 1;
int main(void) {
    int g = 2;                         // esconde a global
    { extern int g; printf("%d\n", g); }    // 1  (a global)
    printf("%d\n", g);                      // 2  (a local)
}
```

Funciona, mas o ideal é **não** reutilizar nomes (`-Wshadow`).

---

# 🔎 5. Vendo a linkagem com `nm`

O `nm` lista os símbolos de um `.o` ([[Fases da Compilação]]). A **letra** diz o tipo e a **linkagem**: **maiúscula = externa (global)**, **minúscula = interna (local)**. Para o `a.c` acima:

```
$ nm a.o
0000000000000000 R constante        ← const global (R: só leitura, linkagem externa)
0000000000000036 T conta            ← função externa
0000000000000004 b estatica_nao_init   ← static, sem valor inicial (.bss), INTERNA
0000000000000000 D global           ← variável global inicializada (.data), EXTERNA
0000000000000018 t interna          ← função static, INTERNA
0000000000000008 b n.1              ← o static local 'n' de conta() (.bss), INTERNO
0000000000000000 B nao_init         ← global SEM valor inicial (.bss), EXTERNA
0000000000000004 d privada          ← static global inicializada (.data), INTERNA
0000000000000008 d visivel.0        ← static local inicializado, INTERNO
```

| Letra | Seção / significado |
|---|---|
| **T** / **t** | código (`.text`): função externa / **static** |
| **D** / **d** | dados **inicializados** (`.data`): global / **static** |
| **B** / **b** | dados **zerados** (`.bss`): global / **static** |
| **R** / **r** | somente leitura (`.rodata`) |
| **U** | **indefinido**: usado aqui, definido em outro lugar (`extern`, funções de biblioteca) |

Dois detalhes reveladores:

- O `static` **local** (`n` em `conta`) vira um símbolo **interno** com nome decorado (`n.1`): mora na **mesma região** dos globais, não na pilha;
- Quem aparece em **maiúscula** é o que o linker pode enxergar; quem aparece em **minúscula** é invisível a outros arquivos (com `static` no que não precisa ser público, a **lista pública** do `nm` mostra só a sua interface).

---

# 🧯 6. Armadilhas e resumo do `static`

## Os dois significados de `static`

| Onde aparece | O que muda | Efeito |
|---|---|---|
| **Dentro** de função (variável local) | **tempo de vida** | vive o programa todo, mantém o valor entre chamadas, inicializa uma vez |
| **Fora** de função (global ou função) | **linkagem** | torna-se **privado** ao arquivo (interna) |

## Erros comuns

| Erro | Exemplo | Efeito | Correção |
|---|---|---|---|
| Esquecer o `static` em auxiliares do `.c` | `void ajuda()` em dois arquivos | `multiple definition` (ou colisão com biblioteca) | `static void ajuda()` |
| `static` local achando que é por chamada | `static int n = 0;` | valor persiste e é compartilhado | variável comum, ou passar estado como parâmetro |
| Devolver ponteiro para local comum | `char buf[16]; return buf;` | `-Wreturn-local-addr`, dados corrompidos | `static`, buffer do chamador ou `malloc` |
| Devolver buffer `static` e chamar duas vezes | `fmt(1)` e `fmt(2)` | os dois resultados são **o mesmo** | buffer fornecido pelo chamador |
| Função com `static` local usada por várias *threads* | `strtok`-like | corrida de dados | `_r` / estado explícito |
| `extern` de algo que é `static` | `extern int x;` com `static int x` noutro `.c` | `undefined reference` | tirar o `static` ou expor por função |
| Definir (em vez de declarar) global no `.h` | `int x = 0;` no `.h` | `multiple definition` | `extern int x;` no `.h`, definir no `.c` |
| Inicializar `static` local com variável | `static int s = k;` | `initializer element is not constant` | atribuir depois, com `if` |
| Usar muitas globais externas | `extern int estado;` por todo lado | acoplamento, bugs difíceis | `static` + funções de acesso |
| Reutilizar nome global em local | `int g` local e global | confusão (sombreamento) | `-Wshadow`, nomes distintos |

---

# ✅ Resumo do Conceito

- Três ideias separadas: **escopo** (onde o nome vale), **tempo de vida** (quanto o objeto existe: automático, estático, alocado) e **linkagem** (se outros arquivos enxergam o nome: externa, interna, nenhuma)
- **`static` local**: **tempo de vida** estático (vive o programa todo, inicializa **uma vez**, zero por padrão, mora em `.data`/`.bss`, **não** na pilha); lembra o valor entre chamadas; é **compartilhada** por todas as chamadas (cuidado com buffers devolvidos e *threads*)
- **`static` global/função**: **linkagem interna** (privado ao arquivo): encapsula, evita colisão de nomes e permite otimizar; regra prática: **tudo que não está no `.h` deve ser `static`**
- **`extern`**: declaração de nome com linkagem externa (**sem** reservar memória); `.h` com `extern int x;`, `.c` com `int x = 0;`; funções são `extern` por padrão
- **Erros do linker**: `multiple definition` (definido em dois `.c`) e `undefined reference` (declarado e nunca definido, ou escondido por `static`)
- **`nm`**: letra **maiúscula** = símbolo externo (`T`, `D`, `B`, `R`), **minúscula** = interno (`t`, `d`, `b`); `U` = definido em outro lugar

---

# 🔗 Conexões com outras anotações

- [[Arquivos de Cabeçalho em C]] — declaração × definição, `extern` nos `.h` e `static inline`
- [[Bibliotecas Estáticas e Dinâmicas em C]] — símbolos externos que a biblioteca exporta (`nm`)
- [[Make e Build em C]] — compilar cada `.c` separadamente e linkar
- [[Fases da Compilação]] — símbolos `T`/`U`, relocações e a linkagem
- [[Stack vs Heap em C]] — onde vivem automáticas, `static` e alocadas
- [[Sintaxe, Blocos e Escopo em C]] — escopo de bloco, de arquivo e sombreamento
- [[Variáveis e Constantes em C]] — tempo de vida e valor inicial de globais e locais
- [[Erros Clássicos de Memória em C]] — devolver endereço de variável local
- [[Funções em C]] — funções `static` e `inline`
- [[Strings em C]] — `strtok` e funções com estado interno
- [[Arquivos de Cabeçalho e o Modelo de Execução]] — a visão do Tanenbaum sobre compilação de grandes projetos
