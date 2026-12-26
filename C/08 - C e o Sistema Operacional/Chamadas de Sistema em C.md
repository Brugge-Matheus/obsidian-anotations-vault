---
tags:
  - c
  - c/sistema-operacional
  - c/syscalls
source: "Linux man-pages (open, read, write, close, lseek, dup2, stat, syscall, strace); POSIX.1-2017; experimentos com gcc 13.3, glibc e strace em Linux x86-64"
---
# Chamadas de Sistema em C

📚 **Referência:** páginas `man 2` do Linux (seção 2 = chamadas de sistema), POSIX.1-2017 e experimentos reais com `gcc` 13.3, glibc e `strace` em Linux x86-64 | Anterior: [[Tratamento de Erros em C]] | Próxima: [[Processos em C]] | A teoria geral está em [[System Calls]] e [[Syscalls para Gerenciamento de Arquivos]]

> 🧭 **Como ler esta nota:** até aqui, tudo que o seu programa fez (`printf`, `fopen`, `malloc`) passou por **funções da biblioteca padrão**. Esta nota mostra **a camada de baixo**: as **chamadas de sistema** (*syscalls*), o **único jeito** de um programa pedir algo ao sistema operacional. A seção 1 explica a ideia, a seção 2 o **descritor de arquivo**, a seção 3 percorre `open`/`read`/`write`/`close` **linha a linha**, a seção 4 mostra com o `strace` o que o `printf` realmente faz por baixo, e a seção 5 usa `dup2` para redirecionar a saída (o `>` do shell).

---

# 🚪 1. O que é uma chamada de sistema

## 1.1 O problema: o seu programa não pode tocar no hardware

Seu programa roda em **modo usuário**, com permissões **limitadas**: não pode ler o disco, escrever na tela ou abrir uma conexão de rede diretamente. Quem pode é o **núcleo** (*kernel*) do sistema operacional, que roda em **modo kernel** (privilegiado) ([[Hardware de Proteção]]).

> 💡 **Chamada de sistema (*system call*, *syscall*):** o pedido que o programa faz ao **kernel** para que ele execute uma operação privilegiada em seu nome (abrir arquivo, escrever, criar processo...). É a **única porta** entre o modo usuário e o modo kernel ([[System Calls]]).

Uma analogia: o programa é um **cliente** no balcão de um banco; o kernel é o **caixa**, o único com acesso ao cofre. O cliente preenche um formulário (os argumentos), o caixa executa e devolve o resultado.

## 1.2 O caminho de uma chamada

Quando você escreve `write(1, "oi", 2)` em C:

```
seu código C        write(1, "oi", 2)
      │
      ▼
libc (glibc)        função "write": coloca o número da syscall e os argumentos
      │              nos registradores e executa a instrução especial "syscall"
      ▼ ─────────────── fronteira: modo usuário → modo kernel ───────────────
kernel              faz o trabalho (escreve no terminal/arquivo/pipe)
      │
      ▼ ─────────────── volta ao modo usuário ──────────────────────────────
libc                devolve o resultado (ou -1 e preenche errno)
```

Para o programador C, `write` parece uma função qualquer: é um **invólucro** (*wrapper*) da `libc` em torno da syscall. Cada syscall tem um **número** (no Linux x86-64, `write` é a 1, `getpid` é a 39). Dá para chamar pelo número, com `syscall()`:

```c
printf("getpid libc=%d  syscall(SYS_getpid)=%ld\n", getpid(), syscall(SYS_getpid));
// os dois valores são idênticos
```

## 1.3 Syscalls são caras, por isso existe o *buffer*

Cada travessia **modo usuário → kernel → usuário** custa tempo (centenas de ciclos ou mais). É a razão de existir o **buffer** da `stdio` ([[Entrada e Saída (stdio) em C]]): em vez de uma syscall por `printf`, a biblioteca **junta** vários e faz **uma** (seção 4).

## 1.4 Onde ficam: `<unistd.h>` e `<fcntl.h>`

