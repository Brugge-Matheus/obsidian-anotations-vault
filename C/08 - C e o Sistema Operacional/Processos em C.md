---
tags:
  - c
  - c/sistema-operacional
  - c/processos
source: "Linux man-pages (fork, exec, wait, waitpid, dup2, _exit); POSIX.1-2017; experimentos com gcc 13.3 e glibc em Linux x86-64"
---
# Processos em C

📚 **Referência:** páginas `man 2` do Linux (`fork`, `execve`, `waitpid`, `dup2`), POSIX.1-2017 e experimentos reais com `gcc` 13.3 em Linux x86-64 | Anterior: [[Chamadas de Sistema em C]] | Próxima: [[Threads em C (pthreads)]] | A teoria está em [[Processos]], [[O Modelo de Processos]] e [[Criação de Processos]]

> 🧭 **Como ler esta nota:** são quatro peças. **`fork`** cria um processo (seção 2), **`exit`/`_exit`** o encerram (seção 3), **`wait`/`waitpid`** esperam por ele (seção 4) e **`exec`** troca o programa que ele roda (seção 5). A seção 6 junta tudo para fazer o `>` do shell. Cada exemplo é um programa completo: salve como `teste.c` e rode com `gcc -Wall teste.c -o teste && ./teste`.

---

# 🧬 1. O que é um processo

> 💡 **Processo:** um **programa em execução**. O programa é o arquivo parado no disco; o processo é ele rodando, com memória, arquivos abertos e um número de identificação ([[Processos]]).

O programa é uma **receita** de bolo; o processo é um **cozinheiro seguindo a receita agora**. Dois cozinheiros podem seguir a mesma receita, cada um na sua bancada, sem interferir um no outro.

| Cada processo tem | O que é | Em C |
|---|---|---|
| **PID** | o número que o identifica | `getpid()` |
| **PPID** | o PID do **pai**, quem o criou | `getppid()` |
| **Memória própria** | nenhum outro processo enxerga as suas variáveis | [[Espaços de Endereçamento]] |
| **Descritores** | os arquivos que abriu | [[Chamadas de Sistema em C]] |

Todo processo é criado por outro, o que forma uma árvore ([[Hierarquia de Processos]]). Quando você digita `ls`, o shell cria um processo **filho** para rodá-lo.

## As funções desta nota

| Função | O que faz | Sintaxe | Retorna |
|---|---|---|---|
| **`fork`** | cria um processo filho | `pid_t pid = fork();` | PID do filho (no pai), `0` (no filho), `-1` (erro) |
| **`_exit`** | encerra na hora | `_exit(0);` | não retorna |
| **`exit`** | faz a limpeza e encerra | `exit(0);` | não retorna |
| **`wait`** | espera **um** filho qualquer | `wait(&st);` | PID do filho que terminou, ou `-1` |
| **`waitpid`** | espera um filho **específico** | `waitpid(pid, &st, 0);` | PID do filho, ou `-1` |
| **`exec...`** | troca o programa do processo | `execlp("ls", "ls", (char *)NULL);` | só retorna se falhar: `-1` |

`fork`, `_exit` e `exec` vêm de `<unistd.h>`; `exit`, de `<stdlib.h>`; `wait` e `waitpid`, de `<sys/wait.h>`. `pid_t` é um tipo inteiro para guardar PIDs.

---

# 🍴 2. `fork`: criar um processo

> 💡 **`fork`:** cria um processo novo que é uma **cópia** do atual. Os dois continuam **do mesmo ponto**, a linha logo depois do `fork`.

É como fotocopiar um leitor com o livro aberto: passam a existir dois leitores, ambos com o dedo na mesma linha, e cada um segue sozinho dali.

## 2.1 Uma chamada, dois retornos

Como passam a existir dois processos, o `fork` retorna **em cada um deles**, com valores diferentes. É esse valor que diz a cada processo quem ele é:

| Quem | Recebe | Para quê |
|---|---|---|
| **pai** | o PID do filho (positivo) | saber quem esperar depois |
| **filho** | `0` | saber que é o filho |
| **pai**, se deu erro | `-1` | nenhum filho foi criado |

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();                                  // ① daqui em diante são dois

    if (pid == -1) { perror("fork"); return 1; }         // ② não criou

    if (pid == 0) {                                      // ③ só o FILHO entra aqui
        printf("[filho] pid=%d, meu pai=%d\n", getpid(), getppid());
        fflush(stdout);
        _exit(0);
    }

    waitpid(pid, NULL, 0);                               // ④ só o PAI chega aqui
    printf("[pai]   pid=%d, meu filho=%d\n", getpid(), pid);
    return 0;
}
```

- **①** Antes desta linha há um processo; depois dela, dois, e cada um tem o seu `pid`.
- **②** `-1` indica erro, por exemplo quando o limite de processos foi atingido.
- **③** No filho `pid` vale `0`, então só ele entra no `if`. O `_exit(0)` o encerra ali.
- **④** No pai `pid` não é `0`, então ele pula o `if` e espera o filho terminar.

```
[filho] pid=15644, meu pai=15643
[pai]   pid=15643, meu filho=15644
```

## 2.2 A memória é copiada, não compartilhada

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    int x = 1;
    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return 1; }

    if (pid == 0) {
        x = 100;                                  // muda a cópia DELE
        printf("[filho] x=%d\n", x);
        fflush(stdout);
        _exit(0);
    }

    waitpid(pid, NULL, 0);
    printf("[pai]   x=%d\n", x);                  // a do pai não mudou
    return 0;
}
```

```
[filho] x=100
[pai]   x=1
```

O filho mudou o `x` **dele**. Se os dois precisam trocar dados, usam um *pipe* ([[Pipes e Sockets em C]]).

Copiar tudo seria lento, então o kernel só copia de verdade os pedaços que alguém **altera**. Essa técnica se chama *copy-on-write* ([[Memória Virtual]]).

## 2.3 Arquivos abertos são compartilhados

A exceção é o arquivo já aberto: pai e filho usam o **mesmo**, com a mesma posição de leitura e escrita.

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    int fd = open("log.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd == -1) { perror("open"); return 1; }

    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return 1; }

    if (pid == 0) {
        write(fd, "FILHO\n", 6);
        _exit(0);
    }

    waitpid(pid, NULL, 0);
    write(fd, "PAI\n", 4);                        // continua de onde o filho parou
    close(fd);
    return 0;
}
```

O `log.txt` ficou com as duas linhas: `FILHO` e depois `PAI`. O pai **não escreveu por cima**, porque a posição já tinha avançado com a escrita do filho.

## 2.4 Dois `fork` criam quatro processos

O segundo `fork` é executado pelos **dois** processos que já existem:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    fork();
    fork();
    printf("oi do processo %d\n", getpid());
    while (wait(NULL) > 0) { }                    // espera os próprios filhos
    return 0;
}
```

```
oi do processo 15651
oi do processo 15652
oi do processo 15650
oi do processo 15649
```

Cada `fork` **dobra** a quantidade. Repare também que a ordem não é previsível: quem decide quem roda primeiro é o sistema.

## 2.5 Criar vários filhos num laço

Para ter **exatamente** 3 filhos, cada um precisa sair antes de voltar ao laço. Senão ele também faria `fork`:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    for (int i = 1; i <= 3; i++) {
        pid_t pid = fork();
        if (pid == -1) { perror("fork"); return 1; }
        if (pid == 0) {
            printf("[filho %d] trabalhando\n", i);
            fflush(stdout);
            _exit(i);                             // sai: NÃO volta para o laço
        }
    }

    int st;
    pid_t quem;
    while ((quem = wait(&st)) > 0)                // recolhe um filho por volta
        printf("[pai] um filho saiu com codigo %d\n", WEXITSTATUS(st));
    printf("[pai] wait devolveu %d: acabaram os filhos\n", quem);
    return 0;
}
```

```
[filho 1] trabalhando
[filho 2] trabalhando
[filho 3] trabalhando
[pai] um filho saiu com codigo 1
[pai] um filho saiu com codigo 2
[pai] um filho saiu com codigo 3
[pai] wait devolveu -1: acabaram os filhos
```

O primeiro laço cria os filhos; o segundo os recolhe, um por volta (seção 4).

---

# 🚪 3. `exit` e `_exit`: encerrar o processo

| Forma | Sintaxe | O que faz |
|---|---|---|
| **`return`** no `main` | `return 0;` | o mesmo que `exit(0)` |
| **`exit`** | `exit(0);` | envia o que está no buffer do `printf`, roda as funções registradas com `atexit` e encerra |
| **`_exit`** | `_exit(0);` | encerra direto, **sem** nada disso |

O número é o **código de saída**, que o pai pode ler (seção 4.3). Nenhuma das três retorna.

## 3.1 E se o filho não encerrar?

Ele **não** roda para sempre: sai do `if` e executa o código que era do pai.

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return 1; }

    if (pid == 0) {
        printf("[filho] meu trabalho\n");
        // faltou o _exit: o filho segue em frente
    }

    if (pid > 0) wait(NULL);
    printf("codigo pensado so para o pai (pid=%d)\n", getpid());
    return 0;
}
```

