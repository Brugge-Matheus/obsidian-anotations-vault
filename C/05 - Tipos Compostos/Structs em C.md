---
tags:
  - c
  - c/tipos-compostos
  - c/memoria
source: "Padrão ISO C (C17/C23: structs, inicializadores designados, compound literals, flexible array member); experimentos com gcc 13.3, AddressSanitizer e UBSan em Linux x86-64"
---
# Structs em C

📚 **Referência:** Padrão ISO C (C17/C23) e experimentos reais com `gcc` 13.3 e `-fsanitize=address,undefined` | Anterior: [[Erros Clássicos de Memória em C]] | Próxima: [[Alinhamento e Padding em C]] | Compare com [[Structs]] (Go)

> 🧭 **Como ler esta nota:** começa com **o que é** uma `struct` e por que ela existe, depois **declarar, criar e acessar**; em seguida **o que acontece ao copiar e ao passar para funções** (o ponto que mais gera bugs), **ponteiros para struct** (`->`), structs **dentro de structs** e **em arrays**, e por fim os usos clássicos (lista encadeada, vetor com tamanho), os erros comuns e exercícios. O **tamanho** real da struct na memória (e por que ele pode ser maior que a soma dos campos) é o assunto da próxima nota.

---

# 🧱 1. O que é uma struct e por que ela existe

Até aqui, cada variável guardava **um** valor, e o único jeito de guardar vários era um **array**, que só aceita elementos do **mesmo tipo** ([[Arrays em C]]). Mas os dados do mundo real são **heterogêneos**: uma pessoa tem um **nome** (texto), uma **idade** (inteiro) e uma **altura** (decimal).

> 💡 **`struct` (estrutura/registro):** um tipo que **agrupa vários valores, de tipos diferentes, sob um único nome**. Cada valor é um **campo** (*member*) e tem o seu próprio nome.

Pense numa **ficha cadastral**: um papel com linhas rotuladas (*Nome*, *Idade*, *Altura*). Você não carrega três papéis soltos, e sim **uma ficha** com tudo. Cada linha da ficha é um campo, e é preciso dizer **qual** linha se quer ler ou escrever. Diferente do array, onde se escolhe pela **posição** (`v[2]`), na struct se escolhe pelo **nome do campo** (`p.idade`).

| | **Array** | **Struct** |
|---|---|---|
| Elementos | todos do **mesmo tipo** | de **tipos diferentes** |
| Escolhe-se por | **índice** (`v[i]`, pode ser calculado) | **nome do campo** (`p.idade`, fixo no código) |
| Quantidade | `N` do mesmo tipo | os campos declarados |
| Ao atribuir com `=` | **não** copia (erro) | **copia** tudo |

---

# 📝 2. Declarar e criar

```c
struct pessoa {              // declara o TIPO "struct pessoa" (ainda não reserva memória)
    char   nome[20];
    int    idade;
    double altura;
};                           // atenção ao ';' final

struct pessoa a;             // agora sim: uma VARIÁVEL do tipo struct pessoa
```

O nome do tipo é **`struct pessoa`** (as duas palavras): `pessoa` sozinho não é um tipo em C. A seção de [[Enums e typedef em C]] mostra como criar um apelido para não repetir o `struct` toda hora.

## Acessando os campos: o operador `.`

```c
struct pessoa a;
strcpy(a.nome, "Ana");       // a.nome é um array de char: use strcpy (Strings em C)
a.idade  = 30;               // cada campo se comporta como uma variável comum
a.altura = 1.65;
printf("%s %d\n", a.nome, a.idade);
```

## Inicialização

Dá para preencher na declaração, com chaves. Testado com `struct pessoa { char nome[20]; int idade; double altura; }`:

| Forma | Resultado |
|---|---|
| `struct pessoa a = {"Ana", 30, 1.65};` | **por ordem**: nome `Ana`, idade 30, altura 1.65 |
| `struct pessoa b = {.idade = 25, .nome = "Bruno"};` | **designada** (C99): por **nome**, em qualquer ordem; o que faltou é **zero** (altura = 0.0) |
| `struct pessoa c = {0};` | **tudo zero** (nome vazio, idade 0, altura 0.0) |
| `struct pessoa d = {"Duda"};` | só o primeiro; **o resto zerado** (idade 0, altura 0.0) |