As funções desta nota são do **POSIX** (padrão dos sistemas tipo Unix: Linux, macOS, BSD), e **não** do C padrão: vêm de `<unistd.h>` (`read`, `write`, `close`, `lseek`), `<fcntl.h>` (`open` e as *flags*) e `<sys/stat.h>` (`stat`). No Windows, os equivalentes têm outros nomes ([[API do Windows]]).

---

# 🔢 2. O descritor de arquivo (*file descriptor*)

> 💡 **Descritor de arquivo (*fd*):** um **número inteiro pequeno** que o kernel entrega quando você abre algo (arquivo, pipe, *socket*, terminal). Daí em diante, você identifica aquele recurso **pelo número**. É o "ticket" que o kernel dá ao programa.

Todo processo já nasce com **três** descritores abertos:

| fd | Nome | Constante | `stdio` equivalente |
|---|---|---|---|
| **0** | entrada padrão | `STDIN_FILENO` | `stdin` |
| **1** | saída padrão | `STDOUT_FILENO` | `stdout` |
| **2** | saída de erro | `STDERR_FILENO` | `stderr` |

O `FILE *` da `stdio` ([[Arquivos em C]]) é só uma **embalagem** em volta de um fd, com um buffer a mais. A regra de numeração: o kernel entrega **sempre o menor número livre**. Medido: o 1º `open` devolveu **3**; depois do `close(3)`, um novo `open` devolveu **3 de novo**.

> 💡 **"Tudo é arquivo":** no Unix, arquivos comuns, terminais, *pipes*, *sockets* e dispositivos são **todos** lidos e escritos com as **mesmas** chamadas (`read`/`write`). É por isso que o mesmo código serve para um arquivo e para uma conexão de rede ([[Pipes e Sockets em C]], [[Dispositivos de IO]]).

---

# 📂 3. `open`, `read`, `write`, `close`, `lseek`: passo a passo

## 3.1 As assinaturas

```c
int     open (const char *caminho, int flags, mode_t permissoes);   // devolve um fd, ou -1
ssize_t read (int fd, void *buf, size_t n);                         // bytes lidos, 0 = fim, -1 = erro
ssize_t write(int fd, const void *buf, size_t n);                   // bytes escritos, ou -1
int     close(int fd);                                              // 0, ou -1
off_t   lseek(int fd, off_t deslocamento, int origem);              // nova posição, ou -1
```

`ssize_t` é um inteiro **com sinal** (para poder valer `-1`). Diferente da `stdio`, aqui **não há buffer**: cada chamada vai direto ao kernel.

## 3.2 As *flags* do `open`

Escolhem o **modo**; combinam-se com `|` ([[Operações com Bits em C]], cada flag é um bit):

| Flag                               | Significado                                                             |
| ---------------------------------- | ----------------------------------------------------------------------- |
| `O_RDONLY` / `O_WRONLY` / `O_RDWR` | só ler / só escrever / ambos (**escolha uma**)                          |
| `O_CREAT`                          | **cria** o arquivo se não existir (exige o 3º argumento, as permissões) |
| `O_TRUNC`                          | **zera** o arquivo se já existir                                        |
| `O_APPEND`                         | cada escrita vai para o **fim**                                         |
| `O_EXCL`                           | com `O_CREAT`: **falha** se já existir (evita sobrescrever)             |

As **permissões** (`0644`) são em octal: dono lê e escreve (`6`), grupo lê (`4`), outros leem (`4`). O valor é ajustado pela *umask* do processo.

## 3.3 Um programa completo, explicado trecho a trecho

**① Escrever direto na tela com `write`:**

```c
const char msg[] = "ola direto do write\n";
ssize_t w = write(1, msg, sizeof msg - 1);   // fd 1 = saída padrão; sizeof - 1 tira o '\0'
```

O `write` **não** conhece strings do C: ele recebe **um endereço e um número de bytes**. Por isso o `- 1`: não queremos gravar o `'\0'` final. Devolveu **20** (os 20 bytes pedidos).

**② Criar e escrever um arquivo:**