```
[filho] meu trabalho
codigo pensado so para o pai (pid=15658)      ← foi o filho
codigo pensado so para o pai (pid=15657)
```

Por isso o filho deve terminar (`_exit`) ou virar outro programa (`exec`) dentro do `if`.

## 3.2 Por que `_exit` no filho?

O `printf` não escreve direto na tela: guarda o texto num **buffer**, na memória do processo ([[Entrada e Saída (stdio) em C]]). O `fork` copia a memória, e o buffer vai junto.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    printf("texto do pai\n");             // no pipe, fica no buffer
    pid_t pid = fork();                   // o buffer é copiado junto
    if (pid == -1) { perror("fork"); return 1; }

    if (pid == 0) exit(0);                // troque por _exit(0) e compare

    waitpid(pid, NULL, 0);
    return 0;
}
```

Com a saída indo para um *pipe* (`./teste | cat`):

```
texto do pai          ← o exit do filho enviou a CÓPIA
texto do pai          ← o pai enviou o original
```

Com `_exit(0)` no filho, a linha saiu **uma vez**: ele descarta a cópia, que não era dele.

No terminal o problema não aparece, porque lá o buffer é enviado a cada `\n`. Em arquivo ou *pipe*, só quando enche ou no fim do programa.

## 3.3 E o texto do próprio filho?

O `_exit` também descarta o que **o filho** escreveu. Para garantir que saia, chame `fflush(stdout)` antes:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return 1; }

    if (pid == 0) {
        printf("[filho] com fflush\n");
        fflush(stdout);                   // entregue ao kernel: vai aparecer
        printf("[filho] sem fflush\n");   // fica no buffer...
        _exit(0);                         // ...e se perde aqui
    }

    waitpid(pid, NULL, 0);
    return 0;
}
```

Com `./teste | cat`, só apareceu `[filho] com fflush`.

| Situação | O que fazer |
|---|---|
| o pai imprimiu algo antes do `fork` | `fflush(stdout)` **antes do `fork`** |
| o filho imprimiu algo e vai terminar | `fflush(stdout)` e depois `_exit` |
| programa comum, sem `fork` | `return` ou `exit`, normalmente |

---

# ⏳ 4. `wait` e `waitpid`: esperar o filho

| Função | Sintaxe | Espera por |
|---|---|---|
| **`wait`** | `wait(&st);` | **um** filho, o primeiro que terminar |
| **`waitpid`** | `waitpid(pid, &st, 0);` | o filho **`pid`** |
| **`waitpid`** sem bloquear | `waitpid(pid, &st, WNOHANG);` | ninguém: só consulta (devolve `0` se ele ainda roda) |

As duas **bloqueiam** o pai até o filho terminar e devolvem o PID dele, ou `-1` se não há filho para esperar. O `st` é um `int` onde o kernel anota **como** o filho terminou. Se isso não interessa, passe `NULL`: `wait(NULL)`.

