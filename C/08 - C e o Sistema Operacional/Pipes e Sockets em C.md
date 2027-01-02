---
tags:
  - c
  - c/sistema-operacional
  - c/ipc
  - c/redes
source: "POSIX.1-2017 (pipe, mkfifo, socket, bind, listen, accept, connect, send, recv); páginas man pipe(2), pipe(7), socket(2), tcp(7); experimentos com gcc 13.3 e glibc em Linux x86-64"
---
# Pipes e Sockets em C

📚 **Referência:** `man 2 pipe`, `man 7 pipe`, `man 2 socket`, `man 7 tcp`, POSIX.1-2017 e experimentos reais com `gcc` 13.3 em Linux x86-64 | Anterior: [[Sinais em C]] | Próxima: *C por Dentro* (módulo 09) | Teoria de redes em [[TCP-IP]] e [[Fundamentos do Modelo OSI]]

> 🧭 **Como ler esta nota:** processos não enxergam a memória uns dos outros ([[Processos em C]]). Para trocar dados, usam um canal. A seção 1 explica o que são e compara os dois. O ***pipe*** está nas seções 2 e 3. O ***socket*** está na 4 (tipos e funções), na 5 (pela rede) e na 6 (dentro da mesma máquina). Os dois são descritores de arquivo, como em [[Chamadas de Sistema em C]]. Cada exemplo é um programa completo: salve como `teste.c` e rode com `gcc -Wall teste.c -o teste && ./teste`.

---

# 🗣️ 1. O que são e qual a diferença

Dois processos não podem ler a memória um do outro. Quando precisam trocar dados, pedem ao kernel um **canal**: um escreve, o kernel guarda, o outro lê. Isso se chama **comunicação entre processos**, ou **IPC** ([[Race Condition]], seção 2.4).

> 💡 ***Pipe*:** um canal de **mão única**. O que um processo escreve numa ponta, outro lê na outra.

> 💡 ***Socket*:** um canal de **mão dupla**. Os dois lados enviam e recebem, e podem estar na mesma máquina ou em máquinas diferentes.

O pipe é um **cano de água**: ela só corre para um lado. O socket é um **telefone**: os dois falam e escutam.

| | Pipe | Socket |
|---|---|---|
| **Direção** | uma só | as duas |
| **Alcance** | mesma máquina | mesma máquina **ou** rede |
| **Quem participa** | em geral, um escreve e outro lê | um servidor atende vários clientes, cada um no seu canal |
| **Para criar** | uma chamada | várias (`socket`, `bind`, `listen`...) |
| **Depois de criado** | `read` e `write` | `read` e `write`, ou `recv` e `send` |

## Os tipos

| Tipo | Liga | Sintaxe para criar | Exemplo de uso real |
|---|---|---|---|
| **Pipe anônimo** | pai e filho, ou irmãos | `pipe(fd);` | o `\|` do shell |
| **FIFO** (pipe com nome) | processos quaisquer da máquina | `mkfifo("/tmp/fila", 0644);` | um script que alimenta outro |
| **Socket Unix** | processos quaisquer da máquina | `socket(AF_UNIX, SOCK_STREAM, 0);` | Nginx com PHP-FPM, Docker, PostgreSQL local |
| **Socket de rede, TCP** | máquinas quaisquer | `socket(AF_INET, SOCK_STREAM, 0);` | sites, bancos de dados, SSH |
| **Socket de rede, UDP** | máquinas quaisquer | `socket(AF_INET, SOCK_DGRAM, 0);` | DNS, chamadas de vídeo, jogos |

Ou seja, **nem todo socket é de rede**: o socket Unix funciona só dentro da máquina.

## Qual usar?

| Você quer | Use |
|---|---|
| passar dados do pai para o filho, ou ler a saída de um comando | **pipe** |
| pai e filho conversando nos dois sentidos | dois pipes, ou `socketpair` (seção 6.2) |
| programas **independentes** na mesma máquina | **socket Unix** |
| programas em máquinas diferentes | **socket TCP** |
| rede, com pressa e tolerando perdas | **socket UDP** |

**E a velocidade?** Medimos uma mensagem de 1 byte indo e voltando entre dois processos da mesma máquina:

| Canal | Ida e volta |
|---|---|
| dois pipes | 23 µs |
| socket Unix | 24 µs |
| socket TCP em `127.0.0.1` | 29 µs |

Pipe e socket Unix empatam. O TCP demora mais porque os dados passam por todo o código de rede, mesmo sem sair da máquina.

Existem outras formas de IPC, como a memória compartilhada ([[Páginas Compartilhadas]]) e os sinais, que avisam mas não levam dados ([[Sinais em C]]).

---

# 🪈 2. `pipe`: um cano entre processos

> 💡 ***Pipe*:** um cano dentro do kernel. O que entra por uma ponta sai pela outra, na mesma ordem.

| Função | O que faz | Sintaxe | Retorna |
|---|---|---|---|
| **`pipe`** | cria o cano e preenche dois descritores | `int fd[2]; pipe(fd);` | `0`, ou `-1` |

```
 write(fd[1], ...) ──►  ═══════ cano ═══════  ──► read(fd[0], ...)
```

Para lembrar: `fd[0]` é a **leitura** (como o 0 da entrada padrão) e `fd[1]` é a **escrita** (como o 1 da saída padrão).

## 2.1 O pai escreve, o filho lê

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    int fd[2];
    if (pipe(fd) == -1) { perror("pipe"); return 1; }   // ① antes do fork

    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return 1; }

    if (pid == 0) {                                     // FILHO: lê
        close(fd[1]);                                   // ② não vai escrever
        char buf[64];
        ssize_t n;
        while ((n = read(fd[0], buf, sizeof buf)) > 0)  // ③ até o fim
            printf("[filho] recebi: %.*s\n", (int)n, buf);
        printf("[filho] read devolveu %zd: fim\n", n);
        fflush(stdout);
        _exit(0);
    }

    close(fd[0]);                                       // PAI: ② não vai ler
    write(fd[1], "ola, filho", 10);
    close(fd[1]);                                       // ④ avisa que acabou
    waitpid(pid, NULL, 0);
    return 0;
}
```

- **①** O pipe é criado **antes** do `fork`. Só assim o filho herda os descritores e os dois usam o mesmo cano.
- **②** Cada um fecha a ponta que não vai usar.
- **③** O `read` espera enquanto o cano está vazio, e devolve `0` quando não há mais ninguém para escrever.
- **④** Fechar a escrita é o jeito de dizer "acabou".

```
[filho] recebi: ola, filho
[filho] read devolveu 0: fim
```

(`%.*s` imprime exatamente `n` letras. É necessário porque o `read` não coloca `'\0'`.)

> ⚠️ **Por que fechar é obrigatório?** O `read` só devolve `0` quando **todas** as cópias da ponta de escrita foram fechadas. Se o filho não fechar a dele, espera para sempre por alguém que é ele mesmo.

## 2.2 O pipe não separa mensagens

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    int fd[2];
    if (pipe(fd) == -1) { perror("pipe"); return 1; }

    write(fd[1], "ola ", 4);                  // três escritas...
    write(fd[1], "tudo ", 5);
    write(fd[1], "bem?", 4);
    close(fd[1]);

    char buf[8];
    ssize_t n;
    while ((n = read(fd[0], buf, sizeof buf)) > 0)      // ...lidas de 8 em 8
        printf("li %zd bytes: '%.*s'\n", n, (int)n, buf);
    return 0;
}
```

```
li 8 bytes: 'ola tudo'
li 5 bytes: ' bem?'
```

Foram três escritas e duas leituras. O pipe é um **fluxo de bytes**: não guarda onde cada `write` terminou. Se isso importa, marque você mesmo, por exemplo com um `\n` no fim de cada mensagem.

## 2.3 Cheio, vazio e sem leitor

| Situação | O que acontece |
|---|---|
| ler de um pipe vazio | o `read` espera |
| escrever num pipe cheio (64 KiB no Linux) | o `write` espera alguém ler |
| ler sem ninguém para escrever | `read` devolve `0` |
| escrever sem ninguém para ler | o programa morre com `SIGPIPE` ([[Sinais em C]]) |

---

# 🔗 3. Ligar programas: o `|` do shell

## 3.1 Capturar a saída de um programa