```c
int fd = open("teste.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);   // devolveu fd = 3
write(fd, "abcdef\n", 7);                                          // 7 bytes
close(fd);                                                         // devolve o fd ao sistema
```

`O_WRONLY | O_CREAT | O_TRUNC` significa "só escrever, criar se não existir, zerar se existir" (o equivalente do modo `"w"` do `fopen`).

**③ Ler de 4 em 4 bytes, até o fim:**

```c
int fd2 = open("teste.txt", O_RDONLY);
char buf[4]; ssize_t n;
while ((n = read(fd2, buf, sizeof buf)) > 0)
    printf("read leu %zd bytes: '%.*s'\n", n, (int)n, buf);
// último read devolveu 0 (fim do arquivo)
```

O arquivo tem 7 bytes e o buffer, 4. Medido:

```
read leu 4 bytes: 'abcd'
read leu 3 bytes: 'ef\n'
(read devolveu 0 → fim)
```

Três lições:

| Lição | Por quê |
|---|---|
| `read` devolve **quantos bytes leu de verdade**, que pode ser **menos** que o pedido | na 2ª volta só havia 3 bytes; **nunca** assuma que veio tudo |
| `read` devolvendo **0** = **fim do arquivo** (não é erro) | o laço `while (n > 0)` termina nele |
| `read` devolvendo **-1** = **erro** (consulte `errno`) | por isso a condição é `> 0`, e não `!= 0` |

O `%.*s` imprime exatamente `n` caracteres (o buffer **não** tem `'\0'`: `read` não o coloca; a diferença para o `fgets`, [[Strings em C]]).

> ⚠️ O mesmo vale para o `write`: ele pode escrever **menos** do que pedido (em *pipes* e *sockets* é comum). Código robusto **repete** com o que sobrou (`while (restante > 0) { n = write(...); restante -= n; }`).

**④ Mover a posição com `lseek`:**

```c
off_t pos = lseek(fd2, 2, SEEK_SET);   // vai para o byte 2, contando do início
read(fd2, buf, 2);                      // lê 'cd'
```

Mesma ideia do `fseek` ([[Arquivos em C]]), sem buffer: devolveu `2`, e o `read` seguinte trouxe `'cd'`.

**⑤ Erros: `-1` e `errno`:**

```c
int bad = open("nao_existe.txt", O_RDONLY);
// bad = -1, errno = 2 (ENOENT: No such file or directory)

int ex = open("teste.txt", O_WRONLY | O_CREAT | O_EXCL, 0644);
// ex = -1, errno = EEXIST: "File exists"  → O_EXCL protegeu o arquivo
```

Mesma convenção de [[Tratamento de Erros em C]]: retorno `-1` sinaliza falha, e `errno` diz o motivo. Escrever em um fd inválido (`write(99, "x", 1)`) deu `-1` com `errno = 9` (`EBADF`, *Bad file descriptor*).

> ⚠️ **Guarde o `errno` numa variável antes de imprimir.** Em `printf("%zd %s", write(...), strerror(errno))`, a **ordem de avaliação** dos argumentos é **indefinida**: `errno` pode ser lido antes do `write`, mostrando um erro antigo. Foi um erro real que aconteceu num dos testes: apareceu "File exists" para um `EBADF`. Faça `ssize_t r = write(...); int e = errno;` antes.

**⑥ Consultar informações do arquivo com `stat`:**

```c
struct stat st;
stat("teste.txt", &st);       // preenche a struct com os metadados
// st.st_size = 7 (bytes) ; st.st_mode & 0777 = 0644 (permissões)
```

---

# 🔬 4. O que o `printf` faz por baixo (`strace`)

O **`strace`** é a ferramenta que **mostra todas as syscalls** de um programa. É o "raio-X" desta nota:

```
$ strace ./programa
openat(AT_FDCWD, "teste.txt", O_WRONLY|O_CREAT|O_TRUNC, 0644) = 3
read(3, "abcd", 4)     = 4
read(3, "ef\n", 4)     = 3
read(3, "", 4)         = 0
lseek(3, 2, SEEK_SET)  = 2
```

