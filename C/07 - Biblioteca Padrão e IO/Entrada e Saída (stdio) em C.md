---
tags:
  - c
  - c/biblioteca-padrao
  - c/io
source: "Padrão ISO C (C17 §7.21: <stdio.h>, streams, buffering, printf/scanf); POSIX (getline); experimentos com gcc 13.3 e glibc em Linux x86-64"
---
# Entrada e Saída (`stdio`) em C

📚 **Referência:** Padrão ISO C (C17 §7.21, `<stdio.h>`) e POSIX (`getline`); todos os resultados abaixo foram **medidos** com `gcc` 13.3 e glibc em Linux x86-64 | Anterior: [[Make e Build em C]] | Próxima: [[Arquivos em C]] | Leitura de texto com `fgets` já introduzida em [[Strings em C]]

> 🧭 **Como ler esta nota:** começa pela ideia central, o ***stream*** (um "cano" por onde os dados fluem) e os três que todo programa já tem (`stdin`, `stdout`, `stderr`). Depois vêm a **saída** (`printf` em detalhe, com a tabela de formatos), o **buffering** (por que o texto às vezes aparece **fora de ordem** ou **some**), a **entrada** (`scanf` e seus perigos, `fgets`, `sscanf`, `getchar`) e o **redirecionamento** no terminal. Termina com a receita segura para ler dados do usuário.

---

# 🚰 1. A ideia: *streams*

> 💡 **Stream (fluxo):** uma **sequência de bytes** que entra ou sai do programa, lida ou escrita **em ordem**, sem que o programa precise saber de onde vem ou para onde vai (teclado, tela, arquivo, outro programa).

Pense num **cano de água**: você abre a torneira (lê) ou joga água no cano (escreve), e não se preocupa com o que está do outro lado. Em C, quase toda entrada e saída é feita por **funções da biblioteca `stdio`** (*standard input/output*), declaradas em **`<stdio.h>`**, que trabalham com **streams**, representados por um ponteiro **`FILE *`** ([[Arquivos em C]] mostra como criar os seus).

## Os três streams que já vêm abertos

Todo programa C começa com três streams prontos para uso:

| Stream | Nome | Fica ligado, por padrão, a... | Para quê |
|---|---|---|---|
| **`stdin`** | entrada padrão | o **teclado** | ler dados do usuário |
| **`stdout`** | saída padrão | a **tela** (terminal) | resultados normais do programa |
| **`stderr`** | erro padrão | a **tela** (terminal) | **mensagens de erro** e diagnósticos |

`stdout` e `stderr` aparecem os dois no terminal, mas são **canais separados**, e isso importa (seção 6). Por baixo, o sistema operacional os identifica por números (**descritores de arquivo**): `0` = entrada, `1` = saída, `2` = erro ([[Dispositivos de IO]]).

## A família de funções

A maior parte das funções vem em **pares**: uma versão para o **teclado/tela** e outra para **qualquer stream** (com um `f` na frente e o `FILE *` como parâmetro):

| Para o terminal         | Para qualquer stream                   | Para uma string (em memória)                     |
| ----------------------- | -------------------------------------- | ------------------------------------------------ |
| `printf(fmt, ...)`      | `fprintf(stream, fmt, ...)`            | `sprintf` / **`snprintf`**`(buf, tam, fmt, ...)` |
| `scanf(fmt, ...)`       | `fscanf(stream, fmt, ...)`             | `sscanf(str, fmt, ...)`                          |
| `puts(s)`, `putchar(c)` | `fputs(s, stream)`, `fputc(c, stream)` | —                                                |
| `getchar()`             | `fgetc(stream)`                        | —                                                |
| —                       | `fgets(buf, tam, stream)`              | —                                                |

Ou seja, `printf("x")` equivale a `fprintf(stdout, "x")`, e `scanf(...)` equivale a `fscanf(stdin, ...)`. O mesmo conhecimento vale para arquivos.

---

# 🖨️ 2. Saída: `printf` em detalhe

## 2.1 A anatomia de um formato

O primeiro argumento de `printf` é a **string de formato**: texto comum, misturado com **especificadores** que começam com `%` e são **substituídos** pelos argumentos seguintes, **na ordem**.