Junta três peças: `pipe`, `dup2` ([[Chamadas de Sistema em C]]) e `exec` ([[Processos em C]]).

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    int fd[2];
    if (pipe(fd) == -1) { perror("pipe"); return 1; }

    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return 1; }

    if (pid == 0) {
        dup2(fd[1], 1);                       // ① a saída padrão vira o pipe
        close(fd[0]);                         // ② as pontas originais não servem mais
        close(fd[1]);
        execlp("ls", "ls", "-1", "pasta", (char *)NULL);   // ③ escreve no 1
        perror("ls");
        _exit(127);
    }

    close(fd[1]);                             // ④ o pai só lê
    char buf[256];
    ssize_t n;
    while ((n = read(fd[0], buf, sizeof buf)) > 0)
        printf("capturei %zd bytes:\n%.*s", n, (int)n, buf);
    close(fd[0]);
    waitpid(pid, NULL, 0);
    return 0;
}
```

- **①** O descritor 1 do filho passa a ser a entrada do cano.
- **②** Como o 1 já aponta para o pipe, os originais podem ser fechados.
- **③** O `ls` escreve no 1, como sempre, e o texto cai no cano.
- **④** O pai fecha a escrita, senão o `read` nunca devolveria `0`.

```
capturei 12 bytes:
a.txt
b.txt
```

## 3.2 `ls | wc -l`

Agora são **dois** filhos. A saída do primeiro é a entrada do segundo:

```
ls  ── escreve no 1 ──►  ═══ cano ═══  ── lê do 0 ──►  wc -l
```

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    int fd[2];
    if (pipe(fd) == -1) { perror("pipe"); return 1; }

    pid_t a = fork();
    if (a == 0) {                             // 1º filho: o "ls"
        dup2(fd[1], 1);                       // a SAÍDA dele é o pipe
        close(fd[0]);
        close(fd[1]);
        execlp("ls", "ls", "-1", "pasta", (char *)NULL);
        _exit(127);
    }

    pid_t b = fork();
    if (b == 0) {                             // 2º filho: o "wc"
        dup2(fd[0], 0);                       // a ENTRADA dele é o pipe
        close(fd[0]);
        close(fd[1]);
        execlp("wc", "wc", "-l", (char *)NULL);
        _exit(127);
    }

    close(fd[0]);                             // o pai não usa o pipe
    close(fd[1]);
    waitpid(a, NULL, 0);
    waitpid(b, NULL, 0);
    return 0;
}
```

```
2
```

O `wc -l` contou as 2 linhas que o `ls` escreveu. Repare que o **pai** também fecha as duas pontas. Se deixasse a de escrita aberta, o `wc` nunca saberia que acabou.

## 3.3 `popen`: o atalho

| Função | O que faz | Sintaxe | Retorna |
|---|---|---|---|
| **`popen`** | roda um comando e abre um cano com ele | `FILE *p = popen("ls", "r");` | um `FILE *`, ou `NULL` |
| **`pclose`** | fecha e espera o comando terminar | `pclose(p);` | como o comando terminou, ou `-1` |

```c
#include <stdio.h>

int main(void) {
    FILE *p = popen("ls -1 pasta", "r");      // "r": vou ler a saída do comando
    if (p == NULL) { perror("popen"); return 1; }

    char linha[128];
    while (fgets(linha, sizeof linha, p) != NULL)
        printf("li: %s", linha);

    pclose(p);                                // espera o comando terminar
    return 0;
}
```

```
li: a.txt
li: b.txt
```

O comando passa por um shell. Nunca monte o texto com algo digitado pelo usuário ([[stdlib e Utilitários em C]]).

## 3.4 FIFO: um pipe com nome

O pipe comum precisa ser herdado pelo `fork`. O **FIFO** aparece como um arquivo, e qualquer processo pode abri-lo. No terminal:

```
$ mkfifo fila
$ echo "via fifo" > fila &        ← um processo escreve
$ cat fila                        ← outro lê
via fifo
```

Em C, crie com `mkfifo("fila", 0644)` (de `<sys/stat.h>`) e use `open`, `read` e `write` normalmente.

---

# 🔌 4. Sockets: tipos e funções

