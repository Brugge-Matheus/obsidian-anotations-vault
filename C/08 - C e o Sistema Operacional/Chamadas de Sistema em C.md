---
tags:
  - c
  - c/sistema-operacional
  - c/syscalls
source: "Linux man-pages (open, read, write, close, lseek, dup2, stat, syscall, strace); POSIX.1-2017; experimentos com gcc 13.3, glibc e strace em Linux x86-64"
---
# Chamadas de Sistema em C

📚 **Referência:** páginas `man 2` do Linux, POSIX.1-2017 e experimentos reais com `gcc` 13.3, glibc e `strace` em Linux x86-64 | Anterior: [[Tratamento de Erros em C]] | Próxima: [[Processos em C]] | A teoria geral está em [[System Calls]] e [[Syscalls para Gerenciamento de Arquivos]]

> 🧭 **Como ler esta nota:** `printf` e `fopen` são funções da biblioteca C. Por baixo, elas pedem o trabalho ao sistema operacional por meio de **chamadas de sistema**, o assunto daqui. As seções 1 e 2 dão as ideias, a 3 mostra as funções uma a uma, a 4 trata erros, a 5 compara com o `printf` e a 6 redireciona a saída. Cada exemplo é um programa completo: salve como `teste.c` e rode com `gcc -Wall teste.c -o teste && ./teste`.

---

# 🚪 1. O que é uma chamada de sistema

Um programa comum **não pode** mexer no disco, na tela ou na rede. Só o **kernel**, o núcleo do sistema operacional, tem essa permissão ([[Hardware de Proteção]]).

> 💡 **Chamada de sistema (*syscall*):** um pedido do programa ao kernel para que ele faça algo que o programa não pode fazer sozinho.

O kernel é o **caixa do banco**, o único com acesso ao cofre. Você entrega o pedido no balcão, ele executa e devolve o resultado.

```
seu programa      write(1, "oi", 2)
      │
      ▼           ─── entra no kernel ───
kernel            copia os 2 bytes e os envia ao terminal
      │
      ▼           ─── volta ao programa ───
seu programa      recebe 2 (bytes escritos), ou -1 se deu erro
```

**Toda syscall é entrada e saída (IO)?** Não. `read` e `write` são, mas `getpid` (perguntar o próprio PID) e `fork` (criar processo) não envolvem arquivo nenhum.

**São caras?** A ida e volta ao kernel custa bem mais que uma instrução comum, e o disco custa muito mais que isso. Medido no ambiente de teste:

| Operação | Tempo aproximado |
|---|---|
| ler da memória já em cache | 2 ns |
| uma syscall simples (`getpid`) | 80 ns |
| `write` de 1 byte num arquivo (fica na memória do kernel) | 225 ns |
| `write` + `fsync` (obriga a gravar no disco) | 70 000 ns |

Por isso vale a pena fazer **poucas** chamadas com **muitos** bytes cada (seções 3.3 e 5).

---

# 🔢 2. O descritor de arquivo

> 💡 **Descritor de arquivo (*file descriptor*, *fd*):** um número inteiro que o kernel devolve quando você abre algo. Dali em diante, você se refere àquele arquivo **pelo número**.

É a ficha do guarda-volumes: você entrega o casaco e recebe um número; para mexer nele, mostra o número.

Todo processo já começa com três:

| fd | Nome | Na `stdio` | Normalmente ligado a |
|---|---|---|---|
| **0** | entrada padrão | `stdin` | teclado |
| **1** | saída padrão | `stdout` | tela |
| **2** | saída de erro | `stderr` | tela |

- O kernel entrega sempre o **menor número livre**, por isso o primeiro arquivo aberto costuma ser o **3**.
- O 1 e o 2 vão os dois para a tela, mas são separados para o shell poder desviar um só: `./teste > saida.txt` desvia o 1, e `./teste 2> erros.txt` desvia o 2.
- Há um **limite** de descritores abertos **ao mesmo tempo** (`ulimit -n`; 1024 em muitos sistemas). O limite não é de chamadas: dá para fazer milhões de `read` no mesmo fd.
- Terminais, *pipes* e conexões de rede também são descritores, e usam o mesmo `read` e `write` ([[Pipes e Sockets em C]]).

