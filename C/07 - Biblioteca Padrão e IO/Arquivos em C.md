---
tags:
  - c
  - c/biblioteca-padrao
  - c/io
  - c/arquivos
source: "Padrão ISO C (C17 §7.21: fopen, fclose, fread, fwrite, fseek, ftell, feof, ferror); experimentos com gcc 13.3 e glibc em Linux x86-64"
---
# Arquivos em C

📚 **Referência:** Padrão ISO C (C17 §7.21, `<stdio.h>`); todos os resultados abaixo foram **medidos** com `gcc` 13.3 e glibc em Linux x86-64 | Anterior: [[Entrada e Saída (stdio) em C]] | Próxima: [[stdlib e Utilitários em C]] | Erros e `errno` em [[Tratamento de Erros em C]]

> 🧭 **Como ler esta nota:** arquivo em C é **um stream como o `stdout`**, só que você mesmo **abre** e **fecha**. A nota segue o ciclo de vida: **abrir** (`fopen` e seus **modos**), **usar** (texto com `fprintf`/`fgets`/`fscanf`; **binário** com `fread`/`fwrite`), **navegar** (`fseek`/`ftell`), **verificar erros** (o que `fopen` e até `fclose` podem devolver) e **fechar**. Como o que vale para o terminal vale para arquivos, a nota anterior é pré-requisito.

---

# 📂 1. O que é abrir um arquivo

Na nota anterior, `stdin`, `stdout` e `stderr` já vinham **abertos**. Para um arquivo em disco, você precisa **pedir ao sistema operacional** para abri-lo. O resultado é um **`FILE *`**: o "identificador" do stream, que guarda o **buffer**, a **posição atual** e o estado de erro ([[Entrada e Saída (stdio) em C]]).

> 💡 **`FILE *`:** ponteiro para uma estrutura **interna** da biblioteca (você não vê os campos; é um **tipo opaco**, como em [[Enums e typedef em C]]). Você só o **recebe** de `fopen` e o **passa** às funções.

Pense num **caderno**: *abrir* é pegar o caderno na estante; ele tem um **marcador de página** (a **posição atual**) que avança conforme você lê ou escreve; *fechar* é guardar o caderno de volta, garantindo que o que você anotou ficou registrado.

O ciclo é sempre o mesmo:

```
   fopen  ──►  (usar: ler / escrever / mover a posição)  ──►  fclose
     │                                                          │
     └─ pode devolver NULL (falhou!)                  pode também falhar!
```

---

# 🔓 2. `fopen`: abrir

```c
FILE *fopen(const char *caminho, const char *modo);
```

Devolve o **`FILE *`** ou **`NULL`** se não conseguiu (arquivo inexistente, sem permissão, disco cheio...). **Sempre confira.**

```c
FILE *f = fopen("notas.txt", "w");
if (f == NULL) {
    perror("fopen");              // imprime "fopen: <motivo>" em stderr
    return 1;
}
```

## Os modos

O segundo argumento diz **o que você pretende fazer**. Testado cada um:

| Modo             | Para quê                        | Se o arquivo **existe**          | Se **não existe** |
| ---------------- | ------------------------------- | -------------------------------- | ----------------- |
| **`"r"`**        | **ler**                         | abre (posição no início)         | **`NULL`**        |
| **`"w"`**        | **escrever**                    | **apaga o conteúdo** (trunca)    | cria              |
| **`"a"`**        | **acrescentar** (*append*)      | escreve **no final**, sem apagar | cria              |
| **`"r+"`**       | ler **e** escrever              | abre, **sem apagar**             | `NULL`            |
| **`"w+"`**       | ler e escrever                  | **apaga o conteúdo**             | cria              |
| **`"a+"`**       | ler e acrescentar               | escreve no final                 | cria              |
| **`"wx"`** (C11) | escrever, **só se não existir** | **`NULL`** (não sobrescreve)     | cria              |

Acrescente **`b`** para **binário** (`"rb"`, `"wb"`, `"ab"`; seção 5). Resultado de uma sequência de testes sobre o mesmo arquivo:

```
"w"  grava "um\n"          →  [um|]
"a"  grava "dois\n"        →  [um|dois|]        (acrescentou)
"w"  grava "tres\n"        →  [tres|]           (apagou tudo e recomeçou!)
"r+" e troca o 1º byte     →  [Tres|]           (alterou no lugar, sem apagar)
"r"  e tenta escrever      →  fputs devolve EOF (falhou)
"r"  de arquivo inexistente→  NULL
"wx" 2ª vez                →  NULL (já existe)
```

> ⚠️ **`"w"` destrói o arquivo existente no instante do `fopen`**, antes de você escrever qualquer coisa. Se o objetivo era **acrescentar**, use `"a"`. Para não sobrescrever sem querer, use `"wx"`.

## Por que o `fopen` falha: `errno`, `perror` e `strerror`

Quando uma chamada do sistema falha, a biblioteca grava o **código do erro** na variável **`errno`** (de `<errno.h>`). Duas formas de traduzi-lo para texto:

```c
FILE *g = fopen("nao_existe.txt", "r");
if (!g) printf("errno=%d (%s)\n", errno, strerror(errno));    // errno=2 (No such file or directory)
if (!g) perror("abrindo nao_existe.txt");                     // abrindo nao_existe.txt: No such file or directory
```

`perror("texto")` escreve `texto: motivo` em **`stderr`**. Mais em [[Tratamento de Erros em C]].

## Caminhos

- **Relativo** (`"notas.txt"`, `"dados/x.bin"`): a partir do **diretório de trabalho** do programa (de onde você o executou, e não onde o `.c` está);
- **Absoluto** (`"/home/ana/notas.txt"`): do início da árvore;
- Pasta inexistente (`"/proc/nao/pode"`) → `NULL` com `errno` = *No such file or directory*.

---

# 🔒 3. `fclose`: fechar (e por que é obrigatório)

```c
if (fclose(f) != 0) perror("fclose");
```

`fclose` faz **três coisas**: (1) **descarrega o buffer** pendente para o disco; (2) **libera** o `FILE` e o descritor do sistema; (3) devolve `0` (ou `EOF` em erro). Esquecer dele causa dois problemas:

**1. Vazamento de recursos.** Cada arquivo aberto consome um descritor, e o sistema limita quantos (algo como 1024 por processo). Um laço que abre sem fechar acaba falhando com *Too many open files*.

**2. Dados perdidos.** Os dados escritos ficam no **buffer** até o `fclose`/`fflush`. Teste com um programa que escreve `"dados importantes\n"` e **sai sem fechar**:

| Como o programa terminou | Tamanho do arquivo |
|---|---|
| `_exit(0)` (sem passar pelo encerramento da `stdio`) | **0 bytes** (tudo perdido) |
| `exit(0)` ou `return` de `main` | **18 bytes** (a `stdio` descarregou) |

Ou seja, um `return` normal "salva" você, mas um *crash* no meio (ou `abort`, `kill`) **perde** o que estava no buffer, como mostrado em [[Entrada e Saída (stdio) em C]].

## `fclose` também pode falhar (e ele é o último a saber)

Como a escrita é **bufferizada**, um erro de disco pode aparecer **só no descarregamento**. Teste gravando em `/dev/full` (um "dispositivo" que sempre devolve *disco cheio*):

```c
FILE *f = fopen("/dev/full", "w");
size_t n = fwrite("abc", 1, 3, f);       // devolve 3: "deu certo" (foi só para o buffer)
if (fclose(f) != 0) puts(strerror(errno));   // fclose FALHOU: No space left on device
```

Moral: em programas que **não podem perder dados**, **confira o retorno de `fclose`** (e de `fflush`), e não apenas o do `fwrite`.

---

# 📝 4. Arquivos de texto

Um arquivo de **texto** guarda **caracteres legíveis**, em linhas terminadas por `\n`. Você usa **as mesmas funções** do terminal, trocando-as pela versão com `f` e passando o `FILE *`:

| Terminal | Arquivo | O que faz |
|---|---|---|
| `printf` | **`fprintf(f, ...)`** | escreve formatado |
| `puts` / `putchar` | **`fputs(s, f)`** / **`fputc(c, f)`** | escreve texto / um caractere |
| `scanf` | **`fscanf(f, ...)`** | lê formatado |
| `fgets(b, n, stdin)` | **`fgets(b, n, f)`** | lê **uma linha** |
| `getchar` | **`fgetc(f)`** | lê **um caractere** (devolve `int`) |

## Escrever

```c
FILE *f = fopen("notas.txt", "w");
if (!f) { perror("fopen"); return 1; }
fprintf(f, "Ana %d %.1f\n", 20, 8.5);
fputs("Bruno 22 7.0\n", f);
fclose(f);
```

O arquivo fica com os bytes `A n a   2 0   8 . 5 \n B r u n o ...`: **só texto** (confirmado com `od -c`). O `\n` é **1 byte** no Linux.

## Ler linha a linha (o padrão mais usado)

```c
FILE *f = fopen("notas.txt", "r");
char linha[64];
while (fgets(linha, sizeof linha, f)) {      // devolve NULL no fim do arquivo
    /* ...processa a linha... */
}
fclose(f);
```

O mesmo `fgets` de [[Strings em C]]: **seguro contra estouro**, mantém o `\n` e **corta** linhas maiores que o buffer.

## Ler valores com `fscanf`

Um arquivo `numeros.txt` com linhas `10 1.5`, `20 3.0`...:

```c
int a; double b; int linhas = 0; double soma = 0;
while (fscanf(f, "%d %lf", &a, &b) == 2) { linhas++; soma += b; }
// lidas 5 linhas, soma da 2a coluna = 22.5
```

Repare no `== 2`: o `fscanf` **devolve quantos campos leu**, e o laço para quando **não** consegue ler os dois (fim do arquivo ou formato errado). A mesma regra do `scanf`: **sempre confira o retorno**. Para entradas **de usuários** ou arquivos "sujos", prefira `fgets` + `sscanf` ([[Entrada e Saída (stdio) em C]]).

## ⚠️ O erro clássico do `feof`

```c
while (!feof(f)) {            // ERRADO
    fgets(linha, sizeof linha, f);
    /* ...usa a linha... */
}
```

`feof(f)` só vira verdadeiro **depois** que uma leitura **tenta passar do fim**. Com um arquivo de **3 linhas**, esse laço rodou **4 vezes**: na 4ª, o `fgets` falha e a "linha" processada é **a anterior repetida** (ou lixo). O certo é **testar o retorno da leitura**:

```c
while (fgets(linha, sizeof linha, f)) { ... }       // 3 iterações, correto
```

Depois do laço, `feof(f)` e `ferror(f)` servem para descobrir **por que** parou: fim normal (`feof` verdadeiro) ou erro de leitura (`ferror` verdadeiro).

## Fim de linha no Windows

No Windows, o texto usa `\r\n`. Lendo no Linux um arquivo assim, o `fgets` devolve `"linha1\r\n"` (**8** caracteres, com o `\r` sobrando antes do `\n`). Para remover, corte também o `\r`: `linha[strcspn(linha, "\r\n")] = '\0';`.

---

# 🧱 5. Arquivos binários: `fread` e `fwrite`

No arquivo **binário**, você grava **os bytes exatamente como estão na memória**, sem converter para texto.

```c
size_t fwrite(const void *dados, size_t tam_elemento, size_t quantidade, FILE *f);
size_t fread (      void *dados, size_t tam_elemento, size_t quantidade, FILE *f);
```

Ambas devolvem **quantos elementos** (não bytes) foram processados. Se for menor que o pedido, houve **fim do arquivo ou erro**.

## Exemplo: um arquivo de registros

```c
struct reg { int id; double nota; char nome[8]; };

struct reg v[3] = {{1, 7.5, "Ana"}, {2, 9.0, "Bruno"}, {3, 6.25, "Carla"}};

FILE *f = fopen("dados.bin", "wb");
size_t n = fwrite(v, sizeof v[0], 3, f);       // grava 3 registros de uma vez
fclose(f);
```