```
%  [flags]  [largura]  [.precisão]  [modificador]  tipo
%   -0+      10          .3           l  z  hh     d s f x ...
```

| Parte | Função | Exemplo |
|---|---|---|
| **`%`** | início do especificador | `%d` |
| **flags** | `-` alinha à esquerda; `0` preenche com zeros; `+` mostra o sinal; espaço reserva o sinal; `#` forma alternativa (`0x`) | `%-5d`, `%05d` |
| **largura** | **mínimo** de caracteres (completa com espaços) | `%10s` |
| **`.precisão`** | casas decimais (`f`), máximo de caracteres (`s`), mínimo de dígitos (`d`) | `%.2f`, `%.3s` |
| **modificador** | o **tamanho** do argumento (`l`, `ll`, `z`, `hh`...) | `%ld`, `%zu` |
| **tipo** | **como interpretar** o valor | `d`, `s`, `f`... |

## 2.2 Os tipos mais usados

| Tipo | Argumento | Exemplo → saída |
|---|---|---|
| `%d` / `%i` | `int` (decimal) | `42` → `42` |
| `%u` | `unsigned int` | `4000000000u` → `4000000000` |
| `%ld` / `%lld` | `long` / `long long` | `1L << 40` → `1099511627776` |
| `%zu` | `size_t` (resultado de `sizeof`, `strlen`) | `sizeof(int)` → `4` |
| `%x` / `%X` | hexadecimal (minúsculo / maiúsculo) | `255` → `ff` / `FF` |
| `%o` | octal | `8` → `10` |
| `%f` | `double` (6 casas) | `3.14159265` → `3.141593` |
| `%e` | notação científica | `3.14159265` → `3.141593e+00` |
| `%g` | o mais curto entre `%f` e `%e` | `1e-5` → `1e-05` |
| `%c` | um caractere (`int`) | `65` → `A` |
| `%s` | string (`char *`) | `"Matheus"` → `Matheus` |
| `%p` | ponteiro (endereço) | `(void *)0` → `(nil)` (na glibc) |
| `%%` | o próprio sinal `%` | → `%` |

(Os tipos básicos e seus tamanhos estão em [[Tipos de Dados em C]]; o `%zu` e o `PRId32` de `<inttypes.h>` aparecem lá.)

## 2.3 Largura, alinhamento, flags e precisão (tudo medido)

Com `n = 42`, `pi = 3.14159265` e `s = "Matheus"`:

```c
printf("[%d] [%5d] [%-5d] [%05d] [%+d] [% d]\n", n, n, n, n, n, n);
// [42] [   42] [42   ] [00042] [+42] [ 42]

printf("[%x] [%X] [%#x] [%o] [%#o] [%c] [%%]\n", 255, 255, 255, 8, 8, 'A');
// [ff] [FF] [0xff] [10] [010] [A] [%]

printf("[%f] [%.2f] [%10.3f] [%-10.1f] [%e] [%g]\n", pi, pi, pi, pi, pi, pi);
// [3.141593] [3.14] [     3.142] [3.1       ] [3.141593e+00] [3.14159]

printf("[%s] [%10s] [%-10s] [%.3s]\n", s, s, s, s);
// [Matheus] [   Matheus] [Matheus   ] [Mat]

printf("[%08.3f] [%+.1e] [%5.1f%%]\n", -pi, 12345.678, 99.5);
// [-003.142] [+1.2e+04] [ 99.5%]
```

Leitura rápida: **largura** vale como "ocupe **pelo menos** N colunas" (útil para **tabelas alinhadas**); o **`-`** troca o lado do preenchimento; **`.N`** em `%f` é o **número de casas**, e em `%s` é o **máximo de caracteres** impressos (`%.3s` corta `Matheus` em `Mat`).

## 2.4 Largura e precisão vindas de argumentos: o `*`

Quando o tamanho só é conhecido **na execução**, use `*` e passe o valor **antes** do argumento:

```c
printf("[%*d] [%.*f] [%-*d]\n", 6, n, 3, pi, 6, n);
// [    42] [3.142] [42    ]
```

