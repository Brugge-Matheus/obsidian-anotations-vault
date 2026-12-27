---
tags:
  - c
  - c/funcoes
source: "Padrão ISO C (C17/C23: funções, protótipos, passagem de argumentos, linkagem); experimentos com gcc 13.3 em Linux x86-64"
---
# Funções em C

📚 **Referência:** Padrão ISO C (C17/C23) e experimentos reais com `gcc` 13.3 (`-S`, `nm`, `-O0` e `-O2`) | Anterior: [[Strings em C]] | Próxima: [[Recursão em C]] | Compare com [[Funções — Fundamentos]] (Go)

---

# 🧩 O que é uma função

> 💡 **Função:** um bloco de código **com nome**, que recebe **valores de entrada** (parâmetros), executa e pode devolver **um valor** de saída. Serve para **reutilizar** código, **dividir** um problema em partes e **dar nome** ao que o trecho faz.

```c
int soma(int a, int b) {       // tipo de retorno, nome, parâmetros
    return a + b;               // corpo: um bloco (veja Sintaxe, Blocos e Escopo)
}
```

| Parte | Exemplo | Observação |
|---|---|---|
| **Tipo de retorno** | `int` | `void` se não devolve nada ([[Tipos de Dados em C]]) |
| **Nome** | `soma` | segue as convenções de [[Convenções e Estilo]] (`snake_case`, verbo) |
| **Parâmetros** | `int a, int b` | **cada um precisa do seu tipo** (`int a, b` é erro) |
| **Corpo** | `{ ... }` | um bloco; tem escopo próprio ([[Sintaxe, Blocos e Escopo em C]]) |
| **Chamada** | `soma(2, 3)` | os valores passados são os **argumentos** |

> 💡 **Parâmetro × argumento:** *parâmetro* é a variável na **definição** (`a`, `b`); *argumento* é o valor **passado na chamada** (`2`, `3`).

---

# 📜 Declaração, protótipo e definição

O compilador lê o arquivo **de cima para baixo**, então precisa **conhecer** a função antes da primeira chamada. Daí a distinção:

| Termo | O que é | Exemplo |
|---|---|---|
| **Protótipo** (*declaração*) | só o **cabeçalho**, terminado por `;`: nome, parâmetros e retorno | `int soma(int a, int b);` |
| **Definição** | o cabeçalho **com o corpo** | `int soma(int a, int b) { ... }` |

O protótipo permite chamar a função **antes** de defini-la (ou definida em **outro arquivo**, tema da modularização) e deixa o compilador **verificar** os argumentos: número, tipos e conversões automáticas ([[Conversões de Tipo em C]]). É a mesma ideia de declaração × definição de [[Variáveis e Constantes em C]].

## Chamar sem declarar

Chamar `soma` **antes** de ela existir, sem protótipo, mostra o perigo. Com `-std=c17` o `gcc` emitiu apenas um **aviso** (`-Wimplicit-function-declaration`: *implicit declaration of function 'soma'*), e o compilador **supõe** que a função devolve `int` e aceita qualquer argumento. Isso é regra do C89, **removida** no C99; compiladores mais novos já a tratam como **erro**. **Sempre declare antes de usar.**

## `()` × `(void)`: uma pegadinha histórica

| Declaração | Em C17 e anterior | Em C23 |
|---|---|---|
| `int f(void)` | **nenhum** parâmetro | nenhum |
| `int f()` | parâmetros **não especificados** (aceita qualquer coisa) | **igual a `(void)`** |

Teste real: com `int vazio() {...}`, a chamada `vazio(1, 2, 3)` **compilou sem aviso** em `-std=c17`, mas em `-std=c2x` deu `error: too many arguments`. Regra: **use sempre `(void)`** para "sem parâmetros", como em `int main(void)` ([[Convenções e Estilo]]).

---

# 📦 Passagem de argumentos: sempre por valor

Cada parâmetro é uma **variável local** da função, **inicializada com uma cópia** do argumento. Modificá-la **não afeta** o original (testado em [[Ponteiros em C]]: `falha_copia(m)` deixou `m = 1`). Duas consequências:

- Para a função **alterar** o dado do chamador, passe o seu **endereço** ([[Ponteiros em C]]);
- Para **arrays**, a "cópia" é só o **endereço do primeiro elemento**, por isso a função altera o original e perde o tamanho: passe `size_t n` junto ([[Arrays e Ponteiros em C]]).

A **ordem** em que os argumentos são avaliados é **não especificada** (testado em [[Operadores em C]]: `gcc` e `clang` avaliaram em ordens opostas). Não escreva `f(i++, i++)`.

---

# ↩️ O retorno

- `return expr;` **encerra** a função e **devolve** o valor, **convertido** para o tipo de retorno ([[Conversões de Tipo em C]]). `return;` (sem valor) encerra uma função `void`.
- Uma função devolve **um só valor**. Para devolver vários, use **parâmetros de saída** (ponteiros, [[Ponteiros em C]]) ou, mais adiante, uma `struct`.
- **Nunca devolva o endereço de uma variável local**: ela some quando a função termina (ponteiro pendurado, [[Sintaxe, Blocos e Escopo em C]]).

> ⚠️ **Esquecer o `return` num caminho** de uma função não-`void` é **UB** se o chamador usar o valor. Teste real: `int f(int x) { if (x > 0) return 1; }` chamada com `-1` imprimiu **`1214759267`** (lixo). O `-Wall` avisa: `control reaches end of non-void function` (`-Wreturn-type`). Em `main`, o `return 0;` final é **implícito** ([[Como C Funciona]]).

---

# 🚪 `main` e a linha de comando: `argc` e `argv`

O `main` também é uma **função**, e o sistema a chama quando o programa começa ([[Como C Funciona]]). Ela pode ser escrita de duas formas:

```c
int main(void)                          // ignora os argumentos da linha de comando
int main(int argc, char *argv[])        // recebe os argumentos (também aceita char **argv)
```

> 💡 **Argumentos da linha de comando:** são as palavras que você digita **depois do nome do programa**, no shell. Em `./prog ola 42`, os argumentos são `ola` e `42`. Eles chegam ao `main` pelos parâmetros **`argc`** e **`argv`**, e é assim que um programa **recebe informação de fora** sem perguntar nada ao usuário (como o `ls -l /tmp` recebe `-l` e `/tmp`).

## De onde vêm os argumentos

```
$ ./args ola "mundo cruel" 42
   │
   ├─ 1) o SHELL lê a linha, separa em "palavras" e resolve aspas, $VARIAVEIS e curingas (*.txt)
   ├─ 2) o shell faz fork + exec, entregando essa lista ao novo processo (ver Processos em C)
   ├─ 3) o kernel coloca os textos na pilha inicial do processo
   └─ 4) o código de partida do C chama  main(argc, argv)  com a lista pronta
```

Ou seja, **quem monta a lista é o shell** (ou qualquer programa que faça `exec`: é o `argv` do `execv` da seção 5 de [[Processos em C]]). O seu `main` só **recebe** o resultado.

## Os dois parâmetros

| Parâmetro | Tipo | O que é |
|---|---|---|
| **`argc`** (*argument count*) | `int` | **quantos** argumentos chegaram, **contando o nome do programa** |
| **`argv`** (*argument vector*) | `char *[]` (ou `char **`) | **array de strings**, uma por argumento |

Para `./args ola "mundo cruel" 42`:

```
argc = 4
argv ──► ┌─────────┐
         │ argv[0] │──► "./args"          ← o nome pelo qual o programa foi chamado
         │ argv[1] │──► "ola"
         │ argv[2] │──► "mundo cruel"     ← as aspas juntaram as duas palavras em UM argumento
         │ argv[3] │──► "42"              ← é TEXTO, não o número 42
         │ argv[4] │──► NULL              ← o array termina em NULL (garantido pelo padrão)
         └─────────┘
```

Pontos importantes:

- **`argv[0]` é o nome do programa**, como foi chamado (`./args`); por isso os argumentos "de verdade" começam em **`argv[1]`**, e `argc` é **1 a mais** que a quantidade que você digitou.
- **`argv[argc]` é sempre `NULL`.** Dá para percorrer o array até achar o `NULL`, sem usar o `argc`.
- Cada `argv[i]` é um `char *`, ou seja, uma **string** ([[Strings em C]]); `argv[i][0]` é a primeira letra dela.
- `char *argv[]` e `char **argv` são **a mesma coisa** em um parâmetro: o array vira ponteiro ao ser passado ([[Arrays e Ponteiros em C]]).
- Os textos de `argv` **podem ser alterados** pelo programa.

