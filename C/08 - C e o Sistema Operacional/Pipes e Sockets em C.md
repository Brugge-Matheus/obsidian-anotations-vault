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

> 🧭 **Como ler esta nota:** processos não enxergam a memória uns dos outros ([[Processos em C]]). Para trocar dados, usam um canal. O ***pipe*** liga processos da **mesma máquina** (seções 2 e 3); o ***socket*** liga também máquinas diferentes, **pela rede** (seções 4 e 5). Os dois são descritores de arquivo, como em [[Chamadas de Sistema em C]]. Cada exemplo é um programa completo: salve como `teste.c` e rode com `gcc -Wall teste.c -o teste && ./teste`.

---

# 🗣️ 1. As formas de conversar

| Canal | Direção | Liga | Sintaxe para criar |
|---|---|---|---|
| **Pipe** | uma só | pai e filho (ou irmãos) | `pipe(fd);` |
| **FIFO** | uma só | processos quaisquer da máquina | `mkfifo("/tmp/fila", 0644);` |
| **Socket** | as duas | qualquer processo, inclusive em outra máquina | `socket(AF_INET, SOCK_STREAM, 0);` |

Existem outras, como a memória compartilhada ([[Páginas Compartilhadas]]) e os sinais, que avisam mas não levam dados ([[Sinais em C]]).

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

# 🔌 4. Sockets: conversar pela rede

> 💡 ***Socket*:** uma ponta de uma conexão. Funciona como um telefone: os dois lados falam e escutam ([[Socket]]).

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

`AF_INET` significa IPv4, e `SOCK_STREAM`, TCP: os bytes chegam todos e em ordem ([[TCP-IP]]). `send` e `recv` são `write` e `read` com um argumento a mais, para opções (`0` = nenhuma).

## 4.1 O endereço

Um endereço é **IP + porta**. O IP diz qual máquina, e a porta, qual programa dentro dela. `127.0.0.1` é sempre a **própria máquina**, ótimo para testar.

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

# 🖥️ 5. Um servidor e um cliente completos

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

# 🧯 6. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Criar o pipe **depois** do `fork` | cada processo tem o seu cano | `pipe` antes do `fork` |
| Não fechar a ponta de escrita | o leitor espera para sempre | cada um fecha o que não usa, o pai também |
| Tratar cada `read` ou `recv` como uma mensagem | textos emendados ou cortados | marcar o fim de cada mensagem |
| Usar o buffer como string | falta o `'\0'` | `%.*s`, ou `buf[n] = '\0'` |
| Esquecer o `htons` | a porta aberta é outra | `htons(porta)` |
| *Address already in use* | a porta ainda está reservada | `SO_REUSEADDR` |
| *Connection refused* | não há servidor nessa porta | iniciar o servidor antes |
| Usar o `ouvinte` no `recv` | erro | usar o socket devolvido pelo `accept` |
| Programa morre ao enviar | o outro lado fechou (`SIGPIPE`) | `signal(SIGPIPE, SIG_IGN);` |

---

# ✅ Resumo do Conceito

- **Pipe**: cano de mão única; `fd[0]` lê, `fd[1]` escreve; crie **antes do `fork`** e feche as pontas que não usa
- `read` devolve **`0`** só quando **todas** as pontas de escrita foram fechadas
- Pipe e TCP são **fluxos de bytes**: não separam mensagens
- **`|` do shell** = `pipe` + `dup2` + `exec`; **`popen`** é o atalho; **FIFO** é um pipe com nome
- **Socket**: conexão de mão dupla, na mesma máquina ou pela rede; endereço = IP + porta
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
- [[Socket]] e [[Sockets e o Pacote net]] — o mesmo conceito no Nginx e em Go
- [[TCP-IP]], [[Fundamentos do Modelo OSI]] e [[Redes Ponto a Ponto e Cliente Servidor]] — a teoria de redes
- [[Servidores Single Threaded, Multi Threaded e Orientado a eventos]] — arquiteturas de servidor
- [[Troca de Mensagens]], [[Arquivos Mapeados em Memória]] e [[Páginas Compartilhadas]] — outras formas de comunicação
- [[Interpretador de Comandos Shell]] — o `|` e o `>`
- [[Unions em C]] e [[Operações com Bits em C]] — a ordem dos bytes
- [[Structs em C]] — a `struct sockaddr_in`
- [[stdlib e Utilitários em C]] — `system` e a injeção de comandos
- [[Tratamento de Erros em C]] — `-1` e `errno`