## 2.5 O valor de retorno

`printf` **devolve o número de caracteres impressos** (ou um valor negativo em caso de erro):

```c
int r = printf("12345\n");       // imprime 12345 e a quebra de linha
printf("devolveu %d\n", r);      // devolveu 6
```

Raramente é usado, mas explica por que `printf` devolve `int`.

## 2.6 Outras funções de saída

```c
puts("puts poe \\n");            // escreve o texto E um '\n' no final
fputs("fputs nao poe ", stdout); // escreve o texto, SEM '\n'
putchar('X');                    // um caractere
fprintf(stderr, "so no stderr\n");   // escreve no canal de ERRO
```

| Função | Quebra de linha automática? |
|---|---|
| `puts(s)` | **sim** (acrescenta `\n`) |
| `fputs(s, stream)` | **não** |
| `printf` / `fprintf` | só se estiver no formato |

## 2.7 O perigo: formato e argumentos devem combinar

O `printf` **não sabe** quantos nem de que tipo são os argumentos: ele **confia** no que o formato diz ([[Funções Variádicas em C]]). Se não combinam, o resultado é **comportamento indefinido**. O `gcc -Wall -Wextra` avisa (`-Wformat`):

```c
printf("%d\n", 2.5);        // warning: format '%d' expects 'int', but argument has type 'double'
printf("%f\n", 5);          // warning: format '%f' expects 'double', but argument has type 'int'
printf("%s\n", 5);          // warning: format '%s' expects 'char *', but argument has type 'int'  → provável travamento
printf("%d %d\n", 5);       // warning: format '%d' expects a matching 'int' argument  → imprime lixo
```

Dois cuidados adicionais: **nunca** use texto do usuário como formato (`printf(texto)`, em vez de `printf("%s", texto)`): se o texto contiver `%`, o `printf` tentará ler argumentos que não existem (uma falha de segurança clássica, o ***format string attack***); e prefira **`snprintf`** a `sprintf`, que **não limita** o tamanho do destino ([[Strings em C]]).

---

# 🧴 3. Buffering: por que o texto some ou sai fora de ordem

Escrever na tela (ou num arquivo) é **lento** comparado com a memória. Para ganhar velocidade, a `stdio` não envia cada `printf` na hora: ela **acumula** o texto num **buffer** (um pedaço de memória) e só o **despeja** no destino de tempos em tempos.

> 💡 **Buffer:** área de memória que guarda temporariamente os dados entre o programa e o destino. **Descarregar** (*flush*) o buffer é enviá-lo de fato.

```
printf("a") ─►┐
printf("b") ─►├─► [ buffer em memória: "abc..." ] ──(flush)──► tela / arquivo / pipe
printf("c") ─►┘
```

## Os três modos

| Modo | Quando descarrega | Usado por padrão em |
|---|---|---|
| **Sem buffer** (*unbuffered*) | **imediatamente**, a cada escrita | **`stderr`** |
| **Por linha** (*line buffered*) | ao escrever um **`\n`** (ou ao encher) | **`stdout`** quando é um **terminal** |
| **Total** (*fully buffered*) | só quando o buffer **enche** (tamanho `BUFSIZ`, **8192** bytes aqui) | **`stdout`** quando vai para **arquivo ou pipe**; arquivos em geral |

Por isso o mesmo programa pode se comportar **diferente** no terminal e redirecionado.

## A experiência: a ordem muda

```c
printf("A (sem \\n)");            // vai para o buffer do stdout
write(1, " [B write] ", 11);      // escreve DIRETO no descritor 1 (ignora o buffer)
fprintf(stderr, "[C stderr] ");   // stderr: sem buffer, sai na hora
printf("D\n");
```

Resultado medido (`./f3 2>&1 | cat`):

```
 [B write] [C stderr] A (sem \n)D
```

`B` e `C` aparecem **antes** de `A`, embora tenham sido escritos depois: `A` ficou **preso no buffer** até o `\n` de `D` (e, na saída para pipe, até o fim do programa). Mesmo num **terminal simulado** (modo "por linha"), `A` só sai junto com o `\n`: **sem `\n`, nada é descarregado**.