## Exemplo 1: imprimir os argumentos

```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    printf("argc = %d\n", argc);
    for (int i = 0; i < argc; i++)
        printf("argv[%d] = \"%s\"\n", i, argv[i]);
    printf("argv[%d] = %s\n", argc, argv[argc] == NULL ? "NULL" : "?");
    return 0;
}
```

Passo a passo: o `for` percorre de `0` até `argc - 1`, e a cada volta imprime o texto de `argv[i]`; a última linha confirma que a posição `argc` guarda `NULL`. Saída medida com `./args ola "mundo cruel" 42`:

```
argc = 4
argv[0] = "./args"
argv[1] = "ola"
argv[2] = "mundo cruel"
argv[3] = "42"
argv[4] = NULL
```

Sem digitar nada (`./args`), o resultado foi `argc = 1` (só o nome do programa) e `argv[1] = NULL`.

## O que o shell faz **antes** de o programa receber os argumentos

O programa **não vê** o que você digitou, e sim o que o shell **já processou**:

| Você digita                                     | O programa recebe                   | Quem fez                                 |
| ----------------------------------------------- | ----------------------------------- | ---------------------------------------- |
| `./args "mundo cruel"`                          | **1** argumento: `mundo cruel`      | as **aspas** juntam as palavras          |
| `./args *.txt` (com `a.txt` e `b.txt` na pasta) | **2** argumentos: `a.txt` e `b.txt` | o shell **expande o curinga** `*`        |
| `./args "$HOME"`                                | `/root`                             | o shell **substitui a variável**         |
| `./args '$HOME'`                                | `$HOME` (o texto literal)           | aspas simples **impedem** a substituição |
| `./args ''`                                     | um argumento **vazio** (`""`)       | existe, mas sem letras                   |

Medido: `./args *.txt` deu `argc = 3` (o nome mais os dois arquivos). Por isso um programa que recebe `*.txt` nunca vê o `*`: vê a lista de arquivos já pronta.

## Tudo chega como texto: convertendo para número

Em `./soma 3 4 5`, os argumentos são os **textos** `"3"`, `"4"` e `"5"`, não números. Para calcular, é preciso **converter**. A função segura é `strtol` ([[stdlib e Utilitários em C]]), porque **avisa** quando o texto não é um número (a `atoi` devolve `0` para `"abc"` e não dá como distinguir de um `"0"` verdadeiro):

```c
#include <stdio.h>
#include <stdlib.h>
#include <errno.h>

int main(int argc, char *argv[]) {
    if (argc < 2) {                                            // (1) confere se veio algo
        fprintf(stderr, "uso: %s <numero> [numero ...]\n", argv[0]);
        return EXIT_FAILURE;
    }
    long total = 0;
    for (int i = 1; i < argc; i++) {                           // (2) começa em 1: pula o nome
        char *fim;
        errno = 0;
        long n = strtol(argv[i], &fim, 10);                    // (3) converte, base 10
        if (errno != 0 || fim == argv[i] || *fim != '\0') {    // (4) deu certo?
            fprintf(stderr, "%s: \"%s\" nao e um numero valido\n", argv[0], argv[i]);
            return EXIT_FAILURE;
        }
        total += n;
    }
    printf("soma = %ld\n", total);
    return EXIT_SUCCESS;
}
```

Passo a passo:

1. Se `argc < 2`, o usuário não passou nenhum número: o programa **explica o uso** (em `stderr`, para não misturar com o resultado) e sai com falha.
2. O laço começa em **`i = 1`**, porque `argv[0]` é o nome do programa.
3. `strtol(texto, &fim, 10)` converte o texto em número e grava em `fim` **onde parou de entender** (o endereço da primeira letra que sobrou).
4. A conversão só é válida se **leu algo** (`fim != argv[i]`), **leu tudo** (`*fim == '\0'`, o fim do texto) e **não estourou** (`errno == 0`).

