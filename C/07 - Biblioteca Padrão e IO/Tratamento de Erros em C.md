---
tags:
  - c
  - c/biblioteca-padrao
  - c/erros
source: "Padrão ISO C (C17 §7.5: <errno.h>; §7.21.10.4: perror; §7.24.6.2: strerror); experimentos com gcc 13.3, glibc e AddressSanitizer em Linux x86-64"
---
# Tratamento de Erros em C

📚 **Referência:** Padrão ISO C (C17, `<errno.h>`, `perror`, `strerror`); todos os resultados abaixo foram **medidos** com `gcc` 13.3 e glibc em Linux x86-64 | Anterior: [[stdlib e Utilitários em C]] | Próxima: [[Chamadas de Sistema em C]] (módulo 08) | Compare com [[O Padrão error em Go]] e [[Múltiplos Retornos e Erros]]

> 🧭 **Como ler esta nota:** em C **não há exceções**: um erro é só **um valor** que a função devolve, e **ignorá-lo** é permitido (e é a maior fonte de bugs). A nota mostra **como cada função sinaliza falha** (a tabela de convenções), **`errno`** (o "motivo" do erro) com `perror` e `strerror` e as suas **regras de uso**, depois os **padrões de código** para tratar erros sem repetição (status + parâmetros de saída, enum de erros, `goto limpeza`) e como o programa **informa o resultado** (`stderr` e código de saída).

---

# 🚦 1. A filosofia: erro é um valor

Em linguagens com exceções (Java, Python), uma falha **interrompe** o fluxo e sobe até alguém tratá-la; se ninguém tratar, o programa **para**. Em C, **não existe isso**:

> 💡 **Tratamento de erros em C:** a função **devolve um valor especial** (`NULL`, `-1`, `EOF`...) para indicar falha, e **cabe ao chamador** conferi-lo. Se o chamador não conferir, o programa **continua**, usando um resultado inválido.

É o mesmo modelo de Go (`valor, err := f()`: [[O Padrão error em Go]]), com uma diferença: em Go o compilador reclama de variáveis não usadas e o `err` está sempre **visível** no retorno; em C o valor de retorno pode ser **descartado em silêncio**. Um `fopen` não conferido vira um `Segmentation fault` mais adiante ([[Arquivos em C]]).

```c
FILE *f = fopen("dados.txt", "r");
fgets(linha, sizeof linha, f);        // se fopen falhou, f é NULL → travamento aqui
```

A regra de ouro de [[Convenções e Estilo]]: **toda função que pode falhar tem o retorno conferido**.

---

# 📋 2. Como cada função avisa que falhou

Não há uma convenção única: **cada função** tem a sua. É preciso **ler a documentação** (`man função`) e conferir o jeito certo:

| Função | Sinal de **falha** | Observação |
|---|---|---|
| `fopen`, `fdopen`, `tmpfile` | devolve **`NULL`** | motivo em `errno` |
| `malloc`, `calloc`, `realloc` | devolve **`NULL`** | `ENOMEM`; no `realloc`, o bloco antigo **continua válido** ([[Alocação Dinâmica em C]]) |
| `fgets` | devolve **`NULL`** | fim da entrada **ou** erro (`feof`/`ferror`) |
| `fclose`, `fflush` | devolve **`EOF`** (≠ 0) | pode revelar erro de escrita **atrasado** ([[Arquivos em C]]) |
| `fgetc`, `getchar` | devolve **`EOF`** | fim ou erro |
| `scanf`, `fscanf`, `sscanf` | devolve **menos itens que o esperado** (ou `EOF`) | **conferir o número** ([[Entrada e Saída (stdio) em C]]) |
| `printf`, `fprintf` | devolve **valor negativo** | (quase nunca conferido) |
| `snprintf` | devolve o tamanho **que seria** escrito; `>= n` = **truncou** | ([[Strings em C]]) |
| `fread`, `fwrite` | devolve **menos elementos** que o pedido | |
| `strtol` | **`errno == ERANGE`** + `fim` | sem retorno especial ([[stdlib e Utilitários em C]]) |
| `remove`, `rename` | devolve **diferente de zero** | |
| `system` | status do comando (`-1` se não conseguiu rodar) | |
| funções POSIX (`open`, `read`, `write`) | devolve **`-1`** | motivo em `errno` |