> 💡 ***Socket*:** uma ponta de um canal de mão dupla. Para o programa, é um descritor de arquivo como outro qualquer ([[Socket]]).

## 4.1 Os tipos: as duas escolhas ao criar

Ao chamar `socket(família, tipo, 0)`, você responde a duas perguntas.

**1. Onde está o outro lado?** É a **família**, que define também o formato do endereço:

| Família | Alcance | O endereço é | Struct |
|---|---|---|---|
| **`AF_INET`** | rede, IPv4 | IP + porta: `127.0.0.1` e `8080` | `struct sockaddr_in` |
| **`AF_INET6`** | rede, IPv6 | IP + porta: `::1` e `8080` | `struct sockaddr_in6` |
| **`AF_UNIX`** | só a mesma máquina | um caminho: `/tmp/conversa.sock` | `struct sockaddr_un` |

**2. Como os dados viajam?** É o **tipo**:

| Tipo | Na rede é | Como funciona | Parece com |
|---|---|---|---|
| **`SOCK_STREAM`** | TCP | precisa conectar antes; tudo chega, e em ordem | uma ligação telefônica |
| **`SOCK_DGRAM`** | UDP | sem conexão; cada mensagem vai sozinha e pode se perder ou trocar de ordem | cartas no correio |

O terceiro argumento, `0`, significa "o protocolo normal para essa combinação". Os detalhes de TCP e UDP estão em [[Camada de Transporte - 4]].

## 4.2 As funções

Quem espera ligações é o **servidor**; quem liga é o **cliente** ([[Redes Ponto a Ponto e Cliente Servidor]]).

| Função | Quem usa | O que faz | Sintaxe | Retorna |
|---|---|---|---|---|
| **`socket`** | os dois | cria o telefone | `int s = socket(AF_INET, SOCK_STREAM, 0);` | um fd, ou `-1` |
| **`bind`** | servidor | escolhe o número (IP e porta) | `bind(s, (struct sockaddr *)&end, sizeof end);` | `0`, ou `-1` |
| **`listen`** | servidor | passa a aceitar ligações | `listen(s, 5);` | `0`, ou `-1` |
| **`accept`** | servidor | espera e atende uma | `int c = accept(s, NULL, NULL);` | um **novo** fd, ou `-1` |
| **`connect`** | cliente | faz a ligação | `connect(s, (struct sockaddr *)&end, sizeof end);` | `0`, ou `-1` |
| **`send`** | os dois | envia bytes | `send(s, buf, n, 0);` | bytes enviados, ou `-1` |
| **`recv`** | os dois | recebe bytes | `recv(s, buf, sizeof buf, 0);` | bytes recebidos, `0` = o outro fechou, `-1` = erro |

Essas são as de um socket com conexão (`SOCK_STREAM`), e valem tanto para a rede quanto para o socket Unix. `send` e `recv` são `write` e `read` com um argumento a mais, para opções (`0` = nenhuma).

## 4.3 O endereço de rede

Na rede, um endereço é **IP + porta** ([[Protocolos e Portas de Comunicação]]). O IP diz qual máquina, e a porta, qual programa dentro dela. `127.0.0.1` é sempre a **própria máquina**, ótimo para testar.

Em C ele fica numa struct ([[Structs em C]]) com três campos:

```c
struct sockaddr_in end = {0};
end.sin_family = AF_INET;                        // IPv4
end.sin_port = htons(8080);                      // porta
inet_pton(AF_INET, "127.0.0.1", &end.sin_addr);  // IP, a partir do texto
```

**O que é `htons`?** A rede guarda os números com os bytes na ordem inversa à do seu processador (*endianness*: [[Unions em C]]). O `htons` faz a troca. Sem ele, a porta `8080` seria entendida como `36895`.

| Função | Para | Sintaxe |
|---|---|---|
| `htons` | números de 16 bits (porta) | `htons(8080)` |
| `htonl` | números de 32 bits (IP) | `htonl(INADDR_LOOPBACK)` |
| `inet_pton` | IP em texto | `inet_pton(AF_INET, "127.0.0.1", &end.sin_addr)` |

---

# 🖥️ 5. Pela rede: um servidor e um cliente TCP