Saídas medidas:

```
$ ./soma 3 4 5
soma = 12                                   (código de saída 0)
$ ./soma 10 abc
./soma: "abc" nao e um numero valido        (código de saída 1)
$ ./soma
uso: ./soma <numero> [numero ...]           (código de saída 1)
```

Os códigos de saída são os de [[Processos em C]] e [[Tratamento de Erros em C]]; o shell os lê em `$?`.

## Sempre confira o `argc` antes de usar `argv[1]`

O `C` não confere nada por você. Se o programa usa `argv[1]` sem checar, e o usuário **não passou** argumento, `argv[1]` é `NULL`, e usar um `NULL` como string **quebra o programa**:

```c
int main(int argc, char *argv[]) {
    (void)argc;
    printf("tamanho de argv[1] = %zu\n", strlen(argv[1]));    // sem conferir argc!
    return 0;
}
```

```
$ ./sem            →  Segmentation fault   (código 139)
$ ./sem teste      →  tamanho de argv[1] = 5
```

A correção é a primeira checagem do exemplo da soma: `if (argc < 2) { ...; return EXIT_FAILURE; }`. É a regra da seção *Boas práticas* desta nota: **valide as entradas**.

## Exemplo 2: opções com `-v` e `-n valor`

Programas reais aceitam **opções** (`-v`, `-n 3`) misturadas com argumentos. A forma mais simples é percorrer o `argv` e **tratar cada texto** conforme o que ele é:

```c
int verboso = 0, vezes = 1;
const char *nome = NULL;
for (int i = 1; i < argc; i++) {
    if (strcmp(argv[i], "-v") == 0) {
        verboso = 1;                                   // opção sem valor
    } else if (strcmp(argv[i], "-n") == 0) {
        if (i + 1 >= argc) { fprintf(stderr, "-n precisa de um valor\n"); return 2; }
        vezes = atoi(argv[++i]);                       // opção COM valor: pega o próximo
    } else if (argv[i][0] == '-') {
        fprintf(stderr, "opcao desconhecida: %s\n", argv[i]); return 2;
    } else {
        nome = argv[i];                                // sem '-': é o argumento principal
    }
}
```

Passo a passo: para cada argumento, `strcmp` diz se é `-v` (só liga uma chave); se é `-n`, o **valor está no próximo** argumento, então o `++i` o consome e **avança o laço** para não tratá-lo de novo; qualquer outro texto começando com `-` é opção desconhecida; o que sobra é o nome. (`strcmp` devolve `0` quando os textos são iguais: [[Strings em C]].)

```
$ ./cli Ana                   →  ola, Ana!
$ ./cli -v -n 2 Bruno         →  [verboso] ola, Bruno!   (duas vezes)
$ ./cli -x Ana                →  opcao desconhecida: -x   (código 2)
$ ./cli -n                    →  -n precisa de um valor   (código 2)
$ ./cli                       →  uso: ./cli [-v] [-n vezes] nome   (código 2)
```

Para programas maiores, existe a função **`getopt`** (`<unistd.h>`, padrão POSIX), que faz esse trabalho de reconhecer opções (inclusive agrupadas, como `-vn`) para você.

## Outros detalhes

- **Tamanho máximo:** o total de argumentos (mais o ambiente) tem limite no sistema, `ARG_MAX`, que no ambiente de teste vale **2 097 152 bytes (2 MiB)**. Passar uma lista gigante de arquivos pode estourá-lo (`Argument list too long`).
- **Variáveis de ambiente** (`HOME`, `PATH`) **não** vêm em `argv`: leia com `getenv("HOME")` ([[stdlib e Utilitários em C]]). Existe uma forma `main(argc, argv, envp)` com um terceiro parâmetro, mas **não é padrão** C; prefira `getenv`.
- **`main` com `int main(void)`** é válido quando você não precisa dos argumentos; ao usar `argc`/`argv`, o nome dos parâmetros é livre (`ac`/`av`), mas `argc`/`argv` é o uso universal.

## Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Usar `argv[1]` sem conferir `argc` | `Segmentation fault` se faltar argumento | `if (argc < 2) { usar uso(); return EXIT_FAILURE; }` |
| Começar o laço em `0` e tratar `argv[0]` como argumento | o nome do programa entra na conta | começar em `1` |
| Tratar `argv[i]` como número (`argv[1] + 1`) | soma em **ponteiro**, não em número | converter com `strtol` |
| `atoi` para entrada do usuário | `"abc"` vira `0` sem aviso | `strtol` com checagem de `fim` e `errno` |
| Comparar textos com `==` (`argv[1] == "-v"`) | compara **endereços**, nunca é verdadeiro | `strcmp(argv[1], "-v") == 0` |
| Esperar receber o `*` de `*.txt` | o shell já expandiu para a lista de arquivos | tratar uma **lista** de argumentos |
| Esperar que `"a b"` seja 2 argumentos | as aspas fazem um só | o shell decide a separação |

---

# 📚 O que acontece numa chamada: a pilha

Cada chamada cria, na **pilha** (*stack*), um bloco chamado ***stack frame*** (quadro) com os **parâmetros**, as **variáveis locais** e o **endereço de retorno** (para onde voltar). Ao terminar, o quadro é **descartado**. É por isso que as variáveis locais **deixam de existir** no `return` ([[Sintaxe, Blocos e Escopo em C]]).

Teste real: `nivel1` chama `nivel2`, que chama `nivel3`, cada uma com uma variável local:

```
nivel1: &a = 0x7ffcde822cc4
nivel2: &b = 0x7ffcde822ca4      ← 32 bytes MAIS BAIXO
nivel3: &c = 0x7ffcde822c84      ← mais 32 bytes abaixo
```

Cada chamada **empilha** um quadro (32 bytes aqui) em endereços **cada vez menores**: no x86 a pilha **cresce para baixo**. Quando as chamadas retornam, o espaço é reaproveitado. A pilha é **limitada** (8 MiB no Linux, [[Arrays em C]]), tema de [[Recursão em C]] e de [[Stack vs Heap em C]].

## Como os argumentos chegam (convenção de chamada)

No Linux x86-64 ([[Processadores]]; chamada *System V ABI*, citada em [[Como C Funciona]]) os primeiros argumentos inteiros vão em **registradores** (`rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`) e o **retorno** volta em `rax`/`eax`. O `gcc -O0 -S` de `int soma(int a, int b)` confirma:

```asm
soma:
    mov  DWORD PTR -4[rbp], edi    ; a chega em edi → vai para a pilha
    mov  DWORD PTR -8[rbp], esi    ; b chega em esi
    mov  edx, DWORD PTR -4[rbp]
    mov  eax, DWORD PTR -8[rbp]
    add  eax, edx                  ; resultado em eax
    ret                            ; volta ao endereço de retorno
```

E a chamada vira uma instrução **`call`** (que empilha o endereço de retorno). Com `-O2`, uma função pequena como `dobra(x) { return soma(x, x); }` **nem chama nada**: o compilador **embute** (*inline*) o corpo e o código final é só `lea eax, [rdi+rdi]` + `ret` ([[O Compilador]]).

---

# 🔒 Visibilidade: `static` e `inline`

Por padrão, uma função é **visível para todo o programa** (*ligação externa*). Isso tem uma consequência:

- **Nomes são globais e únicos:** C **não tem sobrecarga** (duas funções com o mesmo nome e parâmetros diferentes). Definir `f` em dois arquivos dá erro do *linker*: `multiple definition of 'f'` ([[Fases da Compilação]]).
- **`static`** em uma função a torna **privada ao arquivo** (*ligação interna*): outros arquivos nem a enxergam, e o nome pode se repetir. É a forma de esconder funções auxiliares. Conferido com `nm`: `publica` aparece como **`T`** (símbolo exportado) e `privada` como **`t`** minúsculo (local). A mesma lógica vale para variáveis globais ([[Variáveis e Constantes em C]]).
- **`inline`** (C99) é só uma **sugestão** ao compilador para embutir o corpo no ponto da chamada, evitando o custo do `call`. O compilador decide sozinho (o `-O2` já embute funções pequenas sem pedir). Usa-se `static inline` em funções minúsculas definidas em cabeçalhos.

