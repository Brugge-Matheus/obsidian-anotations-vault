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

> 🧭 **Como ler esta nota:** processos têm memória **separada** ([[Processos em C]]), então, para conversar, precisam de um **canal** que passe pelo kernel. Esta nota apresenta dois: o ***pipe***, que liga processos **da mesma máquina** (seções 1 a 3), e o ***socket***, que liga processos na mesma máquina **ou em máquinas diferentes pela rede** (seções 4 a 6). Os dois usam o mesmo `read`/`write` de [[Chamadas de Sistema em C]]: um canal é só um **descritor de arquivo** a mais.

---

# 🗣️ 1. O problema: como dois processos conversam?

Depois de um `fork`, pai e filho **não compartilham variáveis**: o filho mudou `global` e o pai nem soube ([[Processos em C]]). Para trocar dados é preciso um mecanismo de **comunicação entre processos** (IPC, *inter-process communication*):

| Mecanismo | Resumo | Nesta nota |
|---|---|---|
| **Pipe** | canal de bytes de **mão única**, entre processos aparentados | seções 2 e 3 |
| **FIFO** (*named pipe*) | um pipe com **nome de arquivo**, para processos sem parentesco | seção 3.4 |
| **Socket** | canal de **mão dupla**, local ou pela **rede** | seções 4 a 6 |
| Memória compartilhada | uma região de memória **comum** (rápida, exige sincronização) | [[Arquivos Mapeados em Memória]], [[Páginas Compartilhadas]] |
| Sinais | só um **aviso** (sem dados) | [[Sinais em C]] |

---

# 🪈 2. O `pipe`: um cano de bytes

```c
#include <unistd.h>
int pipe(int fd[2]);        // 0 = ok, -1 = erro
```

> 💡 ***Pipe*** (cano): um canal **dentro do kernel** com **duas pontas**: tudo que se **escreve** numa ponta pode ser **lido** na outra, **na mesma ordem** (como uma fila). Mão **única**.

`pipe(fd)` cria o canal e preenche o array com **dois descritores de arquivo**:

```
           ┌─────────────── pipe (buffer dentro do kernel) ───────────────┐
 write() ─►│ fd[1]  ═══════════ bytes ═══════════►  fd[0]                  │─► read()
           └───────────────────────────────────────────────────────────────┘
   quem ESCREVE usa fd[1]                                  quem LÊ usa fd[0]
```

Mnemônico: `fd[0]` é por onde **sai** (como o `0` do `stdin`) e `fd[1]` por onde **entra** (como o `1` do `stdout`). Medido: o primeiro `pipe` entregou `fd[0] = 3` e `fd[1] = 4`.

## 2.1 Pai escreve, filho lê (passo a passo)

O pipe **só é útil se for criado ANTES do `fork`**: assim, pai e filho **herdam os dois descritores** e passam a enxergar o mesmo canal.

```c
int fd[2];
pipe(fd);                                    // ① cria o canal (antes do fork!)
pid_t pid = fork();
if (pid == 0) {                              // ② FILHO: vai LER
    close(fd[1]);                            //    fecha a ponta de escrever (não vai usar)
    char buf[16]; ssize_t n;
    while ((n = read(fd[0], buf, sizeof buf)) > 0)        // ③ lê até acabar
        printf("[filho] leu %zd bytes: '%.*s'\n", n, (int)n, buf);
    printf("[filho] read devolveu %zd (EOF)\n", n);
    _exit(0);
}
close(fd[0]);                                // ④ PAI: fecha a ponta de ler (não vai usar)
write(fd[1], "ola ", 4);                     // ⑤ escreve em três pedaços
write(fd[1], "filho, ", 7);
write(fd[1], "tudo bem?", 9);
close(fd[1]);                                // ⑥ fecha: sinaliza "acabou"
waitpid(pid, NULL, 0);
```

Saída medida:

```
[filho] leu 16 bytes: 'ola filho, tudo '
[filho] leu 4 bytes: 'bem?'
[filho] read devolveu 0 (EOF), total=20
```

Três coisas importantes:

**① É um fluxo de bytes, e não de mensagens.** O pai fez **3** escritas (4, 7 e 9 bytes), mas o filho recebeu **16 + 4**: os dados foram **emendados** e **re-cortados** pelo tamanho do buffer do leitor. O pipe **não preserva as fronteiras** das escritas. Se você precisa delimitar mensagens, combine um formato (tamanho antes, ou `\n` no fim).

**② Fechar as pontas que não usa é obrigatório.** Cada processo fechou a ponta que **não** usa (`close(fd[1])` no filho, `close(fd[0])` no pai). O motivo:

> O `read` só devolve **`0` (fim)** quando **todas** as pontas de escrita foram fechadas. Se o filho esquecesse de fechar a **sua** cópia de `fd[1]`, o pipe ainda teria um "escritor" vivo (ele mesmo), e o `read` ficaria **esperando para sempre**, mesmo depois de o pai terminar de escrever.

O `close(fd[1])` do pai (passo ⑥) é o que **avisa** o leitor "acabaram os dados": é o `EOF` do pipe.

**③ `read` bloqueia.** Se o pipe está vazio e ainda há escritores, o `read` **espera** (bloqueia) até chegar algo ou todos fecharem.

## 2.2 Capacidade e bloqueio

O buffer do pipe é **finito**. Medido (`fcntl(F_GETPIPE_SZ)`): **65 536 bytes** (64 KiB) no Linux. Se o escritor encher o buffer e **ninguém ler**, o `write` **bloqueia** (ou devolve `-1` se o descritor for não bloqueante; medido: encheu após **65 536 bytes**). É isso que faz um programa rápido esperar por um lento numa cadeia de pipes do shell.

E o caminho inverso: escrever num pipe **sem nenhum leitor** mata o processo com **`SIGPIPE`**, ou `write` devolve `-1`/`EPIPE` se o sinal estiver ignorado ([[Sinais em C]]).

---

# 🔗 3. O pipe + `dup2` + `exec`: o que o shell faz com `|`

Os **mecanismos** das notas anteriores se juntam aqui: `dup2` redireciona um descritor ([[Chamadas de Sistema em C]]) e `exec` troca o programa ([[Processos em C]]).

## 3.1 Capturar a saída de outro programa

Quero rodar o `ls` e **guardar o que ele imprime** em vez de deixar sair na tela:

```c
int fd[2]; pipe(fd);
pid_t pid = fork();
if (pid == 0) {                                          // FILHO
    close(fd[0]);                                        // não vai ler
    dup2(fd[1], 1); close(fd[1]);                        // ① o stdout (fd 1) passa a ser a ponta de escrita
    execlp("ls", "ls", "/etc/hostname", (char *)NULL);   // ② vira o "ls": ele escreve no fd 1... que é o pipe
    _exit(127);
}
close(fd[1]);                                            // PAI
char buf[256]; ssize_t n = read(fd[0], buf, sizeof buf - 1);   // ③ lê o que o "ls" escreveu
buf[n > 0 ? n : 0] = '\0';
waitpid(pid, NULL, 0);
```

O truque do ①: o `ls` **não sabe** que a sua saída foi desviada; ele só escreve no descritor 1 como sempre. Medido: o pai capturou `/etc/hostname`.

## 3.2 `popen`: o atalho

Para o caso comum (rodar um comando e ler a saída), a `stdio` tem o atalho **`popen`**, que faz tudo isso por você e devolve um `FILE *`:

```c
FILE *p = popen("echo um; echo dois; echo tres", "r");   // "r": vou LER a saída do comando
while (fgets(linha, sizeof linha, p)) ...               // lê como um arquivo qualquer
int rc = pclose(p);                                      // espera o comando e devolve o status
```

Medido: leu **3 linhas** e `pclose` devolveu `0`. Atenção: como o `system`, o `popen` passa a string por um **shell**, então **não** use com texto do usuário ([[stdlib e Utilitários em C]]).

## 3.3 Montar `ls | wc -l` na mão

O comando de shell `a | b` liga a **saída** do programa `a` à **entrada** do programa `b`. Duas crianças e um pipe:

```c
int p[2]; pipe(p);
pid_t a = fork();
if (a == 0) { dup2(p[1], 1); close(p[0]); close(p[1]);          // A: seu stdout vira a ponta de escrita
              execlp("printf", "printf", "um\\ndois\\ntres\\nquatro\\n", NULL); _exit(127); }
pid_t b = fork();
if (b == 0) { dup2(p[0], 0); close(p[0]); close(p[1]);          // B: seu stdin vira a ponta de leitura
              execlp("wc", "wc", "-l", NULL); _exit(127); }
close(p[0]); close(p[1]);                                        // o PAI fecha as suas cópias
waitpid(a, NULL, 0); waitpid(b, NULL, 0);
```

Medido: o `wc -l` imprimiu **`4`** (as 4 linhas do `printf`). Repare que o **pai fecha** as duas pontas: se não fechasse, o `wc` nunca veria o `EOF` (regra da seção 2.1).

## 3.4 FIFO: pipe com nome

O pipe comum só existe entre **processos aparentados** (porque os descritores vêm por herança do `fork`). Para processos **independentes**, existe o ***FIFO*** (*named pipe*): um pipe que **aparece como um arquivo** no sistema:

```bash
$ mkfifo /tmp/fila              # cria (no C: mkfifo("/tmp/fila", 0644))
$ echo "via fifo" > /tmp/fila & # um processo escreve
$ cat /tmp/fila                 # outro lê → "via fifo"
$ ls -l /tmp/fila               # a primeira letra é 'p': prw-r--r--
```

Medido: o texto passou e a listagem começou com **`p`** (tipo "pipe"). Dali em diante, `open`/`read`/`write` funcionam normalmente.

---

# 🔌 4. Sockets: o canal geral (e o caminho para a rede)

> 💡 ***Socket*** ("tomada"): uma **ponta de comunicação**, identificada por um **descritor de arquivo**. Dois sockets conectados formam um canal de **mão dupla**: cada lado lê e escreve. Pode ligar processos na **mesma máquina** ou em **máquinas diferentes** através da rede ([[Socket]]).

```c
#include <sys/socket.h>
int socket(int dominio, int tipo, int protocolo);
```

| Escolha | Opções comuns | Significado |
|---|---|---|
| **domínio** | `AF_INET` / `AF_INET6` / `AF_UNIX` | rede IPv4 / rede IPv6 / **local** (arquivo, sem rede) |
| **tipo** | **`SOCK_STREAM`** / `SOCK_DGRAM` | fluxo confiável e ordenado (**TCP**) / datagramas soltos (**UDP**) |

Esta nota usa **`AF_INET` + `SOCK_STREAM`** (TCP/IPv4), o caso mais comum ([[TCP-IP]]). O TCP garante que os bytes chegam **todos, em ordem e sem duplicar**; em troca, exige **estabelecer uma conexão** primeiro.

## 4.1 Os endereços: IP, porta e a *endianness*

Um endereço de socket é um **IP + porta**: o IP identifica a **máquina**, a porta identifica **qual programa** nela ([[Fundamentos do Modelo OSI]]). `127.0.0.1` (***loopback***) é o endereço da **própria máquina**: perfeito para testes.

Em C, o endereço IPv4 mora numa `struct sockaddr_in` ([[Structs em C]]):

```c
struct sockaddr_in a;
memset(&a, 0, sizeof a);                          // zera tudo
a.sin_family      = AF_INET;                      // IPv4
a.sin_addr.s_addr = htonl(INADDR_LOOPBACK);       // 127.0.0.1
a.sin_port        = htons(8080);                  // porta 8080
```

Os `htons`/`htonl` ("*host to network short/long*") convertem a ordem dos bytes. A rede usa ***big-endian*** (byte mais significativo primeiro), mas o seu processador (x86) é ***little-endian*** ([[Unions em C]], [[Operações com Bits em C]]). Medido:

```
porta 8080 na memória (little-endian): 90 1F
depois de htons(8080):                 1F 90      ← ordem de rede
htonl(0x12345678) = 0x78563412
```

Esquecer o `htons` na porta faz o programa abrir **outra porta** (`8080` viraria `36895`).

---

# 🖥️ 5. Um servidor e um cliente TCP, passo a passo

Um **servidor** espera conexões; um **cliente** as inicia. Os passos de cada lado:

```
   SERVIDOR                                  CLIENTE
   socket()    cria o socket                 socket()    cria o socket
   bind()      "reserva" IP + porta                  │
   listen()    "estou aceitando conexões"            │
   accept() ◄──────────── conexão ───────────  connect()  liga ao servidor
      │                                              │
   recv() ◄──────────── dados ───────────────  send()
   send() ─────────────── dados ──────────────► recv()
   close()                                       close()
```

## 5.1 O servidor

```c
int srv = socket(AF_INET, SOCK_STREAM, 0);                   // ① cria
int on = 1; setsockopt(srv, SOL_SOCKET, SO_REUSEADDR, &on, sizeof on);   // ② permite reusar a porta logo
struct sockaddr_in a = {0};
a.sin_family = AF_INET; a.sin_addr.s_addr = htonl(INADDR_LOOPBACK); a.sin_port = 0;
bind(srv, (struct sockaddr *)&a, sizeof a);                  // ③ reserva IP + porta (porta 0: o kernel escolhe)
socklen_t len = sizeof a; getsockname(srv, (struct sockaddr *)&a, &len);   // ④ descobre qual porta foi dada
listen(srv, 5);                                              // ⑤ fila de até 5 conexões pendentes
int cli = accept(srv, NULL, NULL);                           // ⑥ BLOQUEIA até alguém conectar; devolve um NOVO socket
char buf[64]; ssize_t n = recv(cli, buf, sizeof buf - 1, 0); // ⑦ lê o que o cliente enviou
buf[n] = '\0';
/* ...processa... */
send(cli, buf, n, 0);                                        // ⑧ responde
close(cli); close(srv);
```