Saída medida: `fwrite gravou 3 registros de 24 bytes` e o arquivo tem **72 bytes** (3 × 24). Lendo de volta:

```c
f = fopen("dados.bin", "rb");
struct reg r;
fread(&r, sizeof r, 1, f);                      // lê UM registro (devolve 1 se deu certo)
```

## Texto × binário

Guardar o inteiro `1000000`:

| Formato | Conteúdo | Tamanho |
|---|---|---|
| Texto (`fprintf("%d")`) | os caracteres `1 0 0 0 0 0 0` | **7 bytes** |
| Binário (`fwrite`) | os bytes `40 42 0f 00` (o valor em 4 bytes, little-endian) | **4 bytes** |

O binário é **mais compacto e rápido** (sem conversão), mas **ilegível** num editor. O texto é **legível, editável** e mais portável.

## ⚠️ Cuidado: o binário "cru" não é portável

O arquivo `dados.bin` mostra o que **realmente** foi gravado (`od -tx1`): `01 00 00 00 | 00 00 00 00 | 00 00 00 00 00 00 1e 40 | 41 6e 61 00 ...`. Repare nos **4 bytes zero** entre o `id` e a `nota`: é o **padding** da struct ([[Alinhamento e Padding em C]]), gravado junto, com o **lixo** que estiver na memória. Gravar uma `struct` inteira assim traz três problemas:

| Problema | Consequência |
|---|---|
| **Padding** | bytes sem sentido no arquivo; muda de compilador para compilador |
| **Ordem dos bytes** (*endianness*) | um arquivo gravado numa máquina *little-endian* é lido errado numa *big-endian* ([[Unions em C]], [[Bits e Bytes]]) |
| **Tamanho dos tipos** | `long` tem 8 bytes no Linux 64 bits e 4 no Windows |

**Regra:** `fwrite` de struct serve para **arquivos temporários ou da mesma máquina**. Para **trocar dados** entre sistemas, grave **campo a campo**, com **tipos de tamanho fixo** (`uint32_t`) e ordem de bytes **definida** (com *shifts*: [[Campos de Bits e Máscaras em C]]), ou use texto.

---

# 🧭 6. A posição no arquivo: `fseek`, `ftell`, `rewind`

Cada stream tem uma **posição atual** (o "marcador de página"), que avança sozinha a cada leitura ou escrita. Dá para **mover** o marcador:

| Função | O que faz |
|---|---|
| **`ftell(f)`** | devolve a **posição atual** (em bytes desde o início) |
| **`fseek(f, deslocamento, origem)`** | move para a posição indicada |
| **`rewind(f)`** | volta ao **início** (e limpa o estado de erro) |

A `origem` pode ser `SEEK_SET` (início), `SEEK_CUR` (posição atual) ou `SEEK_END` (fim).

## Descobrir o tamanho de um arquivo

```c
fseek(f, 0, SEEK_END);        // vai para o fim
long tam = ftell(f);          // a posição do fim = tamanho em bytes
rewind(f);                    // volta ao início
// tamanho do arquivo: 72 bytes (3 registros)
```

## Acesso direto (aleatório) a um registro

Com registros de **tamanho fixo**, o registro `i` está na posição `i × sizeof(registro)`. Dá para **pular direto** sem ler os anteriores:

```c
fseek(f, 2 * (long)sizeof r, SEEK_SET);     // vai para o 3º registro (índice 2)
fread(&r, sizeof r, 1, f);                  // 3o registro: 3 6.25 Carla
```

Uma tentativa de ler mais **depois** do último devolveu `0` (`fread` pediu 5 e leu 0), o sinal de fim do arquivo.

## Ler e escrever no mesmo arquivo (`"r+"`, `"w+"`)

Ao **trocar** de leitura para escrita (ou o contrário) no mesmo stream, o padrão **exige** uma chamada a `fseek` (ou `fflush`) **entre** as duas operações:

```c
FILE *f = fopen("rw.txt", "w+");
fputs("abcdef", f);
rewind(f);
int c = fgetc(f);                     // lê 'a'; posição agora é 1
fseek(f, 0, SEEK_CUR);                // obrigatório antes de escrever
fputc('Z', f);                        // sobrescreve o 'b'
// conteúdo final: aZcdef
```

---

# 🛡️ 7. Tratamento de erros em arquivos

Cada passo pode falhar. O padrão de cuidado:

| Operação          | Como detectar                   | Causas comuns                                  |
| ----------------- | ------------------------------- | ---------------------------------------------- |
| `fopen`           | devolve **`NULL`**              | não existe, sem permissão, pasta inexistente   |
| `fgets` / `fgetc` | `NULL` / `EOF`                  | fim do arquivo **ou** erro (`feof` × `ferror`) |
| `fread`           | devolveu **menos** que o pedido | fim ou erro                                    |
| `fwrite`          | devolveu **menos** que o pedido | disco cheio, erro de E/S                       |
| **`fclose`**      | devolve **`EOF`** (não zero)    | falha ao descarregar o buffer                  |

Usar um `FILE *` **`NULL`** é erro grave: `fgets(b, 8, NULL)` (depois de um `fopen` que falhou e não foi conferido) deu **`Segmentation fault`** (código de saída 139) no teste.

## Um exemplo completo: copiar um arquivo

```c
int copia(const char *de, const char *para) {
    FILE *in = fopen(de, "rb");
    if (!in) return -1;
    FILE *out = fopen(para, "wb");
    if (!out) { fclose(in); return -2; }          // não esquecer de fechar o que já abriu

    unsigned char buf[4096]; size_t n; int rc = 0;
    while ((n = fread(buf, 1, sizeof buf, in)) > 0)
        if (fwrite(buf, 1, n, out) != n) { rc = -3; break; }   // escrita incompleta
    if (ferror(in)) rc = -4;                      // a leitura terminou por erro?
    if (fclose(out) != 0) rc = -5;                // o descarregamento falhou?
    fclose(in);
    return rc;
}
```

Testado: `copia("dados.bin", "copia.bin")` devolveu `0` e `cmp` confirmou que os arquivos são **idênticos**; `copia("nada", "x")` devolveu `-1`. Os blocos de **4096 bytes** são o truque de eficiência: poucas chamadas grandes em vez de milhares de pequenas. Em funções com vários recursos, o padrão `goto limpeza` de [[Controle de Fluxo em C]] evita repetir os `fclose`.

---

# 🧰 8. Outras funções úteis

| Função | O que faz |
|---|---|
| `remove("arq")` | **apaga** o arquivo (devolve `0` ou diferente de zero) |
| `rename("velho", "novo")` | renomeia/move |
| `tmpfile()` | cria um arquivo **temporário** (`"wb+"`) apagado ao fechar |
| `freopen(nome, modo, stream)` | **reaproveita** um stream apontando para outro arquivo |
| `fflush(f)` | descarrega o buffer **sem** fechar |
| `clearerr(f)` | limpa os indicadores `feof` e `ferror` |

Medido: `remove` devolveu `0` e, ao repetir, `-1` (já não existia). `tmpfile` permitiu gravar `temporario`, voltar com `rewind` e ler de volta. E `freopen("redir.txt", "w", stdout)` **redirecionou** o `printf` para o arquivo: foi o que o `>` do terminal fazia ([[Entrada e Saída (stdio) em C]]).

---