Com `fflush(stdout)` logo depois do primeiro `printf`, a ordem fica a esperada: `A (sem \n) [B write] [C stderr] D`.

## O texto que some: o `abort`

```c
printf("antes do abort, sem newline");
abort();                           // termina sem passar pelo fim normal do programa
```

Resultado medido: **não imprimiu nada**. O texto estava no buffer e o programa morreu **sem descarregá-lo**. Isso acontece também com `_exit`, com um *crash* (`SIGSEGV`) e quando o programa é morto: o que está no buffer **se perde**. No término normal (`return` de `main` ou `exit`), a `stdio` descarrega os buffers sozinha.

## Controlando o buffer

| Função | O que faz |
|---|---|
| **`fflush(stdout)`** | descarrega o buffer **agora** (`fflush(NULL)` descarrega todos) |
| **`setvbuf(stream, buf, modo, tam)`** | escolhe o modo: `_IOFBF` (total), `_IOLBF` (linha), `_IONBF` (sem buffer); deve ser chamada **antes** de qualquer E/S no stream |
| **`setbuf(stream, buf)`** | versão simples |

```c
setvbuf(stdout, NULL, _IONBF, 0);     // stdout sem buffer: tudo sai na hora
printf("sem buffer ");
fprintf(stderr, "[err] ");
printf("fim\n");                       // saída: sem buffer [err] fim   (na ordem escrita)
```

## Quando usar `fflush`

- Para exibir um **prompt sem `\n`**: `printf("Digite: "); fflush(stdout);` (em terminais costuma aparecer mesmo sem o `fflush`, porque a leitura da entrada descarrega a saída, mas **o padrão não garante**);
- Ao **misturar** `stdout` com `write` direto, ou com **outro processo** escrevendo no mesmo destino;
- Para um programa longo que **registra progresso** (*log*) e pode morrer: `fflush` depois de cada linha importante, ou use `stderr`;
- Antes de `fork`/`system` (os buffers seriam copiados e **duplicariam** o texto).

---

# ⌨️ 4. Entrada

## 4.1 `scanf`: ler valores formatados

```c
int a, b;
int r = scanf("%d %d", &a, &b);        // lê dois inteiros, separados por espaço/Enter
```

O `scanf` usa o **mesmo estilo de formato** do `printf`, mas **lê** e **guarda** nos endereços que você passa (`&a`, `&b`: por isso o `&`, como visto em [[Ponteiros em C]]). Quatro fatos que evitam a maioria dos bugs:

**1. O retorno é o número de itens lidos com sucesso (e `EOF` se a entrada acabou).** Sempre confira:

| Entrada | `r` | Significado |
|---|---|---|
| `10 20` | **2** | os dois valores lidos |
| `10 abc` | **1** | só o primeiro; `b` **não foi alterado** (continua lixo/zero) |
| (nada, fim do arquivo) | **-1** (`EOF`) | sem dados |

**2. Os espaços em branco no formato (e antes de `%d`, `%f`, `%s`) são ignorados**, inclusive quebras de linha: `10\n20` e `10 20` funcionam igual.

**3. Em caso de falha, o texto que não casou FICA no buffer de entrada.** Testado com `"12abc 7"`:

```
%d lê 12            → r=1
%lf tenta ler "abc" → falha, r=0, "abc" continua na entrada
%9s lê "abc"        → r=1 (a palavra que o número deixou para trás)
```

É a origem do **laço infinito clássico**: `while (scanf("%d", &n) != 1) { puts("invalido"); }` com a entrada `abc`: o `scanf` falha, **não consome** `abc`, e tenta de novo para sempre. Num teste limitado a 3 tentativas, `abc 5` provocou 3 mensagens de "invalido" e deixou `n` **sem valor** (lixo). A saída é **descartar** a linha problemática antes de tentar de novo (seção 4.4).

**4. `%s` não tem limite por padrão:** `scanf("%s", palavra)` com um texto maior que o array **estoura** o buffer. Use sempre a **largura**: `%9s` para um array de **10** (tamanho − 1, por causa do `'\0'`). Mais em [[Strings em C]].

## 4.2 Outros formatos do `scanf`