Sem inicializador, uma struct **local** tem **lixo** (como qualquer variável local); **global/`static`** vem zerada ([[Variáveis e Constantes em C]]). Por isso, **sempre inicialize**. A forma **designada** é a mais legível e a mais segura: se alguém mudar a **ordem** dos campos na declaração, `{"Ana", 30, 1.65}` passa a atribuir ao campo errado, mas `{.nome = "Ana", .idade = 30}` continua certo. (O `gcc -Wextra` ainda avisa `missing initializer for field 'idade'` quando se omitem campos sem designá-los.)

## *Compound literal*: uma struct "na hora"

Para criar um valor sem declarar uma variável (útil ao chamar funções), C99 permite `(tipo){ ... }`:

```c
struct ponto { int x, y; };
struct ponto soma(struct ponto a, struct ponto b) {
    return (struct ponto){a.x + b.x, a.y + b.y};       // cria e devolve na hora
}
struct ponto s = soma((struct ponto){1, 2}, (struct ponto){10, 20});     // s = (11, 22)
```

---

# 📋 3. Copiar uma struct: `=` funciona

Ao contrário de arrays, **struct pode ser atribuída com `=`**, e o compilador copia **todos os bytes**:

```c
struct pessoa a = {"Ana", 31, 1.65};
struct pessoa e = a;              // cópia completa e independente
e.idade = 99;
strcpy(e.nome, "Copia");
// e = Copia/99     a continua Ana/31
```

Mudar `e` **não** alterou `a`: são duas variáveis separadas. Note um detalhe curioso: o campo `nome` é um **array** (`char nome[20]`) e, **dentro da struct, ele é copiado inteiro** (os 20 bytes). Com um array solto, `b = a` seria erro de compilação ([[Arrays em C]]); dentro de uma struct, a cópia funciona. Esse é um truque usado para "embrulhar" um array e poder atribuí-lo, passá-lo e devolvê-lo por valor.

## ⚠️ Não existe `==` para structs

```c
if (a == b) ...      // erro de compilação: invalid operands to binary ==
```

Para comparar, compare **campo a campo** (`a.x == b.x && a.y == b.y`). Usar `memcmp` na struct inteira **parece** resolver, mas pode dar **falso** para structs com valores iguais, por causa do **padding** (bytes de enchimento com lixo): veja [[Alinhamento e Padding em C]].

## ⚠️ A cópia rasa (*shallow copy*)

A cópia por `=` copia **os bytes dos campos**. Se um campo é um **ponteiro**, copia-se o **endereço**, **não** o que ele aponta:

```c
struct cli { char *nome; int id; };
struct cli a = { strdup("Ana"), 1 };
struct cli b = a;                // copia o PONTEIRO: a.nome e b.nome apontam para o MESMO texto
b.nome[0] = 'X';
// a.nome = "Xna"   b.nome = "Xna"   (mesmo ponteiro: 1)   ← alterar um mudou o outro!
free(a.nome);
free(b.nome);                    // ERRO: double free (ASan: "attempting double-free")
```

```
   a ┌───────────┬────┐         b ┌───────────┬────┐
     │ nome ─────┼─ 1 │           │ nome ─────┼─ 1 │
     └─────┼─────┴────┘           └─────┼─────┴────┘
           └────────────┬───────────────┘
                        ▼
                   "Xna" \0              ← UM só texto na heap, dois donos
```

A solução é a **cópia profunda** (*deep copy*): copiar **também** o que o ponteiro aponta:

```c
struct cli copia_profunda(const struct cli *o) {
    struct cli c = { strdup(o->nome), o->id };       // texto NOVO na heap
    return c;
}
```

Com ela, `b.nome[0] = 'X'` só altera `b` (`a.nome` continua `Ana`), e cada `free` libera o **seu** texto (sem erros no ASan). A regra: **struct com ponteiro dono de memória** pede funções de **criar**, **copiar** e **destruir** ([[Alocação Dinâmica em C]], [[Erros Clássicos de Memória em C]]).

---

# 📞 4. Passando structs para funções: valor × ponteiro