São **dois programas**. O cliente envia um texto, e o servidor devolve em maiúsculas.

```
SERVIDOR                                   CLIENTE
socket                                     socket
bind     (porta 8080)
listen
accept   ◄────────── liga ──────────────   connect
recv     ◄────── "ola servidor" ────────   send
send     ─────── "OLA SERVIDOR" ───────►   recv
close                                      close
```

## 5.1 `servidor.c`

```c
#include <stdio.h>
#include <ctype.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

int main(void) {
    int ouvinte = socket(AF_INET, SOCK_STREAM, 0);               // ①
    if (ouvinte == -1) { perror("socket"); return 1; }

    int sim = 1;                                                 // ②
    setsockopt(ouvinte, SOL_SOCKET, SO_REUSEADDR, &sim, sizeof sim);

    struct sockaddr_in end = {0};                                // ③
    end.sin_family = AF_INET;
    end.sin_port = htons(8080);
    end.sin_addr.s_addr = htonl(INADDR_LOOPBACK);                //    127.0.0.1

    if (bind(ouvinte, (struct sockaddr *)&end, sizeof end) == -1) {   // ④
        perror("bind");
        return 1;
    }
    if (listen(ouvinte, 5) == -1) { perror("listen"); return 1; }     // ⑤
    printf("[servidor] esperando na porta 8080\n");
    fflush(stdout);

    int cliente = accept(ouvinte, NULL, NULL);                   // ⑥
    if (cliente == -1) { perror("accept"); return 1; }

    char buf[128];
    ssize_t n = recv(cliente, buf, sizeof buf, 0);               // ⑦
    if (n > 0) {
        printf("[servidor] recebi: %.*s\n", (int)n, buf);
        for (ssize_t i = 0; i < n; i++)
            buf[i] = (char)toupper((unsigned char)buf[i]);
        send(cliente, buf, n, 0);                                // ⑧
    }

    close(cliente);                                              // ⑨
    close(ouvinte);
    return 0;
}
```

- **①** Cria o socket que vai escutar.
- **②** Permite reabrir a porta logo após fechar o programa. Sem isso, reiniciar pode dar *Address already in use*.
- **③** Monta o endereço. `INADDR_LOOPBACK` é o `127.0.0.1` já em número.
- **④** Associa o socket ao endereço. O `(struct sockaddr *)` é exigido porque o `bind` serve para vários tipos de endereço.
- **⑤** Começa a escutar, com até 5 clientes na fila.
- **⑥** Fica **parado** até alguém conectar e devolve um **socket novo**, só para aquele cliente. O `ouvinte` continua livre para atender outros.
- **⑦** Espera e recebe os dados.
- **⑧** Devolve o texto convertido.
- **⑨** Fecha os dois.

## 5.2 `cliente.c`

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

int main(void) {
    int s = socket(AF_INET, SOCK_STREAM, 0);                     // ①
    if (s == -1) { perror("socket"); return 1; }

    struct sockaddr_in end = {0};                                // ②
    end.sin_family = AF_INET;
    end.sin_port = htons(8080);
    inet_pton(AF_INET, "127.0.0.1", &end.sin_addr);

    if (connect(s, (struct sockaddr *)&end, sizeof end) == -1) { // ③
        perror("connect");
        return 1;
    }

    const char *msg = "ola servidor";
    send(s, msg, strlen(msg), 0);                                // ④

    char buf[128];
    ssize_t n = recv(s, buf, sizeof buf, 0);                     // ⑤
    if (n > 0) printf("[cliente] resposta: %.*s\n", (int)n, buf);

    close(s);                                                    // ⑥
    return 0;
}
```

- **①** e **②** Cria o socket e monta o endereço do servidor.
- **③** Conecta. Se não houver servidor nessa porta, falha com *Connection refused*.
- **④** Envia, **⑤** espera a resposta e **⑥** fecha.

O cliente não usa `bind`: o sistema escolhe uma porta livre para ele.

## 5.3 Rodando

Use dois terminais, com o servidor primeiro:

```
gcc -Wall servidor.c -o servidor
gcc -Wall cliente.c -o cliente
```

```
terminal 1                               terminal 2
$ ./servidor
[servidor] esperando na porta 8080
                                         $ ./cliente