---

# 📂 3. As cinco funções básicas

| Função | O que faz | Sintaxe | Retorna |
|---|---|---|---|
| **`open`** | abre um arquivo | `int fd = open("a.txt", O_RDONLY);` | o fd, ou `-1` |
| **`read`** | copia do arquivo para a memória | `ssize_t n = read(fd, buf, 100);` | bytes lidos, `0` = fim, `-1` = erro |
| **`write`** | copia da memória para o arquivo | `ssize_t n = write(fd, buf, 100);` | bytes escritos, ou `-1` |
| **`lseek`** | muda a posição no arquivo | `off_t p = lseek(fd, 0, SEEK_SET);` | a nova posição, ou `-1` |
| **`close`** | fecha e libera o número | `close(fd);` | `0`, ou `-1` |

`open` vem de `<fcntl.h>`; as outras, de `<unistd.h>`. `ssize_t` e `off_t` são inteiros **com sinal**, para poderem valer `-1`. São funções do **POSIX** (Linux, macOS), não do C padrão: no Windows os nomes são outros ([[API do Windows]]).

## 3.1 `open`: abrir

```c
int fd = open("a.txt", O_RDONLY);                              // só ler
int fd = open("a.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);    // escrever do zero
```

O segundo argumento são as ***flags***, que dizem **como** abrir. Escolha uma das três primeiras e some as outras com `|` ([[Operações com Bits em C]]):

| Flag | Significa |
|---|---|
| `O_RDONLY`, `O_WRONLY`, `O_RDWR` | só ler, só escrever, ler e escrever |
| `O_CREAT` | cria o arquivo se ele não existir |
| `O_TRUNC` | apaga o conteúdo se ele já existir |
| `O_APPEND` | toda escrita vai para o fim |
| `O_EXCL` | com `O_CREAT`: falha se o arquivo já existir |

O terceiro argumento só é usado (e aí é **obrigatório**) com `O_CREAT`: são as permissões do arquivo novo. `0644` = o dono lê e escreve, os demais só leem.

Comparando com o `fopen` ([[Arquivos em C]]):

| `fopen` | `open` |
|---|---|
| `"r"` | `O_RDONLY` |
| `"w"` | `O_WRONLY \| O_CREAT \| O_TRUNC` |
| `"a"` | `O_WRONLY \| O_CREAT \| O_APPEND` |