Cada linha é `nome(argumentos) = resultado`. Reconhecemos tudo o que fizemos (o `open` virou `openat`, a versão moderna da mesma chamada). Agora o experimento decisivo: **três `printf`** contra **três `write`**, com a saída redirecionada (como em um *pipe* ou arquivo):

```c
for (int i = 0; i < 3; i++) printf("linha %d\n", i);          // programa A
write(1, "linha 0\n", 8); write(1, "linha 1\n", 8); write(1, "linha 2\n", 8);   // programa B
```

| Programa | Syscalls `write` medidas |
|---|---|
| A: 3 × `printf` | **1** única: `write(1, "linha 0\nlinha 1\nlinha 2\n", 24) = 24` |
| B: 3 × `write` | **3** |

O `printf` **guardou** as três linhas no buffer da `stdio` e as enviou **de uma vez só**, quando o programa terminou. Exatamente o que a seção 1.3 prometia, e a explicação de por que a saída "atrasa" quando não vai para um terminal ([[Entrada e Saída (stdio) em C]]).

---

# 🔀 5. `dup` e `dup2`: redirecionar a saída

O descritor 1 é só um número. O kernel guarda uma **tabela** que liga cada número ao recurso real:

```
Antes:   fd 1 ──► terminal                 Depois de dup2(arq, 1):   fd 1 ──► saida.txt
```

- **`dup(fd)`** cria uma **cópia** do descritor (outro número apontando para o mesmo recurso).
- **`dup2(velho, novo)`** faz o número `novo` **apontar para o mesmo recurso** que `velho` (fechando o que `novo` tinha antes).

É exatamente o que o shell faz com `programa > saida.txt`. Em C, passo a passo:

```c
int salvo = dup(1);                                         // ① guarda o "1" original (o terminal): fd 3
int fd = open("saida.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);   // ② abre o arquivo: fd 4
dup2(fd, 1); close(fd);                                     // ③ agora o fd 1 aponta para o arquivo
printf("esta linha vai para o arquivo\n"); fflush(stdout);  // ④ qualquer saída do programa cai no arquivo
dup2(salvo, 1); close(salvo);                               // ⑤ restaura o fd 1 para o terminal
printf("stdout restaurado\n");                              // ⑥ volta à tela
```

Resultado medido: `saida.txt` ficou com **só** `esta linha vai para o arquivo`, e a última linha apareceu na tela.

> ⚠️ **O `fflush(stdout)` antes de trocar o destino é obrigatório.** Num teste sem ele, o buffer ainda continha linhas antigas, que foram parar no arquivo errado quando finalmente descarregadas. O buffer da `stdio` é **anterior** ao redirecionamento: ele guarda os dados, e não o destino.

Esse mecanismo (`fork` + `dup2` + `exec`) é como o shell monta `ls | sort > saida`, assunto de [[Processos em C]] e [[Pipes e Sockets em C]].

---

# 🗺️ 6. Mapa: da função da `libc` à syscall

| Você usa (`stdio`) | Acaba chamando | Nota |
|---|---|---|
| `fopen` / `fclose` | `open` / `close` | [[Arquivos em C]] |
| `fread` / `fgets` / `scanf` | `read` | [[Entrada e Saída (stdio) em C]] |
| `fwrite` / `printf` / `puts` | `write` | seção 4 |
| `fseek` / `ftell` | `lseek` | |
| `malloc` (blocos grandes) | `mmap` / `brk` | [[Alocação Dinâmica em C]] |
| `exit` | `exit_group` | [[stdlib e Utilitários em C]] |
| `system` | `fork` + `exec` + `wait` | [[Processos em C]] |

---