## 4.1 `wait` espera um filho, não todos

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    pid_t lento = fork();
    if (lento == 0) { sleep(2); _exit(2); }       // termina depois de 2 s

    pid_t rapido = fork();
    if (rapido == 0) { sleep(1); _exit(1); }      // termina depois de 1 s

    int st;
    wait(&st);
    printf("1o wait: codigo %d\n", WEXITSTATUS(st));
    wait(&st);
    printf("2o wait: codigo %d\n", WEXITSTATUS(st));
    return 0;
}
```

```
1o wait: codigo 1        ← voltou com o rápido
2o wait: codigo 2        ← voltou com o lento
```

Para N filhos são N chamadas. O laço `while (wait(&st) > 0)` da seção 2.5 é só um jeito cômodo de repetir até o `wait` devolver `-1`. Com um filho, basta uma chamada, sem laço.

## 4.2 Como o filho terminou?

Um processo termina de duas formas, e o significado do número depende de qual foi:

| Terminou | Quem escolheu o número | Pergunte com | Leia com |
|---|---|---|---|
| **sozinho** (`return`, `exit`, `_exit`) | o programador | `WIFEXITED(st)` | `WEXITSTATUS(st)` |
| **morto por um sinal** (`abort`, `kill`, acesso inválido) | o sistema | `WIFSIGNALED(st)` | `WTERMSIG(st)` |

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

static void mostra(pid_t pid) {
    int st;
    waitpid(pid, &st, 0);
    if (WIFEXITED(st))                                     // ① saiu sozinho?
        printf("saiu sozinho, codigo %d\n", WEXITSTATUS(st));
    else if (WIFSIGNALED(st))                              // ② foi morto?
        printf("morto pelo sinal %d\n", WTERMSIG(st));
}

int main(void) {
    pid_t a = fork();
    if (a == 0) _exit(6);          // termina por conta própria, com código 6
    mostra(a);

    pid_t b = fork();
    if (b == 0) abort();           // é morto pelo sinal SIGABRT, que é o número 6
    mostra(b);
    return 0;
}
```

```
saiu sozinho, codigo 6
morto pelo sinal 6
```

Os dois `6` não têm relação: o primeiro é um código que escolhemos, o segundo é o número do sinal `SIGABRT` ([[Sinais em C]]). Por isso se pergunta **antes** com `WIFEXITED` ou `WIFSIGNALED`.

As macros são necessárias porque o `st` guarda as duas informações empacotadas em bits ([[Operações com Bits em C]]). Imprimir `st` direto dá um número sem sentido: `_exit(7)` aparece como `1792`.

## 4.3 Que código de saída usar?

| Código | Significado |
|---|---|
| `0` ou `EXIT_SUCCESS` | deu certo |
| `1` ou `EXIT_FAILURE` | falhou |
| de `2` a `125` | livres: **você** define o que significam |
| `126` e `127` | usados pelo shell: não conseguiu executar / comando não encontrado |
| `128 + n` | como o shell mostra "morto pelo sinal `n`" (`137` = `128 + 9`) |

O valor vai de 0 a 255; acima disso é cortado (`_exit(300)` chega como `44`). O padrão C só define as duas constantes, e o resto é convenção.

Exemplo com códigos próprios, em que o filho informa **por que** falhou:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

enum { OK = 0, ERRO_ARQUIVO = 3, ERRO_REDE = 4 };      // códigos escolhidos por nós

int main(void) {
    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return 1; }

    if (pid == 0) {
        FILE *f = fopen("nao_existe.txt", "r");
        if (f == NULL) _exit(ERRO_ARQUIVO);            // informa o motivo
        fclose(f);
        _exit(OK);
    }

    int st;
    waitpid(pid, &st, 0);
    if (WIFEXITED(st) && WEXITSTATUS(st) == ERRO_ARQUIVO)
        printf("[pai] o filho nao achou o arquivo\n");
    return 0;
}
```

```
[pai] o filho nao achou o arquivo
```

## 4.4 Zumbis e órfãos

**Zumbi** é o filho que terminou e ainda não foi recolhido. O kernel guarda o código de saída até o pai chamar `wait`.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return 1; }
    if (pid == 0) _exit(0);                       // o filho termina na hora

    char cmd[64];
    snprintf(cmd, sizeof cmd, "ps -o pid,stat,comm -p %d", (int)pid);

    sleep(1);                                     // o pai ainda não chamou wait
    system(cmd);
    waitpid(pid, NULL, 0);                        // agora recolhe
    system(cmd);
    return 0;
}
```

```
  PID STAT COMMAND
15668 Z    pr_zumbi        ← Z = zumbi
  PID STAT COMMAND         ← depois do waitpid, sumiu
```