[servidor] recebi: ola servidor
                                         [cliente] resposta: OLA SERVIDOR
```

## 5.4 Do exemplo para um servidor de verdade

- **TCP também é um fluxo de bytes**, como o pipe: um `send` pode chegar em vários `recv`. Programas reais repetem o `recv` e marcam o fim de cada mensagem. No HTTP, por exemplo, uma linha em branco marca o fim do cabeçalho.
- **Vários clientes**: coloque o `accept` num laço e atenda cada um em um processo ou thread, ou use um laço de eventos ([[Servidores Single Threaded, Multi Threaded e Orientado a eventos]]).
- **Nomes em vez de IP** (`exemplo.com`): a função `getaddrinfo` descobre o endereço.
- **Aceitar outras máquinas**: use `INADDR_ANY` no lugar de `INADDR_LOOPBACK`.

---

# 🏠 6. Os outros sockets

## 6.1 Socket Unix: conversar dentro da máquina

O código é quase igual ao do TCP. Muda só o **endereço**: em vez de IP e porta, é um **caminho de arquivo**.

`servidor.c`:

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <sys/un.h>

int main(void) {
    int ouvinte = socket(AF_UNIX, SOCK_STREAM, 0);               // ① AF_UNIX
    if (ouvinte == -1) { perror("socket"); return 1; }

    struct sockaddr_un end = {0};                                // ② o endereço
    end.sun_family = AF_UNIX;
    strcpy(end.sun_path, "/tmp/conversa.sock");                  //    é um caminho

    unlink(end.sun_path);                                        // ③ apaga o antigo
    if (bind(ouvinte, (struct sockaddr *)&end, sizeof end) == -1) {
        perror("bind");
        return 1;
    }
    if (listen(ouvinte, 5) == -1) { perror("listen"); return 1; }
    printf("[servidor] esperando em %s\n", end.sun_path);
    fflush(stdout);

    int cliente = accept(ouvinte, NULL, NULL);                   // ④ igual ao TCP
    if (cliente == -1) { perror("accept"); return 1; }

    char buf[128];
    ssize_t n = recv(cliente, buf, sizeof buf, 0);
    if (n > 0) {
        printf("[servidor] recebi: %.*s\n", (int)n, buf);
        send(cliente, "recebido", 8, 0);
    }

    close(cliente);
    close(ouvinte);
    unlink(end.sun_path);                                        // ⑤ limpa
    return 0;
}
```

- **①** `AF_UNIX` no lugar de `AF_INET`.
- **②** O `struct sockaddr_un` vem de `<sys/un.h>` e guarda o caminho. Não há porta nem `htons`.
- **③** O `bind` **cria** esse arquivo e falha se ele já existir. Por isso se apaga o que sobrou da última execução.
- **④** Daqui em diante, tudo igual ao TCP.
- **⑤** O arquivo não some sozinho ao fechar o socket.

`cliente.c`:

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <sys/un.h>