# 🧯 7. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Não conferir o `-1` de `open` | usar fd inválido: `read`/`write` falham com `EBADF` | `if (fd < 0) { perror("open"); ... }` |
| Esquecer o 3º argumento de `open` com `O_CREAT` | permissões aleatórias | sempre `open(..., O_CREAT, 0644)` |
| Assumir que `read`/`write` transferem tudo | dados faltando em *pipes*/*sockets* | usar o valor devolvido e repetir |
| Tratar o buffer de `read` como string | falta o `'\0'`; lixo no fim | terminar na mão: `buf[n] = '\0'` |
| Não fechar fd (`close`) | **vazamento de fds**: o limite por processo (`ulimit -n`; 20000 no ambiente de teste, 1024 em muitos sistemas) estoura (`EMFILE`) | `close` em todos os caminhos |
| Misturar `printf` e `write` na mesma saída | ordem trocada (buffer × direto) | `fflush(stdout)` antes do `write`, ou escolher uma API |
| Ler `errno` depois de outra chamada | erro errado | guardar `int e = errno;` logo |
| Usar `open` num código que deve rodar no Windows | não compila | usar `fopen` (C padrão) |
| `dup2` sem `fflush` antes | dados no destino errado | `fflush(stdout)` primeiro |

---

# ✅ Resumo do Conceito

- **Chamada de sistema** = pedido ao **kernel** (modo kernel), a **única porta** para recursos privilegiados; em C aparece como função da `libc` (*wrapper*) que executa a instrução `syscall` (no x86-64, `write` = 1, `getpid` = 39)
- Cada syscall é **cara** (troca de modo), por isso a `stdio` usa **buffer**: 3 `printf` viraram **1** `write` de 24 bytes (`strace`); 3 `write` diretos são **3** syscalls
- **Descritor de arquivo** = número inteiro (0 `stdin`, 1 `stdout`, 2 `stderr`); o kernel entrega o **menor livre** (medido: 3, depois 3 de novo); "tudo é arquivo": arquivos, *pipes*, *sockets* e terminais usam as mesmas chamadas
- **`open`** (flags `O_RDONLY`/`O_WRONLY`/`O_RDWR`, `O_CREAT`, `O_TRUNC`, `O_APPEND`, `O_EXCL` + permissões em octal), **`read`**, **`write`**, **`close`**, **`lseek`**
- **`read`**: devolve bytes lidos (**pode ser menos** que o pedido), **`0` = fim**, **`-1` = erro** (`errno`); o buffer **não** vira string sozinho
- Erro = `-1` + **`errno`** (`ENOENT` 2, `EEXIST`, `EBADF` 9); **guarde o `errno` antes** de imprimir
- **`dup2(velho, novo)`** faz o fd `novo` apontar para o recurso do `velho`: é o `>` do shell; dê `fflush` antes de trocar
- **`strace`** mostra as syscalls reais (`nome(args) = resultado`); `stat` consulta tamanho e permissões
- São funções **POSIX** (`unistd.h`, `fcntl.h`), e não do C padrão: portáveis entre Unix, não para Windows

---

# 🔗 Conexões com outras anotações

- [[System Calls]], [[Syscalls para Gerenciamento de Arquivos]] e [[Syscalls Diversas]] — a teoria geral de chamadas de sistema
- [[Hardware de Proteção]] — modo usuário × modo kernel
- [[Entrada e Saída (stdio) em C]] — a camada com buffer construída sobre `read`/`write`
- [[Arquivos em C]] — `fopen`/`fseek` implementados com `open`/`lseek`
- [[Tratamento de Erros em C]] — `-1`, `errno`, `perror` e `strerror`
- [[Operações com Bits em C]] — as *flags* combinadas com `|`
- [[Processos em C]] — `fork` + `dup2` + `exec`: como o shell redireciona
- [[Pipes e Sockets em C]] — `read`/`write` em *pipes* e *sockets*
- [[Dispositivos de IO]] — o que o kernel faz do outro lado
- [[Alocação Dinâmica em C]] — `malloc` e as syscalls `brk`/`mmap`
- [[Interpretador de Comandos Shell]] — o shell também é um programa que usa estas chamadas
- [[Como C Funciona]] — onde a `libc` se encaixa no programa