Detalhes importantes:

- **Dois sockets no servidor:** `srv` é o **"ouvinte"** (só aceita conexões); `accept` devolve **outro** socket (`cli`), **dedicado** àquele cliente. Assim o servidor continua podendo aceitar mais gente com o `srv`.
- **Porta `0`:** pede ao kernel "escolha qualquer porta livre"; `getsockname` revela qual. Portas abaixo de 1024 exigem privilégio de administrador.
- **`SO_REUSEADDR`:** sem ele, reiniciar o servidor logo depois de fechá-lo pode falhar com "Address already in use".

## 5.2 O cliente

```c
int c = socket(AF_INET, SOCK_STREAM, 0);
struct sockaddr_in d = {0};
d.sin_family = AF_INET; d.sin_port = htons(porta);
inet_pton(AF_INET, "127.0.0.1", &d.sin_addr);                // texto "127.0.0.1" → binário
connect(c, (struct sockaddr *)&d, sizeof d);                 // liga ao servidor (a "discagem")
send(c, "ola servidor", 12, 0);
char resp[64]; ssize_t n = recv(c, resp, sizeof resp - 1, 0); resp[n] = '\0';
close(c);
```

## 5.3 O teste completo (servidor e cliente no mesmo programa)

Rodamos os dois no mesmo programa, com um `fork` (o filho faz de cliente, o pai de servidor). Saída medida:

```
servidor ouvindo em 127.0.0.1 (porta > 1024: 1)
[servidor] recebeu 12 bytes: 'ola servidor'
[cliente] resposta: 'OLA SERVIDOR'
```

O servidor recebeu os 12 bytes, converteu para **maiúsculas** (`toupper`, [[Strings em C]]) e devolveu; o cliente imprimiu a resposta. Foi uma conversa TCP **real**, passando pelo kernel, só que dentro da mesma máquina (`127.0.0.1`).

## 5.4 O TCP também é um fluxo de bytes

Como no pipe, o TCP **não preserva fronteiras de mensagens**: um `send` de 100 bytes pode chegar em **dois** `recv` (ou dois `send` chegarem em um). E tanto `send` quanto `recv` podem transferir **menos** do que o pedido. Programas de rede reais **repetem** as chamadas até completar e usam um **protocolo** para marcar mensagens (um tamanho no começo, ou um delimitador, como o `\r\n` do HTTP). `recv` devolvendo `0` significa que o outro lado **fechou** a conexão.

---

# 🌐 6. Do exemplo ao mundo real

| Necessidade | O que se faz |
|---|---|
| Atender **vários clientes** ao mesmo tempo | um `fork` ou uma **thread** por conexão ([[Processos em C]], [[Threads em C (pthreads)]]) ou `poll`/`epoll` (um laço que vigia muitos sockets: [[Servidores Single Threaded, Multi Threaded e Orientado a eventos]]) |
| Achar o IP de um nome (`exemplo.com`) | `getaddrinfo` (consulta de DNS) |
| Falar com um servidor web | enviar texto HTTP (`GET / HTTP/1.1\r\n...`) por um socket TCP: HTTP é só texto sobre TCP |
| Comunicar **dentro** da máquina, sem rede | `AF_UNIX`: mais rápido, usa um arquivo como endereço |
| Proteger a conexão | camada TLS por cima (OpenSSL) |
| O socket quebrou no meio | `send`/`recv` devolvem `-1` (`ECONNRESET`, `EPIPE`) e `SIGPIPE` ([[Sinais em C]]) |

Como tudo é **descritor de arquivo**, as ferramentas de [[Chamadas de Sistema em C]] (`strace`, `dup2`, `close`) funcionam com sockets também. E o mesmo conceito vive em outras linguagens (o pacote `net` do Go, [[Sockets e o Pacote net]]; o servidor Nginx, [[Socket]]).

---