Como tudo em C, uma struct passada a uma função é **copiada** ([[Funções em C]]). Duas formas:

```c
void faz_aniversario_valor(struct pessoa p) { p.idade++; }        // altera a CÓPIA
void faz_aniversario_ptr(struct pessoa *p)  { p->idade++; }       // altera o ORIGINAL

faz_aniversario_valor(a);    // a.idade continua 30
faz_aniversario_ptr(&a);     // a.idade passa a 31
```

| | **Por valor** (`struct pessoa p`) | **Por ponteiro** (`struct pessoa *p`) |
|---|---|---|
| O que a função recebe | uma **cópia completa** | o **endereço** (8 bytes) |
| Altera o original? | ❌ não | ✅ sim (ou use `const` para impedir) |
| Custo | **proporcional ao tamanho** da struct | **fixo** (8 bytes) |
| Quando usar | structs **pequenas** (um ponto, um par) e quando se quer **não alterar** | structs **grandes**, ou quando a função **precisa alterar** |

Uma `struct big { char buf[1000]; int n; }` tem **1004 bytes**: por valor, cada chamada **copia 1004 bytes**; por ponteiro, **8**. Por isso, para ler uma struct grande **sem alterar**, a forma é **`const struct big *`**:

```c
void mostra(const struct pessoa *p) {          // lê, e o compilador recusa qualquer escrita
    printf("%s, %d anos, %.2f m\n", p->nome, p->idade, p->altura);
}
mostra(&a);
```

Uma função também pode **devolver** uma struct por valor (como `soma` acima): é a forma simples de devolver **vários valores** de uma vez, sem os parâmetros de saída de [[Funções e Ponteiros em C]].

## O operador `->`

Com um **ponteiro** para struct, o acesso ao campo é feito com **`->`**:

```c
struct pessoa *p = &a;
p->idade          // o mesmo que (*p).idade
```

`p->idade` é só uma **abreviação** de `(*p).idade` (desreferencia e depois acessa o campo). Os parênteses são obrigatórios na forma longa, porque `.` tem precedência **maior** que `*` ([[Operadores em C]]): `*p.idade` seria lido como `*(p.idade)`, um erro. Regra: **variável → `.`; ponteiro → `->`**.

```c
struct pessoa *p = malloc(sizeof *p);      // uma struct na heap (sizeof *p: Alocação Dinâmica)
*p = b;                                    // copia a struct b para lá
p->altura = 1.80;
free(p);
```

---

# 🧩 5. Structs dentro de structs e em arrays

## Aninhadas

Um campo pode ser **outra struct**: o acesso encadeia os `.`:

```c
struct ponto      { int x, y; };
struct retangulo  { struct ponto a, b; };          // dois pontos: canto superior e inferior

struct retangulo r = {{0, 0}, {4, 3}};
int area = (r.b.x - r.a.x) * (r.b.y - r.a.y);      // 12     (sizeof r = 16: 4 ints)
```

Uma struct **não pode conter a si mesma** (teria tamanho infinito), mas pode conter um **ponteiro** para o seu próprio tipo (seção 6).

## Arrays de structs

Combina os dois mundos: uma **tabela** em que cada linha é uma struct ([[Arrays em C]]):

```c
struct pessoa lista[] = { {"Carla", 41, 1.7}, {"Ana", 30, 1.6}, {"Bia", 22, 1.5} };
size_t n = sizeof lista / sizeof lista[0];                // 3
for (size_t i = 0; i < n; i++)
    printf("%s (%d)\n", lista[i].nome, lista[i].idade);   // lista[i] é a struct; .nome é o campo
```

Ordenar uma tabela por um **campo** com `qsort` ([[Funções e Ponteiros em C]]): o *callback* converte `const void *` para o tipo da struct e compara o campo escolhido:

```c
int cmp_idade(const void *a, const void *b) {
    const struct pessoa *x = a, *y = b;
    return (x->idade > y->idade) - (x->idade < y->idade);       // -1, 0 ou 1 (sem subtração)
}
qsort(lista, n, sizeof lista[0], cmp_idade);                    // resultado: Bia(22) Ana(30) Carla(41)
```