O sistema não obriga o pai a chamar `wait`. Num programa curto, os zumbis somem quando ele termina. Num servidor, que roda por meses, eles se acumulam até esgotar a tabela de processos.

**Órfão** é o contrário: o pai termina **antes** do filho. O filho continua vivo e é adotado por outro processo, em geral o de PID 1 ([[Processo raiz (PID 1)]]).

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return 1; }

    if (pid == 0) {
        printf("[filho] meu pai: %d\n", getppid());
        sleep(1);                                 // enquanto isso, o pai termina
        printf("[filho] meu pai: %d\n", getppid());
        return 0;
    }

    usleep(200000);                               // 0,2 s: dá tempo do 1º printf
    return 0;                                     // o pai sai sem esperar
}
```

```
[filho] meu pai: 15688
[filho] meu pai: 1
```

---

# 🔄 5. `exec`: trocar o programa

O `fork` só cria **outra cópia do mesmo programa**. Para rodar **um programa diferente** (o `ls`, o `gcc`, um seu), usa-se o `exec`.

> 💡 **`exec`:** troca o programa que o processo está rodando por **outro**. O código e a memória antigos são descartados, e o novo programa começa do seu `main`. **Não cria processo**: é o mesmo, com o mesmo PID.

Na analogia do cozinheiro: ele continua sendo o mesmo, mas **troca de receita** e recomeça da primeira linha.

## 5.1 Os seis tipos

Não existe uma função chamada `exec`. Esse é o nome da **família**, que tem seis funções, todas em `<unistd.h>`. As seis fazem **a mesma coisa** (trocar o programa). O que muda é só **como você informa** três dados: onde está o programa, os argumentos e o ambiente.

| Função       | Programa              | Argumentos | Variáveis de ambiente |
| ------------ | --------------------- | ---------- | --------------------- |
| **`execl`**  | caminho (`"/bin/ls"`) | um a um    | herda as atuais       |
| **`execlp`** | nome (`"ls"`)         | um a um    | herda as atuais       |
| **`execle`** | caminho               | um a um    | **você passa**        |
| **`execv`**  | caminho               | num array  | herda as atuais       |
| **`execvp`** | nome                  | num array  | herda as atuais       |
| **`execve`** | caminho               | num array  | **você passa**        |

A sintaxe de cada uma, rodando o mesmo comando `ls -1 pasta`:

```c
char *args[] = {"ls", "-1", "pasta", NULL};       // para as versões com v
char *amb[]  = {"IDIOMA=pt", NULL};               // para as versões com e

execl ("/bin/ls", "ls", "-1", "pasta", (char *)NULL);
execlp("ls",      "ls", "-1", "pasta", (char *)NULL);
execle("/bin/ls", "ls", "-1", "pasta", (char *)NULL, amb);

execv ("/bin/ls", args);
execvp("ls",      args);
execve("/bin/ls", args, amb);
```

Não é preciso decorar: o nome é `exec` + letras, e cada letra tem um significado.

| Letra | Vem de | Significa |
|---|---|---|
| **`l`** | *list* | argumentos escritos **um a um** na chamada |
| **`v`** | *vector* | argumentos num **array** (o mesmo formato do `argv`: [[Funções em C]]) |
| **`p`** | *path* | basta o **nome**: procura o programa nas pastas do `PATH` |
| **`e`** | *environment* | você passa a lista de **variáveis de ambiente** |

Toda função tem `l` **ou** `v`. O `p` e o `e` são extras. Assim, `execvp` = array (`v`) + busca pelo nome (`p`).

## 5.2 O que retornam

As seis devolvem `int`, com a mesma regra:

| Resultado | Retorno |
|---|---|
| **deu certo** | **não retorna**: o código que chamou foi substituído, não há para onde voltar |
| **falhou** | **`-1`**, com o motivo em `errno`; o programa antigo continua rodando |

Por isso não é preciso um `if`: se a linha **depois** do `exec` executou, é porque ele falhou. Falhas mais comuns (medidas com `execl`):

| Situação | `errno` |
|---|---|
| o arquivo não existe no caminho dado (ou usou `"ls"` sem o `p`) | `ENOENT` (2): *No such file or directory* |
| sem permissão de execução, ou é um diretório | `EACCES` (13): *Permission denied* |
| é executável, mas não é um programa válido | `ENOEXEC` (8): *Exec format error* |

E o código de saída do **novo** programa? Não vem pelo `exec`. Quem o recebe é o **pai**, pelo `waitpid` (seção 4).

## 5.3 Um exemplo de cada

Os quatro primeiros programas fazem **a mesma coisa** que digitar `ls -1 pasta` no shell, para você comparar só a chamada. A pasta tem `a.txt` e `b.txt`, e a saída dos quatro foi igual:

```
a.txt
b.txt
```

Para rodar qualquer um deles: `gcc -o teste teste.c && ./teste`.

### `execl`: caminho + argumentos um a um

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    execl("/bin/ls", "ls", "-1", "pasta", (char *)NULL);
    perror("exec falhou");      // só chega aqui se o exec FALHAR
    return 127;
}
```