| Formato | O que lê |
|---|---|
| `%d` `%u` `%ld` `%lld` | inteiros (`%ld` = `long`) |
| `%f` / **`%lf`** | `float` / **`double`** (**atenção**: no `scanf`, `double` exige `%lf`; no `printf`, `%f` serve para os dois) |
| `%c` | **um** caractere, **sem** pular espaços (use `" %c"` para pular) |
| `%9s` | uma **palavra** (até o primeiro espaço), no máximo 9 caracteres |
| `%[^\n]` | tudo **até** o Enter (conjunto negado); também `%39[^\n]` com limite |
| `%n` | grava **quantos caracteres já foram consumidos** (não lê nada) |
| `%*d` | lê e **descarta** o valor (o `*` suprime a atribuição) |

Exemplo de conjunto de caracteres, lendo `um dois,resto da linha aqui`:

```c
int r = scanf("%9s %9[^,],%39[^\n]", a, b, c);
// r=3  a=[um]  b=[dois]  c=[resto da linha aqui]
```

## 4.3 `fgets`: ler uma linha com segurança

Já visto em [[Strings em C]]: `fgets(buf, tam, stream)` lê **uma linha inteira**, no máximo `tam − 1` caracteres, **sempre terminando com `'\0'`**, e **nunca estoura** o array. Mantém o `'\n'` da linha, se coube. Devolve `NULL` no fim da entrada ou em erro.

```c
char linha[64];
while (fgets(linha, sizeof linha, stdin)) {      // repete até acabar a entrada
    linha[strcspn(linha, "\n")] = '\0';           // remove o '\n'
    /* ...usa a linha... */
}
```

Quando a linha **não cabe**, o `fgets` **corta** e a **continuação** vem na leitura seguinte. Com um buffer de 8 e a entrada `abcdefghij`, as leituras foram `[abcdefg]`, `[hij\n]` e `[xy\n]`: a linha longa virou **dois pedaços**.

## 4.4 O problema do Enter sobrando (`scanf` + `fgets`)

O erro mais famoso de iniciantes:

```c
printf("idade: "); scanf("%d", &idade);
printf("nome: ");  fgets(nome, sizeof nome, stdin);
```

Com a entrada `30⏎Ana⏎`, o resultado é **`nome=[\n]`** (uma linha vazia!). O `scanf("%d")` leu `30` e **deixou o `\n`** no buffer; o `fgets` leu **esse** `\n` como se fosse uma linha em branco.

A solução é **descartar o resto da linha** depois do `scanf`:

```c
int c;
while ((c = getchar()) != '\n' && c != EOF) { }   // consome até o fim da linha
```

Com isso, `nome=[Ana\n]`. Mas há uma solução melhor: **não misturar** os dois (seção 4.6).

## 4.5 `getchar` e o fim da entrada (`EOF`)

`getchar()` lê **um caractere** e devolve um **`int`** (não `char`), porque precisa representar **todos os 256 valores** de um byte **e mais** um valor especial: **`EOF`** (*end of file*, normalmente `-1`), que indica **fim da entrada** (Ctrl+D no terminal; o fim do arquivo ou do pipe). Por isso o resultado vai numa variável `int`:

```c
int c, n = 0, linhas = 0;
while ((c = getchar()) != EOF) { n++; if (c == '\n') linhas++; }
printf("%d caracteres, %d linhas\n", n, linhas);       // com "ola\nmundo\n": 10 caracteres, 2 linhas
```

Guardar o retorno de `getchar` num `char` é um erro clássico: dependendo da plataforma, o `EOF` não é reconhecido (laço infinito) ou um byte legítimo (`0xFF`) é confundido com ele.

## 4.6 A receita segura: `fgets` + `sscanf`

O padrão profissional separa **duas tarefas**: (1) **ler uma linha inteira** com `fgets` (sem estouro, sem deixar lixo); (2) **interpretar** o texto com `sscanf` (o `scanf` que lê de uma **string**) ou `strtol` ([[Strings em C]]).