Repare que o **"valor de falha"** varia: `NULL` para funções que devolvem ponteiro, `EOF`/`-1` para as de inteiro, e **contagem menor** para as de bloco. Um erro típico é trocar uma convenção pela outra (`if (fopen(...) == -1)`, ou `if (!fclose(f))`).

---

# 🔎 3. `errno`: o motivo do erro

Saber **que** falhou muitas vezes não basta: é preciso saber **por quê** (arquivo não existe? sem permissão? disco cheio?). Para isso existe a variável **`errno`** (de `<errno.h>`).

> 💡 **`errno`:** uma variável global (na prática, **por *thread***) onde as funções da biblioteca e do sistema gravam um **código numérico do erro** quando falham. Cada código tem um nome de macro (`ENOENT`, `EACCES`...).

## 3.1 Os códigos mais comuns

Valores no Linux (medidos), com o texto que `strerror` devolve:

| Macro | Valor | Texto | Quando |
|---|---|---|---|
| `ENOENT` | 2 | No such file or directory | arquivo ou pasta **não existe** |
| `EACCES` | 13 | Permission denied | **sem permissão** |
| `EEXIST` | 17 | File exists | já existe (ex.: `wx`) |
| `EISDIR` | 21 | Is a directory | é uma **pasta** (você abriu uma pasta para escrever) |
| `EINVAL` | 22 | Invalid argument | argumento **inválido** |
| `ENOMEM` | 12 | Cannot allocate memory | **sem memória** |
| `ERANGE` | 34 | Numerical result out of range | resultado **fora da faixa** (`strtol`) |
| `EINTR` | 4 | Interrupted system call | interrompido por um sinal |

Os **números** variam entre sistemas; use sempre as **macros**.

## 3.2 Traduzindo para texto: `strerror` e `perror`

```c
FILE *f = fopen("nao_existe.txt", "r");
if (!f) {
    printf("%d: %s\n", errno, strerror(errno));   // 2: No such file or directory
    perror("abrindo nao_existe.txt");              // abrindo nao_existe.txt: No such file or directory
}
```

| Função | O que faz |
|---|---|
| **`strerror(código)`** | devolve o **texto** do erro (`char *`, não altere nem guarde por muito tempo); código desconhecido vira `Unknown error 999` |
| **`perror("prefixo")`** | escreve `prefixo: texto do errno` em **`stderr`** (atalho para o caso mais comum) |

## 3.3 As regras de uso do `errno` (onde se erra)

**Regra 1: só consulte `errno` depois de uma falha.** `errno` **não é zerado** quando uma chamada dá certo. Medido: depois de um `fopen` que falhou com `EISDIR` (21), um `fopen` **bem-sucedido** deixou `errno` ainda em **21**. Olhar `errno` sem saber que houve erro é ler um valor **antigo**.

```c
if (fopen(...) == NULL)  /* só aqui o errno vale */ ;
```

**Regra 2: zere antes quando o erro **só** é sinalizado por `errno`.** Como no `strtol` (`errno = 0;` antes da chamada, e depois `if (errno == ERANGE)`) ([[stdlib e Utilitários em C]]).

**Regra 3: salve o valor logo.** **Qualquer** chamada de biblioteca seguinte (até um `printf` ou `fprintf` de *log*) pode, em tese, **alterar** o `errno`. Se você precisa dele depois, copie-o **imediatamente**:

```c
f = fopen("nao_existe.txt", "r");
int salvo = errno;                          // guarda já
fprintf(stderr, "[log] algo\n");            // pode mexer no errno (o padrão permite)
printf("salvo=%d (%s)\n", salvo, strerror(salvo));       // salvo=2 (No such file or directory)
```

Nos testes, o `printf` e o `fprintf(stderr, ...)` **não** alteraram o `errno` neste sistema, mas o padrão **não garante** isso, e é uma fonte de bugs em outras plataformas. Guarde sempre.

**Regra 4: `errno` não é "o código de retorno".** A falha é sinalizada pelo **retorno**; o `errno` só explica **por quê**. Não escreva `if (errno) ...`.

## 3.4 Exemplo: a memória acaba

```c
void *p = malloc((size_t)1 << 62);          // pede 4 exbibytes
if (!p) printf("NULL, errno=%d (%s)\n", errno, strerror(errno));
// NULL, errno=12 (Cannot allocate memory)
```