Trocar o critério (por nome, por altura) é só escrever **outro** *callback*.

---

# 🔗 6. Dois usos clássicos

## Estrutura auto-referente: a lista encadeada

Uma struct pode ter um **ponteiro para o próprio tipo**, e isso é a base de **listas**, **árvores** e **grafos**:

```c
struct no {
    int        valor;
    struct no *prox;          // ponteiro para o PRÓXIMO nó (ou NULL no fim)
};

struct no *topo = NULL;                                           // lista vazia
for (int i = 1; i <= 3; i++) {
    struct no *n = malloc(sizeof *n);
    n->valor = i * 10;
    n->prox  = topo;                                               // aponta para o antigo topo
    topo = n;                                                      // o novo nó vira o topo
}
for (struct no *p = topo; p; p = p->prox) printf("%d -> ", p->valor);
puts("NULL");                                                      // 30 -> 20 -> 10 -> NULL
```

```
   topo ──► ┌────┬───┐   ┌────┬───┐   ┌────┬──────┐
            │ 30 │ ●─┼──►│ 20 │ ●─┼──►│ 10 │ NULL │
            └────┴───┘   └────┴───┘   └────┴──────┘
```

Cada nó é alocado na *heap* e **liberado um a um** no fim (guardando o `prox` **antes** do `free`, senão se perde o resto da lista):

```c
while (topo) { struct no *t = topo->prox; free(topo); topo = t; }
```

Aqui o nome do tipo precisa ser `struct no` **dentro** da própria declaração: um apelido com `typedef` só passa a existir **depois** ([[Enums e typedef em C]]). Em Go, a estrutura equivalente é a mesma ([[Structs]]).

## *Flexible array member*: struct com array de tamanho variável

O **último** campo pode ser um array **sem tamanho** (C99). A struct guarda o **cabeçalho**, e os elementos vêm **logo depois**, num único bloco de `malloc`:

```c
struct vetor {
    size_t n;                 // quantos elementos
    int    dados[];           // sem tamanho: ocupa 0 bytes dentro da struct
};

struct vetor *v = malloc(sizeof *v + 4 * sizeof v->dados[0]);      // cabeçalho + 4 ints
v->n = 4;
for (size_t i = 0; i < v->n; i++) v->dados[i] = (int)(i * i);       // dados[3] = 9
free(v);                                                            // UM free só
```

Teste: `sizeof(struct vetor)` deu **8** (só o `size_t`; o array flexível **não conta**). A vantagem é ter o tamanho e os dados **num único bloco contíguo**, liberado de uma vez. Não pode haver outro campo depois dele, e a struct **não pode** ser copiada por `=` com os dados (só o cabeçalho é copiado).

---

# 🧯 7. Erros mais comuns

| Erro | Exemplo | Efeito | Correção |
|---|---|---|---|
| Esquecer o `;` depois da `}` | `struct a { int x; }` | erro confuso na linha seguinte | `};` |
| Escrever só `pessoa` como tipo | `pessoa a;` | erro de compilação (`unknown type name`) | `struct pessoa a;` (ou `typedef`) |
| Comparar com `==` | `if (a == b)` | erro de compilação | comparar campo a campo |
| `memcmp` na struct inteira | structs com padding | pode dar **falso** com campos iguais | campo a campo |
| `.` em ponteiro / `->` em variável | `p.idade` com `p` ponteiro | erro de compilação | ponteiro: `->`; variável: `.` |
| Cópia rasa de struct com ponteiro | `b = a` com `char *nome` | dois donos: *double free* e alterações cruzadas | cópia profunda (`strdup`) |
| Alterar a cópia achando que é o original | `faz(a)` por valor | o original não muda | passar `&a` |
| Passar struct grande por valor | `struct big` (1004 bytes) | copia a cada chamada | `const struct big *` |
| `sizeof` de ponteiro em vez da struct | `malloc(sizeof p)` com `p` ponteiro | aloca **8** bytes (*overflow*) | `malloc(sizeof *p)` |
| Esquecer de inicializar | `struct pessoa a;` | campos com **lixo** | `= {0}` ou designada |
| Liberar o nó antes de ler `->prox` | `free(n); n = n->prox;` | *use-after-free* | guardar o `prox` antes do `free` |