## 3.2 `write`: escrever

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main(void) {
    int fd = open("notas.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);   // ①
    if (fd == -1) { perror("open"); return 1; }

    ssize_t n = write(fd, "abcdef\n", 7);                             // ②
    printf("fd=%d, escreveu %zd bytes\n", fd, n);

    close(fd);                                                        // ③
    return 0;
}
```

- **①** Abre para escrita, criando ou zerando o arquivo.
- **②** Escreve 7 bytes: seis letras e o `\n`.
- **③** Fecha. O número 3 volta a ficar livre.

```
fd=3, escreveu 7 bytes
```

**Por que o `write` recebe um endereço, e não o valor?** Porque ele escreve um **bloco** de bytes de qualquer tamanho. O endereço diz onde o bloco começa, e o terceiro argumento, quantos bytes pegar. Um texto já é um endereço; para uma variável comum, use `&`: `write(fd, &x, sizeof x)` ([[Ponteiros em C]]).

> ⚠️ O `write` pode escrever **menos** do que você pediu, o que é comum em *pipes* e rede. Programas robustos conferem o retorno e repetem com o que faltou.

## 3.3 `read`: ler

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main(void) {
    int fd = open("notas.txt", O_RDONLY);
    if (fd == -1) { perror("open"); return 1; }

    char buf[4];
    ssize_t n;
    while ((n = read(fd, buf, sizeof buf)) > 0) {      // ①
        printf("li %zd bytes: ", n);
        fflush(stdout);
        write(1, buf, n);                              // ②
        write(1, "\n", 1);
    }
    printf("read devolveu %zd: fim do arquivo\n", n);  // ③

    close(fd);
    return 0;
}
```

- **①** `read` devolve quantos bytes trouxe. O laço continua enquanto vier algo.
- **②** Usa **só os `n` bytes** que chegaram, não o buffer inteiro.
- **③** `0` significa que o arquivo acabou. Não é erro.

```
li 4 bytes: abcd
li 3 bytes: ef

read devolveu 0: fim do arquivo
```

O arquivo tem 7 bytes. Na segunda volta só restavam 3 (`e`, `f` e o `\n`, que pulou a linha).

O `read` **não** coloca `'\0'` no fim. Para usar o buffer como string, reserve um byte a mais e faça `buf[n] = '\0'` ([[Strings em C]]).

**Por que ler em pedaços?** Porque o arquivo pode não caber na memória, e em *pipes* e rede nem se sabe o tamanho. O buffer de 4 é só didático, para o laço dar mais de uma volta. Num programa real, use de 4 KiB a 64 KiB:

| Buffer | Chamadas para ler 1 MiB |
|---|---|
| 4 bytes | 262 144 |
| 4 KiB | 256 |
| 64 KiB | 16 |

## 3.4 `lseek`: mudar de posição

Um arquivo aberto tem uma **posição atual**, como um **marcador de página**. Cada `read` e `write` começa nela e a faz avançar. O `lseek` move o marcador **sem ler nem escrever**.

| Origem | Conta a partir | Sintaxe | Vai para |
|---|---|---|---|
| **`SEEK_SET`** | do início | `lseek(fd, 10, SEEK_SET);` | o byte 10 |
| **`SEEK_CUR`** | de onde está | `lseek(fd, 5, SEEK_CUR);` | 5 bytes adiante |
| **`SEEK_END`** | do fim | `lseek(fd, -3, SEEK_END);` | 3 bytes antes do fim |

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main(void) {
    int fd = open("digitos.txt", O_RDWR | O_CREAT | O_TRUNC, 0644);
    if (fd == -1) { perror("open"); return 1; }
    write(fd, "0123456789", 10);

    char buf[4] = {0};                              // 3 letras + '\0'

    off_t tamanho = lseek(fd, 0, SEEK_END);         // ① vai ao fim: a posição é o tamanho
    printf("tamanho: %ld\n", (long)tamanho);

    lseek(fd, 0, SEEK_SET);                         // ② volta ao início
    read(fd, buf, 3);
    printf("do inicio: %s\n", buf);

    printf("posicao agora: %ld\n", (long)lseek(fd, 0, SEEK_CUR));   // ③ só pergunta

    lseek(fd, -3, SEEK_END);                        // ④ 3 bytes antes do fim
    read(fd, buf, 3);
    printf("do final: %s\n", buf);

    close(fd);
    return 0;
}
```

- **①** Ir ao fim e ver a posição é um jeito de descobrir o **tamanho**.
- **②** Volta ao início, porque a posição estava no fim.
- **③** Deslocamento `0` a partir de onde está: não move, só **informa**. Deu 3, porque acabamos de ler 3 bytes.
- **④** O deslocamento negativo anda para trás.

```
tamanho: 10
do inicio: 012
posicao agora: 3
do final: 789
```

**O uso mais importante: ir direto a um registro.** Se todos têm o mesmo tamanho, o registro `i` começa no byte `i * tamanho`. Não é preciso ler os anteriores:

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

#define TAM 5                                       // cada registro ocupa 5 bytes

int main(void) {
    int fd = open("nomes.dat", O_RDWR | O_CREAT | O_TRUNC, 0644);
    if (fd == -1) { perror("open"); return 1; }
    write(fd, "Ana  BrunoCarlaDavi ", 4 * TAM);     // 4 registros

    char nome[TAM + 1] = {0};
    lseek(fd, 2 * TAM, SEEK_SET);                   // ① pula para o registro 2
    read(fd, nome, TAM);
    printf("registro 2: %s\n", nome);

    lseek(fd, 1 * TAM, SEEK_SET);                   // ② volta ao registro 1
    write(fd, "BRUNO", TAM);                        //    e escreve por cima

    close(fd);
    return 0;
}
```

- **①** O registro 2 começa no byte 10. A leitura trouxe `Carla` sem passar por Ana e Bruno.
- **②** Escreve **por cima** de 5 bytes. O resto do arquivo não muda.

```
registro 2: Carla
```

O arquivo ficou `Ana  BRUNOCarlaDavi `. É assim, em essência, que um banco de dados altera uma linha sem regravar tudo.

Limites do `lseek`:

- Em *pipes* e *sockets* ele falha (`ESPIPE`), porque ali os dados só andam para a frente.
- Com `O_APPEND`, a escrita vai para o fim mesmo depois de um `lseek`.

## 3.5 `stat`: informações sobre o arquivo

`stat` vem de `<sys/stat.h>` e preenche uma struct ([[Structs em C]]) com os dados do arquivo, sem precisar abri-lo. Retorna `0`, ou `-1` em erro.

```c
#include <stdio.h>
#include <sys/stat.h>

int main(void) {
    struct stat st;
    if (stat("notas.txt", &st) == -1) { perror("stat"); return 1; }
    printf("tamanho: %ld bytes\n", (long)st.st_size);
    printf("permissoes: %o\n", st.st_mode & 0777);
    return 0;
}
```

```
tamanho: 7 bytes
permissoes: 644
```

---

# ❌ 4. Erros: `-1` e `errno`

Todas seguem a mesma regra: em caso de erro devolvem **`-1`** e guardam o motivo em **`errno`** ([[Tratamento de Erros em C]]).

```c
#include <stdio.h>
#include <string.h>
#include <errno.h>
#include <fcntl.h>
#include <unistd.h>

int main(void) {
    int fd = open("nao_existe.txt", O_RDONLY);
    if (fd == -1) printf("open:  errno=%d (%s)\n", errno, strerror(errno));

    if (write(99, "x", 1) == -1)                    // 99 nunca foi aberto
        printf("write: errno=%d (%s)\n", errno, strerror(errno));
    return 0;
}
```

```
open:  errno=2 (No such file or directory)
write: errno=9 (Bad file descriptor)
```

| `errno` | Significa |
|---|---|
| `ENOENT` (2) | o arquivo não existe |
| `EBADF` (9) | descritor inválido ou já fechado |
| `EACCES` (13) | sem permissão |
| `EEXIST` (17) | já existe (com `O_EXCL`) |
| `EMFILE` (24) | muitos descritores abertos |

Leia o `errno` **logo** após a falha: qualquer outra chamada pode mudá-lo. Quando só quer mostrar a mensagem, `perror("open")` resolve.

---

# 🔬 5. O que o `printf` faz por baixo

O **`strace`** mostra as syscalls que um programa faz. Com ele dá para comparar três `printf` e três `write`:

```c
#include <stdio.h>

int main(void) {
    printf("linha 0\n");
    printf("linha 1\n");
    printf("linha 2\n");
    return 0;
}
```

```c
#include <unistd.h>

int main(void) {
    write(1, "linha 0\n", 8);
    write(1, "linha 1\n", 8);
    write(1, "linha 2\n", 8);
    return 0;
}
```

Com a saída desviada (`strace -e trace=write ./teste > /dev/null`):

```
três printf:   write(1, "linha 0\nlinha 1\nlinha 2\n", 24) = 24

três write:    write(1, "linha 0\n", 8) = 8
               write(1, "linha 1\n", 8) = 8
               write(1, "linha 2\n", 8) = 8
```

O `printf` juntou tudo num **buffer** e fez **uma** chamada só ([[Entrada e Saída (stdio) em C]]). No terminal seriam três, porque lá o buffer é enviado a cada `\n`.

| Você chama | Por baixo |
|---|---|
| `fopen`, `fclose` | `open`, `close` |
| `fgets`, `fread`, `scanf` | `read` |
| `printf`, `puts`, `fwrite` | `write` |
| `fseek`, `rewind` | `lseek` |
| `system` | `fork` + `exec` + `wait` ([[Processos em C]]) |

**Qual usar?** Para arquivos comuns, a `stdio`: é portátil e já tem buffer. Use as chamadas diretas com *pipes*, *sockets* e redirecionamento, ou dentro de um tratador de sinal ([[Sinais em C]]).

---

# 🔀 6. `dup` e `dup2`: redirecionar

| Função | O que faz | Sintaxe | Retorna |
|---|---|---|---|
| **`dup`** | cria outro número para o mesmo arquivo | `int copia = dup(fd);` | o novo fd, ou `-1` |
| **`dup2`** | faz o número `novo` apontar para o arquivo de `fd` | `dup2(fd, novo);` | `novo`, ou `-1` |

O `printf` escreve sempre no fd 1. Se o **1** passar a apontar para um arquivo, a saída muda de lugar sem que o `printf` saiba:

```
antes:                  fd 1 ──► terminal
dup2(fd, 1):            fd 1 ──► saida.txt
```

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main(void) {
    int fd = open("saida.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);   // ① fd = 3
    if (fd == -1) { perror("open"); return 1; }

    int tela = dup(1);                        // ② guarda uma cópia do terminal
    dup2(fd, 1);                              // ③ o 1 passa a ser o arquivo
    close(fd);

    printf("vai para o arquivo\n");
    fflush(stdout);                           // ④ entrega antes de trocar de novo

    dup2(tela, 1);                            // ⑤ o 1 volta a ser o terminal
    close(tela);
    printf("vai para a tela\n");
    return 0;
}
```

- **①** Abre o arquivo de destino.
- **②** Guarda o terminal em outro número, para poder voltar.
- **③** O 1 passa a ser o arquivo. O `fd` original já pode ser fechado.
- **④** Sem este `fflush`, o texto ainda estaria no buffer e acabaria indo para a tela.
- **⑤** Desfaz a troca.

Na tela apareceu só `vai para a tela`; a outra linha está em `saida.txt`. O shell usa isso para fazer `ls > saida.txt` ([[Processos em C]]).

---

# 🧯 7. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Não conferir o `-1` do `open` | as chamadas seguintes falham com `EBADF` | `if (fd == -1) { perror("open"); ... }` |
| `O_CREAT` sem o terceiro argumento | permissões aleatórias | `open(..., O_CREAT, 0644)` |
| Supor que `read` trouxe tudo | dados faltando ou lixo | usar o `n` devolvido, num laço |
| Usar o buffer do `read` como string | falta o `'\0'` | `buf[n] = '\0'` |
| Buffer minúsculo em programa real | chamadas demais, lento | 4 KiB ou mais |
| Esquecer o `close` | os descritores se esgotam (`EMFILE`) | fechar em todos os caminhos |
| Misturar `printf` e `write` | a ordem sai trocada | `fflush(stdout)` antes do `write` |
| Ler o `errno` tarde | mostra outro erro | ler logo após a falha |

---

# ✅ Resumo do Conceito

- **Syscall** = pedido ao kernel; nem toda syscall é IO, mas toda ida ao kernel custa tempo: prefira poucas chamadas com muitos bytes
- **Descritor** = número que representa algo aberto; `0` entrada, `1` saída, `2` erros; o próximo é o menor livre
- **`open`** devolve o fd; as *flags* dizem como abrir; com `O_CREAT`, passe as permissões
- **`write`** e **`read`** recebem um endereço e uma quantidade, e devolvem quantos bytes transferiram (pode ser menos)
- **`read`**: positivo = bytes lidos, `0` = fim, `-1` = erro; não põe `'\0'`
- **`lseek`** move a posição sem ler: descobre o tamanho, volta ao início, pula para o registro `i * tamanho`
- Erro é sempre **`-1`** + **`errno`**
- O **`printf`** junta o texto num buffer e chama `write` poucas vezes
- **`dup2(fd, 1)`** redireciona a saída: é o `>` do shell

---

# 🔗 Conexões com outras anotações

- [[System Calls]], [[Syscalls para Gerenciamento de Arquivos]] e [[Syscalls Diversas]] — a teoria geral
- [[Hardware de Proteção]] — por que o programa não acessa o hardware direto
- [[Entrada e Saída (stdio) em C]] e [[Arquivos em C]] — a camada com buffer, construída sobre estas chamadas
- [[Tratamento de Erros em C]] — `errno`, `perror` e `strerror`
- [[Operações com Bits em C]] — as *flags* combinadas com `|`
- [[Processos em C]] — `dup2` junto de `fork` e `exec`
- [[Pipes e Sockets em C]] — `read` e `write` entre processos e na rede
- [[Dispositivos de IO]] — o que acontece do outro lado
- [[Interpretador de Comandos Shell]] — quem usa tudo isto o tempo todo
- [[Como C Funciona]] — onde a biblioteca C se encaixa