Nos sistemas modernos, `malloc` pequeno raramente falha (o Linux "empresta" memória e só cobra quando você a usa), mas **pedidos absurdos** ou limites de recursos (`ulimit`) fazem falhar. **Confira sempre.** Detalhe: `malloc(0)` devolveu um ponteiro **não-NULL** neste sistema (o padrão permite `NULL` ou um ponteiro único; não tire conclusão de nenhum dos dois).

---

# 🧩 4. Padrões de código para tratar erros

Tratar erros em **cada** função, sem repetir código nem esquecer de liberar recursos, é a parte difícil. Os padrões abaixo aparecem em todo código C sério.

## 4.1 Retornar um **status** e usar **parâmetros de saída**

A função devolve só "deu certo?" e entrega o **resultado** por ponteiro ([[Funções e Ponteiros em C]], [[Ponteiros em C]]):

```c
int parse_int(const char *s, int *out);     // 0 = ok, -1 = erro; o valor vai em *out
```

Isso libera o **valor de retorno** para o erro e deixa o resultado **só** nos casos de sucesso. (Em Go, é a razão do retorno múltiplo `valor, err`.)

## 4.2 Um `enum` de erros e uma função de mensagem

Em vez de `-1` genérico, dê **nomes** aos erros ([[Enums e typedef em C]]):

```c
typedef enum { OK = 0, ERR_ARQUIVO, ERR_MEMORIA, ERR_FORMATO } status_t;

static const char *status_msg(status_t s) {
    switch (s) {                                  // sem default: -Wswitch avisa se esquecer um caso
    case OK:          return "sucesso";
    case ERR_ARQUIVO: return "erro de arquivo";
    case ERR_MEMORIA: return "memoria insuficiente";
    case ERR_FORMATO: return "formato invalido";
    }
    return "status desconhecido";
}
```

## 4.3 `goto limpeza`: um único ponto de saída

Quando a função **adquire vários recursos** (arquivo, memória), cada falha precisa **liberar o que já foi adquirido**. Repetir os `free`/`fclose` em cada `return` é um convite ao vazamento. O idioma de C é o **`goto` para um rótulo de limpeza** ([[Controle de Fluxo em C]]):

```c
static status_t le_valores(const char *nome, int **out, size_t *n_out) {
    status_t st = OK;
    FILE *f = NULL; int *v = NULL;                 // tudo começa em NULL

    f = fopen(nome, "r");
    if (!f) { st = ERR_ARQUIVO; goto limpeza; }

    size_t n;
    if (fscanf(f, "%zu", &n) != 1 || n == 0 || n > 1000) { st = ERR_FORMATO; goto limpeza; }

    v = malloc(n * sizeof *v);
    if (!v) { st = ERR_MEMORIA; goto limpeza; }

    for (size_t i = 0; i < n; i++)
        if (fscanf(f, "%d", &v[i]) != 1) { st = ERR_FORMATO; goto limpeza; }

    *out = v; *n_out = n; v = NULL;               // sucesso: ENTREGA a posse ao chamador

limpeza:
    free(v);                                       // free(NULL) é seguro: não faz nada
    if (f) fclose(f);
    return st;
}
```

O que faz este padrão funcionar:

| Detalhe | Por quê |
|---|---|
| Todos os recursos **iniciam em `NULL`** | assim a limpeza sabe **o que** foi adquirido |
| **Um só** `limpeza:` no fim | cada recurso é liberado **em um lugar** |
| `free(NULL)` é seguro; `if (f) fclose(f)` | a limpeza roda também quando falta algo |
| No sucesso, **`v = NULL` depois de entregar** | o `free(v)` da limpeza **não** apaga o que o chamador vai usar |

Testado com quatro arquivos e compilado com `-fsanitize=address,undefined` (sem vazamentos nem erros):

```
curto.txt:     formato invalido        (prometia 3 números, tinha 2)
lixo.txt:      formato invalido        (não começava com número)
naoexiste.txt: erro de arquivo
ok.txt:        3 valores, soma=60
```

O `goto` aqui é **aceito e idiomático** (o kernel do Linux o usa assim); o que se evita é o `goto` que pula para trás ou para lugares distantes.

## 4.4 Propagar o erro para quem chamou

Uma função de **biblioteca** (reusável) **não decide** o que fazer com o erro: ela **devolve** o status, e quem a chamou, que conhece o contexto, escolhe entre tentar de novo, avisar o usuário ou encerrar. **Evite `exit()` dentro de funções de biblioteca**; reserve-o para o `main` ou para erros realmente fatais.

---

# 🖥️ 5. O programa informa o resultado ao mundo