int main(void) {
    int s = socket(AF_UNIX, SOCK_STREAM, 0);
    if (s == -1) { perror("socket"); return 1; }

    struct sockaddr_un end = {0};
    end.sun_family = AF_UNIX;
    strcpy(end.sun_path, "/tmp/conversa.sock");                  // o mesmo caminho

    if (connect(s, (struct sockaddr *)&end, sizeof end) == -1) {
        perror("connect");
        return 1;
    }

    send(s, "ola, vizinho", 12, 0);

    char buf[128];
    ssize_t n = recv(s, buf, sizeof buf, 0);
    if (n > 0) printf("[cliente] resposta: %.*s\n", (int)n, buf);

    close(s);
    return 0;
}
```

Em dois terminais, com o servidor primeiro:

```
terminal 1                                      terminal 2
[servidor] esperando em /tmp/conversa.sock
[servidor] recebi: ola, vizinho                 [cliente] resposta: recebido
```

Enquanto o servidor roda, o arquivo aparece no `ls -l` com a letra **`s`**, de socket:

```
srwxr-xr-x ... /tmp/conversa.sock
```

Ele é só o **ponto de encontro**: os dados passam pela memória do kernel e nunca são gravados no disco.

**Por que não usar TCP em `127.0.0.1`?** Funciona, mas o socket Unix é um pouco mais rápido, não ocupa porta, não pode ser acessado de fora e usa **permissões de arquivo** para decidir quem conecta. É por isso que o acesso ao Docker se controla pelas permissões de `/var/run/docker.sock`.

## 6.2 `socketpair`: um pipe de mão dupla

| Função | O que faz | Sintaxe | Retorna |
|---|---|---|---|
| **`socketpair`** | cria dois sockets Unix já conectados | `int s[2]; socketpair(AF_UNIX, SOCK_STREAM, 0, s);` | `0`, ou `-1` |

Serve para pai e filho, como o `pipe`, mas cada ponta **lê e escreve**. Não precisa de endereço, `bind` nem `accept`:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/socket.h>
#include <sys/wait.h>

int main(void) {
    int s[2];
    if (socketpair(AF_UNIX, SOCK_STREAM, 0, s) == -1) { perror("socketpair"); return 1; }

    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return 1; }

    char buf[64];
    if (pid == 0) {                                   // FILHO: usa s[1]
        close(s[0]);
        ssize_t n = read(s[1], buf, sizeof buf);
        printf("[filho] recebi: %.*s\n", (int)n, buf);
        fflush(stdout);
        write(s[1], "tudo certo", 10);                // responde pelo MESMO canal
        _exit(0);
    }

    close(s[1]);                                      // PAI: usa s[0]
    write(s[0], "tudo bem?", 9);
    ssize_t n = read(s[0], buf, sizeof buf);
    printf("[pai]   recebi: %.*s\n", (int)n, buf);
    close(s[0]);
    waitpid(pid, NULL, 0);
    return 0;
}
```

```
[filho] recebi: tudo bem?
[pai]   recebi: tudo certo
```

Com `pipe`, essa conversa precisaria de **dois** canos, um para cada sentido.

## 6.3 UDP: mensagens sem conexão

Sem conexão, não há `listen`, `accept` nem `connect`. Cada envio leva o endereço do destino:

| Função | O que faz | Sintaxe |
|---|---|---|
| **`sendto`** | envia uma mensagem para um endereço | `sendto(s, buf, n, 0, (struct sockaddr *)&end, sizeof end);` |
| **`recvfrom`** | recebe uma mensagem | `recvfrom(s, buf, sizeof buf, 0, NULL, NULL);` |

As duas retornam a quantidade de bytes, ou `-1`. Para ficar curto, o exemplo tem os dois lados no mesmo programa:

```c
#include <stdio.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

int main(void) {
    struct sockaddr_in end = {0};
    end.sin_family = AF_INET;
    end.sin_port = htons(9090);
    end.sin_addr.s_addr = htonl(INADDR_LOOPBACK);

    int receptor = socket(AF_INET, SOCK_DGRAM, 0);               // ① SOCK_DGRAM = UDP
    if (receptor == -1) { perror("socket"); return 1; }
    if (bind(receptor, (struct sockaddr *)&end, sizeof end) == -1) {
        perror("bind");
        return 1;
    }

    int emissor = socket(AF_INET, SOCK_DGRAM, 0);
    if (emissor == -1) { perror("socket"); return 1; }
    sendto(emissor, "ola", 3, 0, (struct sockaddr *)&end, sizeof end);     // ②
    sendto(emissor, "tudo bem?", 9, 0, (struct sockaddr *)&end, sizeof end);

    char buf[64];
    for (int i = 0; i < 2; i++) {
        ssize_t n = recvfrom(receptor, buf, sizeof buf, 0, NULL, NULL);    // ③
        printf("recebi %zd bytes: %.*s\n", n, (int)n, buf);
    }

    close(emissor);
    close(receptor);
    return 0;
}
```

- **①** `SOCK_DGRAM` no lugar de `SOCK_STREAM`. Só quem recebe precisa do `bind`.
- **②** Duas mensagens, cada uma com o destino.
- **③** Cada `recvfrom` traz **uma** mensagem. Os dois últimos argumentos serviriam para saber quem enviou.

```
recebi 3 bytes: ola
recebi 9 bytes: tudo bem?
```