# 🧯 7. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Criar o `pipe` **depois** do `fork` | cada processo tem um pipe diferente | `pipe` **antes** do `fork` |
| Não fechar as pontas não usadas | o leitor **nunca** vê `EOF` (trava) | cada processo fecha o que não usa |
| Tratar o pipe/`recv` como mensagens | dados emendados ou cortados | definir um **protocolo** (tamanho ou delimitador) |
| Supor que `read`/`write`/`send`/`recv` transferem tudo | dados faltando | repetir com o que sobrou |
| Escrever em pipe/socket sem leitor | `SIGPIPE` mata o programa | `signal(SIGPIPE, SIG_IGN)` e conferir `EPIPE` |
| Esquecer `htons`/`htonl` | porta/endereço errados | converter sempre para a ordem de rede |
| Não zerar a `sockaddr_in` (`memset`) | lixo nos campos extras | `memset(&a, 0, sizeof a)` |
| Não conferir o retorno de `bind`/`listen`/`connect` | falha silenciosa | `if (... < 0) { perror(...); }` |
| "Address already in use" ao reiniciar | porta ainda reservada | `SO_REUSEADDR` |
| Usar `popen`/`system` com texto do usuário | injeção de comandos | `fork` + `exec` com argumentos separados |
| Esquecer o `dup2` + fechar os originais | o pipe não desvia a saída/trava | `dup2(p[1], 1); close(p[0]); close(p[1]);` |
| Usar um buffer de `recv` como string | falta o `'\0'` | `buf[n] = '\0'` (e reservar `- 1`) |

---

# ✅ Resumo do Conceito

- Processos têm memória **separada**: para conversar usam **IPC**; `pipe`, FIFO e `socket` são **descritores de arquivo**, então `read`/`write`/`close` funcionam neles
- **`pipe(fd)`**: `fd[0]` é a ponta de **leitura**, `fd[1]` a de **escrita** (mão única, **dentro do kernel**); crie **antes do `fork`**; cada processo **fecha a ponta que não usa**
- O `read` só devolve **`0` (EOF)** quando **todas** as pontas de escrita foram fechadas (por isso se fecha), e **bloqueia** enquanto o pipe está vazio
- Pipe é **fluxo de bytes**: 3 escritas (4+7+9) chegaram como leituras de **16 + 4** (fronteiras **não** preservadas); capacidade de **64 KiB** (medido), depois o `write` bloqueia
- **Pipe + `dup2` + `exec`** = o `|` do shell: `dup2(p[1], 1)` no produtor, `dup2(p[0], 0)` no consumidor, e o pai **fecha as duas pontas**; medido: `printf ... | wc -l` → `4`; **`popen`** é o atalho (e também passa por um shell)
- **FIFO** (`mkfifo`) = pipe com **nome**, para processos sem parentesco (tipo `p` no `ls -l`)
- **Socket** = ponta de comunicação de **mão dupla**, local ou pela rede; `AF_INET` + **`SOCK_STREAM`** = **TCP** (confiável e ordenado); endereço = IP + porta; `127.0.0.1` é a própria máquina
- **Servidor:** `socket` → `bind` → `listen` → **`accept`** (devolve um **novo** socket por cliente) → `recv`/`send` → `close`; **cliente:** `socket` → `connect` → `send`/`recv` → `close`; porta `0` deixa o kernel escolher (`getsockname`)
- **`htons`/`htonl`**: a rede é *big-endian*, o x86 *little-endian* (porta 8080: `90 1F` → `1F 90`); `recv` devolve `0` quando o outro lado fecha; TCP também é **fluxo de bytes**: defina um protocolo para delimitar mensagens

---

# 🔗 Conexões com outras anotações

- [[Chamadas de Sistema em C]] — descritores, `read`/`write`/`close` e `dup2` que sustentam pipes e sockets
- [[Processos em C]] — `fork` + `exec` + `wait` e a memória separada que motiva o IPC
- [[Sinais em C]] — `SIGPIPE` e `EPIPE` ao escrever sem leitor
- [[Threads em C (pthreads)]] — atender várias conexões, comunicando por memória compartilhada
- [[Socket]] e [[Sockets e o Pacote net]] — o mesmo conceito no Nginx e em Go
- [[TCP-IP]], [[Fundamentos do Modelo OSI]] e [[Redes Ponto a Ponto e Cliente Servidor]] — a teoria de redes por trás do TCP e do modelo cliente-servidor
- [[Servidores Single Threaded, Multi Threaded e Orientado a eventos]] — arquiteturas de servidor
- [[Troca de Mensagens]], [[Arquivos Mapeados em Memória]] e [[Páginas Compartilhadas]] — outros mecanismos de IPC e comunicação
- [[Interpretador de Comandos Shell]] — o `|` e `>` implementados com `pipe` e `dup2`
- [[Operações com Bits em C]] e [[Unions em C]] — *endianness* e a ordem dos bytes na rede
- [[Structs em C]] — a `struct sockaddr_in`
- [[stdlib e Utilitários em C]] — `popen`/`system` e a injeção de comandos
- [[Tratamento de Erros em C]] — `-1`, `errno` e o padrão de limpeza