Para detectar o que escapar: `-Wall -Wextra` e `-fsanitize=address,undefined` ([[Convenções e Estilo]], [[Erros Clássicos de Memória em C]]).

---

# 🧪 8. Para praticar

1. Defina `struct aluno { char nome[30]; int matricula; double nota; }`, crie um **array de 5** alunos (inicialização designada) e imprima o **nome do aluno com a maior nota**.
2. Escreva `void aprova(struct aluno *a)` que soma 1 ponto na nota (limitando a 10) e `double media(const struct aluno *v, size_t n)`.
3. Ordene o array do exercício 1 por **nota decrescente** e depois por **nome** (com `strcmp`), usando dois *callbacks* para o `qsort`.
4. Escreva `struct aluno *novo_aluno(const char *nome, int mat)` que **aloca** a struct na heap, copia o nome com `snprintf` e devolve; depois `void libera_aluno(struct aluno *a)`.
5. Faça uma **pilha** de inteiros com lista encadeada: `push(struct no **topo, int v)`, `pop(struct no **topo)` (devolve o valor e libera o nó) e teste com ASan e UBSan.
6. Crie uma `struct cli { char *nome; }` e escreva `copia_profunda` e `destroi`; mostre que alterar a cópia **não** altera o original, e verifique que não há vazamentos.

---

# ✅ Resumo do Conceito

- **`struct`** agrupa **campos de tipos diferentes** sob um nome (a "ficha cadastral"); o campo é escolhido **pelo nome** (`p.idade`), não por índice
- **Declarar:** `struct pessoa { ... };` cria o **tipo**; `struct pessoa a;` cria a **variável** (o tipo se escreve com as duas palavras)
- **Inicializar:** por ordem, **designada** (`.idade = 25`, mais segura) ou `{0}`; o que faltar fica **zero**; local sem inicializador tem **lixo**; *compound literal*: `(struct ponto){1, 2}`
- **`=` copia a struct inteira** (inclusive arrays internos); **não existe `==`**: compare campo a campo; **cópia rasa** copia ponteiros (dois donos, *double free*), a **profunda** copia o apontado (`strdup`)
- **Em funções:** por **valor** copia (não altera o original; custa o tamanho); por **ponteiro** passa 8 bytes e altera; **`const struct x *`** para só ler; **`.`** para variável, **`->`** para ponteiro (`p->x` ≡ `(*p).x`)
- **Aninhada** (`r.b.x`), **em array** (tabela, ordenável por campo com `qsort`), **auto-referente** (`struct no *prox`: listas, árvores), **flexible array member** (`int dados[];`: cabeçalho + dados num só bloco)
- `malloc(sizeof *p)` acompanha o tipo; o **tamanho real** da struct pode ser **maior** que a soma dos campos: [[Alinhamento e Padding em C]]

---

# 🔗 Conexões com outras anotações

- [[Alinhamento e Padding em C]] — por que `sizeof(struct)` pode ser maior que a soma dos campos
- [[Unions em C]] — vários tipos na **mesma** memória, e a *tagged union* (struct + union + tag)
- [[Enums e typedef em C]] — o apelido que evita repetir `struct` e o campo `tipo` de uma *tagged union*
- [[Campos de Bits e Máscaras em C]] — campos com tamanho em **bits** dentro de uma struct
- [[Arrays em C]] e [[Matrizes em C]] — struct × array, e arrays de structs
- [[Strings em C]] — campos `char[]` e `strdup`
- [[Ponteiros em C]] e [[Funções e Ponteiros em C]] — `->`, passagem por ponteiro e `qsort`
- [[Alocação Dinâmica em C]] — `malloc(sizeof *p)`, `free` e a regra de "quem libera"
- [[Erros Clássicos de Memória em C]] — *double free* e *use-after-free* nas listas
- [[Stack vs Heap em C]] — onde a struct vive (variável local × `malloc`)
- [[Operadores em C]] — precedência de `.`, `->` e `*`
- [[Variáveis e Constantes em C]] — valor inicial e `static`
- [[Structs]] — o equivalente em Go (valores, métodos, *embedding*, mesmo modelo de layout)