Os argumentos, na ordem:

| Na chamada | O que é |
|---|---|
| `"/bin/ls"` | **qual arquivo** executar |
| `"ls"` | o `argv[0]` do novo programa: por convenção, o nome dele |
| `"-1"`, `"pasta"` | `argv[1]` e `argv[2]`: os argumentos de verdade |
| `(char *)NULL` | marca o **fim** da lista (obrigatório: [[Funções Variádicas em C]]) |

Por isso o nome aparece **duas vezes**: a primeira diz onde está o arquivo, a segunda é o que o programa verá em `argv[0]`.

### `execlp`: igual, mas basta o nome

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    execlp("ls", "ls", "-1", "pasta", (char *)NULL);
    perror("exec falhou");
    return 127;
}
```

Mudou só o primeiro argumento: `"ls"` em vez de `"/bin/ls"`. O **`PATH`** é a variável de ambiente com a lista de pastas onde ficam os programas, e o `p` tenta uma por uma. O `strace` mostra isso acontecendo:

```
execve("/usr/local/bin/ls", ...) = -1 ENOENT     ← não está aqui, tenta a próxima
execve("/usr/sbin/ls", ...)      = -1 ENOENT
execve("/usr/bin/ls", ...)       = 0             ← achou
```

### `execv`: caminho + argumentos num array

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    char *args[] = {"ls", "-1", "pasta", NULL};
    execv("/bin/ls", args);
    perror("exec falhou");
    return 127;
}
```

São os mesmos argumentos do `execl`, só que guardados antes num array, também terminado em `NULL`. Serve quando você **não sabe de antemão** quantos argumentos haverá.

### `execvp`: nome + array

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    char *args[] = {"ls", "-1", "pasta", NULL};
    execvp("ls", args);
    perror("exec falhou");
    return 127;
}
```

Junta os dois confortos: array e busca pelo nome. É a mais usada, e a que um shell precisa: o usuário digita um nome e uma quantidade qualquer de argumentos.

### `execle`: você escolhe as variáveis de ambiente

Aqui o programa lançado é o `env`, que apenas imprime as variáveis de ambiente que recebeu.

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    char *amb[] = {"NOME=Ana", "IDIOMA=pt", NULL};
    execle("/usr/bin/env", "env", (char *)NULL, amb);     // amb vem DEPOIS do NULL
    perror("exec falhou");
    return 127;
}
```

```
NOME=Ana
IDIOMA=pt
```

O `env` recebeu **só** essas duas. Sem o `e`, teria recebido todas as do processo atual (249 no ambiente de teste). Serve para rodar um programa num ambiente limpo e controlado.

### `execve`: array + ambiente

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    char *args[] = {"env", NULL};
    char *amb[]  = {"NOME=Ana", "IDIOMA=pt", NULL};
    execve("/usr/bin/env", args, amb);
    perror("exec falhou");
    return 127;
}
```

A saída é a mesma do `execle`. O `execve` é especial por outro motivo: é a **única chamada de sistema** das seis ([[Syscalls para Gerenciamento de Processos]]). As outras cinco são funções da biblioteca C que arrumam os dados e chamam o `execve`, como o `strace` acima mostrou.

## 5.4 Qual usar?

| Situação | Use |
|---|---|
| Comando fixo, escrito no código | **`execlp`** |
| Argumentos montados durante a execução | **`execvp`** |
| Quer garantir **exatamente qual arquivo** será executado | `execl` ou `execv`, com o caminho completo |
| Precisa controlar as variáveis de ambiente | `execle` ou `execve` |

## 5.5 O que sobrevive à troca

| Continua | É perdido |
|---|---|
| PID e pai | variáveis, pilha e *heap* |
| descritores abertos | código do programa antigo |
| diretório atual | texto ainda no buffer do `printf` |
| variáveis de ambiente (sem o `e`) | |

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    printf("antes:  pid=%d\n", getpid());
    fflush(stdout);                          // entregue ao kernel: a salvo
    printf("este texto vai sumir\n");        // fica no buffer do processo
    execlp("sh", "sh", "-c", "echo depois: pid=$$", (char *)NULL);
    perror("exec falhou");
    return 127;
}
```