```c
char linha[64]; int x, y;
while (fgets(linha, sizeof linha, stdin)) {
    linha[strcspn(linha, "\n")] = '\0';
    if (sscanf(linha, "%d,%d", &x, &y) == 2) printf("par: %d e %d (soma %d)\n", x, y, x + y);
    else                                     printf("linha invalida: [%s]\n", linha);
}
```

Com a entrada `3,4 / abc / 10,20 / (linha vazia) / 7,x`:

```
par: 3 e 4 (soma 7)
linha invalida: [abc]
par: 10 e 20 (soma 30)
linha invalida: []
linha invalida: [7,x]
```

Vantagens: **uma linha ruim não contamina a próxima** (ela já foi consumida inteira); você pode **tentar vários formatos** na mesma linha; e o `sscanf` devolve quantos campos casaram. O `%n` ajuda a saber **quanto** foi consumido: `sscanf("10 20 resto", "%d %d%n", ...)` deu `consumidos=5`.

## 4.7 `getline` (POSIX): linha de **qualquer** tamanho

O `fgets` exige um tamanho fixo. A função **`getline`** (POSIX, não ISO C: precisa de `#define _POSIX_C_SOURCE 200809L` antes dos `#include`) **aloca e cresce** o buffer sozinha:

```c
char *linha = NULL; size_t cap = 0; ssize_t n;
while ((n = getline(&linha, &cap, stdin)) != -1)
    printf("li %zd bytes (cap %zu): %s", n, cap, linha);
free(linha);                                          // você libera
```

Medido: a linha curta ocupou capacidade `120`; uma linha de **163 bytes** fez o buffer **crescer** para `240`. Quem libera é você (`free`, [[Alocação Dinâmica em C]]).

> ⚠️ **Nunca use `gets`.** Ela lê uma linha **sem limite** e foi **removida** do padrão (C11). Use `fgets` ou `getline`.

---

# 🔀 5. Redirecionamento: `stdout` e `stderr` separados

O terminal (o *shell*) pode **trocar** o destino de cada stream, sem alterar o programa:

| Sintaxe | Significa |
|---|---|
| `./prog > saida.txt` | `stdout` vai para o **arquivo** (sobrescreve) |
| `./prog >> saida.txt` | `stdout` **acrescenta** ao arquivo |
| `./prog 2> erros.txt` | **`stderr`** vai para o arquivo |
| `./prog < entrada.txt` | **`stdin`** vem do arquivo |
| `./prog 2>&1` | `stderr` vai para o mesmo lugar que `stdout` |
| `a \| b` | o `stdout` de `a` vira o `stdin` de `b` (um **pipe**) |

Testado com um programa que escreve em `stdout` e `stderr`:

```
$ ./f6 > saida.txt 2> erro.txt
$ cat saida.txt            ← só o que foi para stdout
puts poe \n
fputs nao poe X
fprintf(stdout)
$ cat erro.txt             ← só o que foi para stderr
so no stderr
```

**É por isso que mensagens de erro vão para `stderr`:** o usuário pode guardar os **resultados** num arquivo (`> saida.txt`) e ainda **ver os erros** na tela (ou o contrário, `2> /dev/null`, descartando-os). O programa de teste imprimiu `entrada invalida` em `stderr`, retornou `1` e, ao descartar o `stderr`, só o **código de saída** (`exit=1`) denunciou a falha.

```c
if (scanf("%d", &n) != 1) { fprintf(stderr, "entrada invalida\n"); return 1; }
```

A mesma convenção vale para o **código de saída**: `0` = sucesso, diferente de zero = erro ([[Tratamento de Erros em C]]). E, por usar `stdin`/`stdout`, o programa vira uma **peça de pipeline** (`cat arq | ./prog | sort`), que é o jeito Unix de combinar ferramentas.

---