Compare com a seção 2.2: no pipe e no TCP as mensagens podem chegar emendadas; no UDP, **cada uma chega separada**. O preço é que, na rede, uma delas pode se perder, e ninguém avisa.

---

# 🧯 7. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Criar o pipe **depois** do `fork` | cada processo tem o seu cano | `pipe` antes do `fork` |
| Não fechar a ponta de escrita | o leitor espera para sempre | cada um fecha o que não usa, o pai também |
| Tratar cada `read` ou `recv` como uma mensagem | textos emendados ou cortados | marcar o fim de cada mensagem |
| Usar o buffer como string | falta o `'\0'` | `%.*s`, ou `buf[n] = '\0'` |
| Esquecer o `htons` | a porta aberta é outra | `htons(porta)` |
| *Address already in use* | a porta ainda está reservada | `SO_REUSEADDR` |
| *Connection refused* | não há servidor nessa porta | iniciar o servidor antes |
| *Address already in use* no socket Unix | o arquivo da execução anterior ficou lá | `unlink(caminho)` antes do `bind` |
| `connect`: *No such file or directory* | o servidor Unix não está rodando | iniciar o servidor antes |
| Usar o `ouvinte` no `recv` | erro | usar o socket devolvido pelo `accept` |
| Programa morre ao enviar | o outro lado fechou (`SIGPIPE`) | `signal(SIGPIPE, SIG_IGN);` |

---

# ✅ Resumo do Conceito

- **Pipe**: cano de mão única; `fd[0]` lê, `fd[1]` escreve; crie **antes do `fork`** e feche as pontas que não usa
- `read` devolve **`0`** só quando **todas** as pontas de escrita foram fechadas
- Pipe e TCP são **fluxos de bytes**: não separam mensagens
- **`|` do shell** = `pipe` + `dup2` + `exec`; **`popen`** é o atalho; **FIFO** é um pipe com nome
- **Socket**: canal de mão dupla. **Nem todo socket é de rede:** `AF_INET` usa IP + porta; `AF_UNIX` usa um caminho e só funciona na mesma máquina
- **`SOCK_STREAM`** (TCP): com conexão, tudo chega em ordem; **`SOCK_DGRAM`** (UDP): sem conexão, mensagens separadas que podem se perder
- **Qual usar:** pai e filho → pipe; programas na mesma máquina → socket Unix; outra máquina → TCP
- **Servidor:** `socket` → `bind` → `listen` → `accept` → `recv`/`send` → `close`
- **Cliente:** `socket` → `connect` → `send`/`recv` → `close`
- **`accept`** devolve um socket **novo** para cada cliente
- **`htons`** ajusta a ordem dos bytes da porta

---

# 🔗 Conexões com outras anotações

- [[Chamadas de Sistema em C]] — descritores, `read`, `write` e `dup2`
- [[Processos em C]] — `fork`, `exec` e a memória separada
- [[Sinais em C]] — o `SIGPIPE`
- [[Threads em C (pthreads)]] — atender vários clientes
- [[Arquivos]] — a teoria dos pipes, na seção "Pipes"
- [[Race Condition]] — o que é IPC e as questões que ele resolve
- [[Protocolos e Portas de Comunicação]] e [[Camada de Transporte - 4]] — portas, TCP e UDP
- [[O Modelo Cliente-Servidor]] — clientes e servidores como processos
- [[Socket]] e [[Sockets e o Pacote net]] — o mesmo conceito no Nginx e em Go
- [[TCP-IP]], [[Fundamentos do Modelo OSI]] e [[Redes Ponto a Ponto e Cliente Servidor]] — a teoria de redes
- [[Servidores Single Threaded, Multi Threaded e Orientado a eventos]] — arquiteturas de servidor
- [[Troca de Mensagens]], [[Arquivos Mapeados em Memória]] e [[Páginas Compartilhadas]] — outras formas de comunicação
- [[Interpretador de Comandos Shell]] — o `|` e o `>`
- [[Unions em C]] e [[Operações com Bits em C]] — a ordem dos bytes
- [[Structs em C]] — a `struct sockaddr_in`
- [[stdlib e Utilitários em C]] — `system` e a injeção de comandos
- [[Tratamento de Erros em C]] — `-1` e `errno`