O programa lançado é um `sh` que imprime o próprio PID (`$$`). Saída de `./teste | cat`:

```
antes:  pid=9500
depois: pid=9500
```

O PID é o **mesmo**, e o segundo `printf` **sumiu**. O buffer da `stdio` fica na memória do processo ([[Entrada e Saída (stdio) em C]]), e o `exec` descarta essa memória. O `fflush` salvou a primeira linha porque a entregou ao kernel antes. Regra: **`fflush(stdout)` antes do `exec`**.

## 5.6 Rodar outro programa e continuar vivo

Nos exemplos acima, o seu programa **acaba** no `exec`. Para lançar outro e continuar, quem faz o `exec` é um **filho**:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(int argc, char *argv[]) {
    if (argc < 2) { fprintf(stderr, "uso: %s comando [args]\n", argv[0]); return 1; }
    pid_t pid = fork();                      // ① cria o filho
    if (pid < 0) { perror("fork"); return 1; }
    if (pid == 0) {
        execvp(argv[1], &argv[1]);           // ② o filho vira o comando pedido
        perror(argv[1]);                     // ③ só roda se o exec falhou
        _exit(127);
    }
    int st;
    waitpid(pid, &st, 0);                    // ④ o pai espera e recolhe o código
    if (WIFEXITED(st)) printf("[pai] terminou com codigo %d\n", WEXITSTATUS(st));
    return 0;
}
```

- **②** O `argv` do nosso programa já é um array terminado em `NULL`. `&argv[1]` é esse array **a partir da posição 1**, ou seja, sem o nome do nosso programa: exatamente o que o `execvp` espera.
- **③** `127` é o código que o shell usa para "comando não encontrado".

```
$ ./roda ls -1 pasta
a.txt
b.txt
[pai] terminou com codigo 0

$ ./roda nao_existe
nao_existe: No such file or directory
[pai] terminou com codigo 127
```

Este é um mini-shell de um comando só. A próxima seção detalha esse padrão.

---

# 🐚 6. Juntando tudo: como o shell faz `ls > saida.txt`

Para rodar um comando, o shell usa `fork` + `exec` + `wait` (o programa da seção 5.6). São duas chamadas separadas, `fork` e `exec`, porque **entre as duas** o filho pode preparar o ambiente. É ali que entra o `>`:

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return 1; }

    if (pid == 0) {
        int fd = open("saida.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);   // ①
        if (fd == -1) { perror("open"); _exit(1); }
        dup2(fd, 1);                                                      // ②
        close(fd);                                                        // ③
        execlp("ls", "ls", "-1", "pasta", (char *)NULL);                  // ④
        perror("ls");
        _exit(127);
    }

    waitpid(pid, NULL, 0);
    printf("[pai] pronto, veja saida.txt\n");
    return 0;
}
```

O `ls` sempre escreve no descritor **1**, a saída padrão. O filho troca o destino do 1 **antes** de virar o `ls`:

- **①** Abre `saida.txt` e recebe um descritor livre, em geral o `3`.
- **②** `dup2(fd, 1)` faz o descritor 1 apontar para o mesmo arquivo ([[Chamadas de Sistema em C]]).
- **③** O `3` não é mais necessário.
- **④** O `exec` mantém os descritores. O `ls` escreve no 1 como sempre, sem saber que virou um arquivo.

O `saida.txt` ficou com `a.txt` e `b.txt`, e na tela só apareceu a mensagem do pai. O `|` do shell usa a mesma ideia, com um *pipe* no lugar do arquivo ([[Pipes e Sockets em C]]).