Quando o erro chega ao `main`, o programa deve (1) **explicar** ao usuário e (2) **sinalizar** ao sistema.

```c
int main(int argc, char **argv) {
    if (argc != 2) { fprintf(stderr, "uso: %s <arquivo>\n", argv[0]); return EXIT_FAILURE; }
    FILE *f = fopen(argv[1], "r");
    if (!f) { perror(argv[1]); return EXIT_FAILURE; }
    puts("aberto"); fclose(f);
    return EXIT_SUCCESS;
}
```

Resultados medidos:

```
$ ./e6                  →  uso: ./e6 <arquivo>             (código de saída 1)
$ ./e6 nada.txt         →  nada.txt: No such file or directory   (código 1)
$ ./e6 /etc/passwd      →  aberto                          (código 0)
```

Duas convenções que o resto do ecossistema espera:

- **Mensagens de erro vão para `stderr`**, não `stdout`: assim o usuário pode redirecionar os resultados (`> saida.txt`) e continuar **vendo** os erros ([[Entrada e Saída (stdio) em C]]); o texto começa com o **nome do programa ou do arquivo** (como `perror(argv[1])` faz);
- **Código de saída**: `0` = sucesso, diferente de zero = falha (`EXIT_FAILURE`). É isso que o shell (`$?`, `&&`, `||`), o `make` e *scripts* usam para decidir se continuam ([[Make e Build em C]]):

```
$ ./e6 nada.txt 2>/dev/null && echo SUCESSO || echo "FALHOU (codigo $?)"
FALHOU (codigo 1)
```

---

# 🧪 6. Erro de execução × erro de programação

Nem todo problema é um "erro" a tratar. Convém distinguir:

|             | **Erro de execução** (esperado)                                   | **Erro de programação** (bug)                                                           |
| ----------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Exemplos    | arquivo não existe, rede caiu, usuário digitou letra, disco cheio | índice fora do limite, ponteiro `NULL` desreferenciado, *use-after-free*                |
| Quem causa  | o **ambiente** ou o usuário                                       | o **programador**                                                                       |
| O que fazer | **tratar**: conferir retorno, avisar, tentar de novo              | **corrigir o código**; durante o desenvolvimento, **`assert`** + *sanitizers*           |
| Ferramentas | `if`, `errno`, `perror`, códigos de status                        | `assert`, `-Wall -Wextra`, ASan/UBSan, `valgrind` ([[Erros Clássicos de Memória em C]]) |

```c
assert(i < n);                          // "isto NUNCA deveria acontecer" (some com -DNDEBUG)
if (!f) { perror("fopen"); ... }        // "isto PODE acontecer": trate sempre
```

Dois pontos: **nunca** use `assert` para checar entrada do usuário ou retorno de `fopen` (ele **desaparece** com `NDEBUG`: [[Pré-processador em C]]); e comportamento indefinido (UB) **não** é um erro que o programa reporta: ele pode "funcionar", travar ou corromper dados em silêncio.

---

# ⚖️ 7. Comparação com Go e com exceções

| | **C** | **Go** | **Java/Python** |
|---|---|---|---|
| Como sinaliza | valor de retorno (`NULL`, `-1`...) + `errno` | segundo retorno `error` | **exceção** |
| Esquecer de tratar | **silencioso** | possível (`_`) mas explícito | a exceção sobe e derruba o programa |
| Motivo do erro | `errno` (**global**, frágil) | o próprio valor `error` (texto, tipo, encadeamento) | a classe/mensagem da exceção |
| Limpeza de recursos | `goto limpeza` (manual) | `defer` | `finally` / `with` |
| Erro fatal | `abort()` / `exit()` | `panic` | exceção não tratada |

Em C, a disciplina é **sua**: o compilador não ajuda a lembrar de conferir o retorno. Por isso os padrões desta nota (status + enum, `goto limpeza`) e as ferramentas de análise valem tanto. Existe ainda `setjmp`/`longjmp` (saltos "não locais", uma espécie de exceção rudimentar), mas é raro e delicado; não substitui o tratamento por retorno.

---