# 🧯 9. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Não conferir o `fopen` | `NULL` usado: `Segmentation fault` | `if (!f) { perror(...); return ...; }` |
| `"w"` achando que acrescenta | **apaga** o conteúdo anterior | `"a"` |
| Esquecer o `fclose` | vazamento e **dados perdidos** em crash | sempre fechar (em todos os caminhos de erro) |
| Ignorar o retorno de `fclose`/`fwrite` | **erro de disco** passa despercebido | conferir os dois |
| `while (!feof(f))` | uma iteração a mais | `while (fgets(...))` / `while (fscanf(...) == n)` |
| Guardar `fgetc` em `char` | `EOF` não reconhecido | usar `int` |
| `fwrite` de struct com padding/ponteiros | arquivo não portável (ou ponteiros inválidos) | gravar campo a campo |
| Misturar leitura e escrita sem `fseek` | comportamento indefinido | `fseek(f, 0, SEEK_CUR)` entre as duas |
| Abrir texto como `"rb"`/binário como `"r"` | no Linux não muda, **no Windows sim** | usar o modo certo (`b`) |
| Caminho relativo errado | `fopen` falha | confira o diretório de trabalho (`pwd`) |
| Estourar o limite de descritores | `Too many open files` | fechar dentro do laço |
| Não tratar `\r\n` | `\r` sobrando no fim da linha | `strcspn(linha, "\r\n")` |
| Usar o `FILE *` depois do `fclose` | comportamento indefinido | `f = NULL;` após fechar |

---

# ✅ Resumo do Conceito

- **Arquivo** = *stream* (`FILE *`) que **você abre e fecha**; as funções são as mesmas do terminal com `f` na frente: `fprintf`, `fputs`, `fgets`, `fscanf`, `fgetc`
- **`fopen(caminho, modo)`** devolve `NULL` em falha (**sempre conferir**; `perror`/`strerror(errno)` mostram o motivo); modos: `"r"` ler, **`"w"` apaga e escreve**, `"a"` acrescenta, `"r+"`/`"w+"`/`"a+"` leitura e escrita, `"wx"` só se não existir, **`b`** para binário
- **`fclose`** descarrega o buffer e libera o recurso; sem ele há **vazamento** e, num *crash* (`_exit`), **dados perdidos** (0 bytes × 18 bytes com `exit`); **`fclose` pode falhar** (medido com `/dev/full`): confira o retorno
- **Texto:** ler com `while (fgets(...))` ou `while (fscanf(...) == N)`; **nunca** `while (!feof(f))` (itera uma vez a mais)
- **Binário:** `fwrite`/`fread(ptr, tamanho, quantidade, f)` devolvem **quantidade de elementos**; compacto, mas **não portável** com structs (padding, *endianness*, tamanho dos tipos)
- **Posição:** `ftell`, `fseek` (`SEEK_SET`/`CUR`/`END`), `rewind`; tamanho do arquivo = `fseek(f,0,SEEK_END)` + `ftell`; acesso direto a registros fixos: `fseek(f, i*sizeof r, SEEK_SET)`; entre leitura e escrita em `"r+"`/`"w+"` é preciso um `fseek`
- **Erros:** `feof` × `ferror` explicam por que a leitura parou; copiar arquivos em blocos (`fread`/`fwrite` com `buf[4096]`), conferindo `fwrite` e `fclose`; `remove`, `rename`, `tmpfile` e `freopen` completam o kit

---

# 🔗 Conexões com outras anotações

- [[Entrada e Saída (stdio) em C]] — streams, buffering e as funções que valem para arquivos
- [[Tratamento de Erros em C]] — `errno`, `perror`, `strerror` e códigos de retorno
- [[stdlib e Utilitários em C]] — `strtol`, `qsort` e `exit` (que descarrega os buffers)
- [[Strings em C]] — `fgets`, `strcspn` e `sscanf` para interpretar linhas
- [[Structs em C]] — registros gravados em arquivo
- [[Alinhamento e Padding em C]] — o padding que aparece nos bytes do arquivo binário
- [[Unions em C]] e [[Bits e Bytes]] — *endianness* e portabilidade de dados binários
- [[Campos de Bits e Máscaras em C]] — montar formatos binários byte a byte
- [[Enums e typedef em C]] — `FILE *` como tipo opaco
- [[Controle de Fluxo em C]] — `goto` para limpeza de recursos
- [[Alocação Dinâmica em C]] — o mesmo ciclo "adquirir, usar, liberar" de `malloc`/`free`
- [[Dispositivos de IO]] — descritores de arquivo e o papel do sistema operacional