# 🧯 6. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Formato não combina com o argumento | lixo ou travamento (`-Wformat` avisa) | conferir tipos; ligar `-Wall -Wextra` |
| `printf(texto_do_usuario)` | falha de segurança (*format string*) | `printf("%s", texto)` |
| `scanf("%d", n)` sem `&` | `Segmentation fault` | `scanf("%d", &n)` |
| `scanf("%s", s)` sem largura | estouro de buffer | `%9s` (tamanho − 1) |
| Não conferir o retorno do `scanf` | usa variável **sem valor** | `if (scanf(...) != 1)` |
| `while (scanf("%d", &n) != 1)` com texto | **laço infinito** (a entrada ruim não é consumida) | descartar a linha ou usar `fgets` + `sscanf` |
| `scanf` + `fgets` seguidos | `fgets` lê o `\n` sobrando | limpar o buffer ou usar só `fgets` |
| `%f` no `scanf` para `double` | valor errado | `%lf` |
| `char c = getchar();` | `EOF` não detectado | `int c` |
| `gets(buf)` | estouro (função removida) | `fgets` / `getline` |
| Esquecer `\n` no fim do `printf` | texto "preso" no buffer, ordem estranha | `\n` ou `fflush(stdout)` |
| Esperar texto de um programa que morreu | saída perdida (`abort`, *crash*) | `fflush` ou `stderr` (sem buffer) |
| Mensagem de erro em `stdout` | misturada aos resultados no pipe/arquivo | `fprintf(stderr, ...)` |
| `printf("%d", sizeof x)` | tipo errado (`size_t`) | `%zu` |

---

# ✅ Resumo do Conceito

- **Stream** = fluxo de bytes (`FILE *`); todo programa tem **`stdin`** (teclado), **`stdout`** (tela) e **`stderr`** (erros, também na tela, mas **canal separado**)
- **Saída:** `printf(fmt, ...)` ≡ `fprintf(stdout, ...)`; formato `%[flags][largura][.precisão][modificador]tipo`; `%d %u %ld %zu %x %o %f %e %g %c %s %p %%`; `*` pega largura/precisão de argumento; `puts` põe `\n`, `fputs` não; **formato e argumentos devem casar** (`-Wformat`) e **nunca** use texto do usuário como formato
- **Buffering:** `stderr` sem buffer; `stdout` **por linha** no terminal e **total** (8192 bytes) em arquivo/pipe; sem `\n` o texto fica preso; `abort`/crash **perdem** o buffer; **`fflush(stdout)`** e **`setvbuf`** controlam
- **`scanf`:** devolve **quantos itens leu** (ou `EOF`); em falha, o texto ruim **fica na entrada** (cuidado com laços); `%s` precisa de **largura**; `%lf` para `double`; `%[^\n]` lê até o Enter; `&` obrigatório
- **`fgets`** lê uma linha com segurança (mantém o `\n`; linha longa vira pedaços); **`getchar`** devolve **`int`** e `EOF` marca o fim; **`getline`** (POSIX) cresce sozinho
- **Receita segura:** `fgets` para ler a linha + `sscanf`/`strtol` para interpretar; não misturar `scanf` com `fgets` (o Enter sobra); **nunca** `gets`
- **Redirecionamento:** `>`, `>>`, `<`, `2>`, `2>&1`, `|`; erros vão para **`stderr`**, resultados para **`stdout`**; o código de saída (`0` ok) completa a interface

---

# 🔗 Conexões com outras anotações

- [[Arquivos em C]] — o mesmo conjunto de funções (`fprintf`, `fgets`, `fscanf`) aplicado a arquivos reais com `fopen`
- [[Tratamento de Erros em C]] — retorno de `scanf`/`fgets`, `perror`, `errno` e o código de saída
- [[stdlib e Utilitários em C]] — `strtol`, `atoi` e conversão segura de texto em número
- [[Strings em C]] — `fgets`, `scanf("%s")`, `snprintf` e `strtol` em detalhe
- [[Ponteiros em C]] — por que o `scanf` precisa do `&`
- [[Funções Variádicas em C]] — por que `printf` não confere tipos e `va_list`
- [[Tipos de Dados em C]] — `%zu`, `PRId32` e tamanhos dos tipos
- [[Alocação Dinâmica em C]] — `getline` aloca; você dá `free`
- [[Pré-processador em C]] — `-D`, `__FILE__`/`__LINE__` em mensagens de *log*
- [[Dispositivos de IO]] — descritores 0, 1 e 2 e o papel do sistema operacional
- [[Como C Funciona]] — o fim normal do programa (`exit`) descarrega os buffers