# 🧯 8. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Não conferir `fopen`/`malloc` | `NULL` usado: `Segmentation fault` | `if (!p) { ... }` |
| Conferir pelo valor errado | `if (fopen(...) == -1)` nunca é verdadeiro | `== NULL` para ponteiros |
| Ler `errno` sem ter falhado | valor **antigo** (não é zerado no sucesso) | só consultar após o retorno de falha |
| Esquecer `errno = 0` antes de `strtol` | `ERANGE` velho confunde | zerar antes |
| Não salvar o `errno` | outra chamada altera antes de você usar | `int salvo = errno;` |
| `if (errno)` como teste de erro | falsos positivos | conferir o **retorno** |
| Mensagem de erro em `stdout` | mistura com os resultados | `fprintf(stderr, ...)` / `perror` |
| Sempre `return 0` em `main` | scripts/`make` acham que deu certo | `EXIT_FAILURE` em falha |
| `exit()` dentro de função de biblioteca | tira do chamador o direito de decidir | devolver status |
| Vazar recursos nos caminhos de erro | `return` no meio sem `free`/`fclose` | `goto limpeza` com ponteiros iniciados em `NULL` |
| `assert` para validar entrada | some com `NDEBUG` | `if` + mensagem |
| Ignorar `fclose`/`fwrite` | **perda silenciosa de dados** | conferir ([[Arquivos em C]]) |
| `scanf` sem conferir o retorno | usa variável sem valor | `!= 1` |
| Usar `strerror` e guardar o ponteiro | o texto pode ser sobrescrito | copiar com `snprintf` |

---

# ✅ Resumo do Conceito

- **C não tem exceções**: erro é um **valor devolvido**; **ignorá-lo** é permitido e perigoso; confira **sempre** o retorno de `fopen`, `malloc`, `scanf`, `fclose`...
- **Cada função tem a sua convenção** de falha: `NULL` (ponteiros), `EOF`/`-1` (inteiros), **contagem menor** (`fread`/`fwrite`/`scanf`), `ERANGE` (`strtol`); consulte `man`
- **`errno`** (`<errno.h>`) explica **por quê**: `ENOENT` 2, `EACCES` 13, `EEXIST` 17, `ENOMEM` 12, `EINVAL` 22, `ERANGE` 34...; **`strerror(errno)`** devolve o texto e **`perror("prefixo")`** escreve em **`stderr`**
- **Regras do `errno`:** consulte **só após falha**; **não é zerado** no sucesso (medido: continuou `21`); **zere antes** quando só ele sinaliza (`strtol`); **salve logo**; não use `if (errno)` como teste
- **Padrões:** status + parâmetros de saída; `enum` de erros + função de mensagem; **`goto limpeza`** com recursos iniciados em `NULL` (um só ponto de saída, `free(NULL)` seguro, posse entregue com `v = NULL`); bibliotecas **devolvem** erros e não chamam `exit`
- **Programa:** erros em **`stderr`** com `perror`/nome do arquivo; **código de saída** `0` ok, `EXIT_FAILURE` falha (usado por shell e `make`)
- **Erro de execução** (tratar com `if`) × **erro de programação** (`assert`, sanitizers, corrigir): `assert` **não** substitui validação, e UB não é reportado pelo programa
- Em Go o erro é um valor explícito com `defer`; em C a **disciplina** de conferir e limpar é toda do programador

---

# 🔗 Conexões com outras anotações

- [[Arquivos em C]] — `fopen`, `fclose` e o erro que aparece só no descarregamento do buffer
- [[Entrada e Saída (stdio) em C]] — `stderr`, retorno de `scanf`/`fgets` e redirecionamento
- [[stdlib e Utilitários em C]] — `strtol` com `errno`/`ERANGE`, `exit`, `atexit` e `EXIT_FAILURE`
- [[Alocação Dinâmica em C]] — `malloc` pode devolver `NULL`; `realloc` e o bloco antigo
- [[Erros Clássicos de Memória em C]] — bugs de programação: `use-after-free`, `double free`, sanitizers
- [[Controle de Fluxo em C]] — o `goto` para limpeza
- [[Pré-processador em C]] — `assert` e `NDEBUG`
- [[Make e Build em C]] — o código de saída decide se a *build* continua
- [[Funções em C]] e [[Funções e Ponteiros em C]] — parâmetros de saída com ponteiros
- [[Enums e typedef em C]] — `enum` de status e `switch` com `-Wswitch`
- [[Strings em C]] — `snprintf` e truncamento
- [[Convenções e Estilo]] — "verifique o retorno" como regra de estilo
- [[O Padrão error em Go]], [[Múltiplos Retornos e Erros]] e [[Defer, Panic e Recover]] — o mesmo problema resolvido em Go