O `-Wmissing-prototypes` do `gcc` (fora do `-Wall`) avisa quando uma função **exportada** não tem protótipo anterior (*no previous prototype for 'publica'*), um bom sinal de que ela devia ser `static` ou ter um protótipo num `.h`. Cabeçalhos e linkagem estão em [[Arquivos de Cabeçalho em C]] e [[static, extern e Linkagem em C]].

---

# 🧼 Boas práticas

| Prática | Motivo |
|---|---|
| **Uma função, uma tarefa** e nome que diga qual (`calcular_media`, não `proc`) | leitura e testes |
| **Protótipo antes do uso**; `(void)` para "sem parâmetros" | o compilador confere os argumentos |
| `const T *` em parâmetros **somente leitura** | documenta e protege ([[Ponteiros em C]]) |
| Passe o **tamanho** junto de qualquer array ou buffer | o tamanho se perde na chamada |
| **Valide** ponteiros e tamanhos de entrada | C não confere nada por você |
| Evite **variáveis globais**; prefira parâmetros e retorno | funções previsíveis e testáveis |
| Funções auxiliares como **`static`** | não poluem o espaço de nomes global |
| Compile com `-Wall -Wextra` (e `-Wmissing-prototypes`) | acha `return` esquecido, parâmetro não usado, protótipo ausente |

---

# ✅ Resumo do Conceito

- **Função** = bloco nomeado com **parâmetros** (cópias dos **argumentos**) e **um** valor de retorno; cada parâmetro leva seu próprio tipo
- **Protótipo** (`tipo nome(params);`) declara; a **definição** traz o corpo; **declare antes de usar** (chamada implícita foi removida no C99)
- **`f()` ≠ `f(void)`** até o C17 (parâmetros não especificados); **sempre `(void)`**; no C23 os dois são iguais
- **Sempre por valor**; para alterar o chamador, passe **endereços**; em arrays chega só o endereço do 1º elemento
- **Retorno:** convertido ao tipo declarado; **não devolva endereço de local**; esquecer o `return` num caminho é **UB** (`-Wreturn-type`)
- Cada chamada cria um ***stack frame*** na pilha (cresce para baixo; 32 bytes por nível no teste); args em `rdi`/`rsi`... e retorno em `eax`; `-O2` pode **embutir** funções pequenas
- **Nomes são globais**, sem sobrecarga; **`static`** torna a função privada ao arquivo (`t` no `nm`); `inline` é só sugestão
- **`main(int argc, char *argv[])`** recebe a linha de comando: `argc` = quantidade (**contando o nome do programa**), `argv` = array de **strings** terminado em `NULL` (`argv[argc] == NULL`); os argumentos reais começam em **`argv[1]`**; o **shell** monta a lista (aspas, curingas e `$VAR` já resolvidos) e tudo chega como **texto** (converter com `strtol`); **confira `argc`** antes de usar `argv[1]`
- Boas práticas: uma tarefa por função, `const` em leitura, passar tamanho, evitar globais, `-Wall -Wextra`

---

# 🔗 Conexões com outras anotações

- [[Strings em C]] e [[Arrays em C]] — arrays e strings como parâmetros, `const char *` e `size_t n`
- [[Ponteiros em C]] — passagem por ponteiro e parâmetros de saída
- [[Arrays e Ponteiros em C]] — por que o array chega como endereço
- [[Sintaxe, Blocos e Escopo em C]] — escopo e tempo de vida dos parâmetros e locais
- [[Conversões de Tipo em C]] — conversão de argumentos e do valor de retorno
- [[Operadores em C]] — ordem de avaliação dos argumentos
- [[Como C Funciona]] — `main`, ABI e regiões de memória; [[Processadores]] — registradores e `call`/`ret`
- [[Processos em C]] — como o `exec` entrega o `argv` ao programa novo (o shell faz `fork` + `exec`)
- [[stdlib e Utilitários em C]] — `strtol`, `atoi` e `getenv`; [[Tratamento de Erros em C]] — códigos de saída e `stderr`
- [[Fases da Compilação]] e [[O Compilador]] — `gcc -S`, linker, símbolos e *inlining*
- [[Convenções e Estilo]] — nomes, `(void)` e avisos
- [[Funções — Fundamentos]] — o equivalente em Go (vários retornos, funções como valores)