## `system`: o atalho

`system("ls -1 pasta")` faz `fork`, `exec` e `wait` por você, mas entrega o texto a um shell. Nunca use com texto digitado pelo usuário: `"pasta; rm -rf ~"` executaria os **dois** comandos. Com `execvp`, cada argumento vai separado e nada é interpretado ([[stdlib e Utilitários em C]]).

---

# 🧯 7. Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Filho sem `_exit` nem `exec` | executa também o código do pai | encerrar dentro do `if (pid == 0)` |
| `fork` num laço sem o filho sair | os processos se multiplicam | `_exit` no filho |
| Esperar que o pai veja as variáveis do filho | cada um tem a sua cópia | usar um *pipe* |
| `exit` no filho | texto do pai sai repetido | `_exit` |
| `printf` seguido de `_exit` ou `exec` | o texto some | `fflush(stdout)` antes |
| Achar que `wait` espera todos | o pai segue após o primeiro | uma chamada por filho |
| Ler `st` direto, ou `WEXITSTATUS` sem testar | número sem sentido | `WIFEXITED(st)` antes |
| Nunca chamar `wait` | zumbis se acumulam | recolher cada filho |
| `execl("ls", ...)` | falha: não procura no `PATH` | `execlp`, ou o caminho completo |
| Esquecer o `NULL` final no `exec` | comportamento indefinido | terminar com `(char *)NULL` |

---

# ✅ Resumo do Conceito

- **Processo** = programa em execução, com PID e memória **próprios**
- **`fork`** cria uma cópia que continua do mesmo ponto; retorna o **PID do filho** no pai, **`0`** no filho e **`-1`** em erro
- As **variáveis** são copiadas; os **arquivos abertos** são compartilhados; a ordem de execução não é garantida
- Cada `fork` **dobra** os processos; num laço, o filho precisa sair com `_exit`
- **`exit`** envia o buffer e roda os `atexit`; **`_exit`** encerra direto. No filho, use `fflush(stdout)` + `_exit`
- **`wait`** espera **um** filho qualquer; **`waitpid`**, um específico; ambos devolvem `-1` quando não há filhos
- Pergunte **como** terminou (`WIFEXITED` ou `WIFSIGNALED`) antes de ler o número (`WEXITSTATUS` ou `WTERMSIG`)
- Código de saída: `0` = certo, outro valor = falha; o significado dos demais é você quem define
- **Zumbi** = terminou e não foi recolhido; **órfão** = o pai terminou antes
- **`exec`** troca o programa e mantém o PID; são seis funções (`l`/`v`, `p`, `e`); só retorna se falhar (`-1`)
- **Shell** = `fork` + (`dup2`) + `exec` + `wait`

---

# 🔗 Conexões com outras anotações

- [[Processos]], [[O Modelo de Processos]], [[Criação de Processos]], [[Término de Processos]], [[Hierarquia de Processos]] e [[Estados de Processos]] — a teoria de processos
- [[Syscalls para Gerenciamento de Processos]] — `fork`, `waitpid`, `execve` e `exit` como chamadas de sistema
- [[Processo raiz (PID 1)]] — o processo que adota os órfãos
- [[Espaços de Endereçamento]] e [[Memória Virtual]] — por que a memória do filho é separada e como o *copy-on-write* funciona
- [[Interpretador de Comandos Shell]] — o ciclo `fork` + `exec` + `wait` do shell
- [[Chamadas de Sistema em C]] — descritores herdados, posição do arquivo e `dup2`
- [[Entrada e Saída (stdio) em C]] — o buffer que o `fork` duplica
- [[stdlib e Utilitários em C]] — `exit` × `_exit`, `system`
- [[Tratamento de Erros em C]] — códigos de saída e `errno`
- [[Operações com Bits em C]] — o `status` codificado em bits
- [[Funções Variádicas em C]] — por que o `execl` precisa do `NULL` final
- [[Pipes e Sockets em C]] — comunicação entre pai e filho e redirecionamento com `dup2`
- [[Sinais em C]] — `abort`, `kill`, `SIGCHLD` e `WTERMSIG`
- [[Threads em C (pthreads)]] — a alternativa mais leve, com memória **compartilhada**
