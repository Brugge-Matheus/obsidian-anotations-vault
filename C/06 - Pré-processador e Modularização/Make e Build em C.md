---
tags:
  - c
  - c/modularizacao
  - c/build
source: "Manual do GNU Make 4.3 (regras, variáveis automáticas, regras de padrão, -MMD do GCC); experimentos com gcc 13.3 e GNU Make 4.3 em Linux x86-64"
---
# Make e Build em C

📚 **Referência:** manual do GNU Make e do GCC (`-MMD`, `-MP`); todos os `Makefile`s abaixo foram **executados** com GNU Make 4.3 e `gcc` 13.3 | Anterior: [[Bibliotecas Estáticas e Dinâmicas em C]] | Próxima: *stdio: Entrada e Saída* (módulo 07) | Visão geral do papel do `make` em [[Arquivos de Cabeçalho e o Modelo de Execução]]

> 🧭 **Como ler esta nota:** o problema (compilar vários arquivos **à mão** não escala), a **ideia** do `make` (alvos, dependências e receitas, e o truque do **carimbo de data**), um primeiro `Makefile`, o problema dos **cabeçalhos esquecidos** (o bug mais traiçoeiro) e sua solução automática, e um `Makefile` **profissional** com variáveis, regras de padrão, `.PHONY` e `-j`. Termina com as flags úteis e as alternativas modernas.

---

# 😩 1. O problema: compilar à mão não escala

Um projeto com 3 arquivos `.c` já exige:

```
$ gcc -std=c17 -Wall -Wextra -Iinclude -c src/main.c -o build/main.o
$ gcc -std=c17 -Wall -Wextra -Iinclude -c src/matematica.c -o build/matematica.o
$ gcc -std=c17 -Wall -Wextra -Iinclude -c src/util.c -o build/util.o
$ gcc build/main.o build/matematica.o build/util.o -o app
```

Com 200 arquivos, é inviável. Pior: se você mudou **só um** `.c`, recompilar **tudo** é desperdício (projetos grandes levam minutos ou horas). Queremos: **um comando**, recompilando **só o que mudou** ([[Arquivos de Cabeçalho em C]]: um `.o` por `.c` existe justamente por isso).

---

# 🧠 2. A ideia do `make`

> 💡 **`make`:** uma ferramenta que lê um arquivo chamado **`Makefile`** com **regras** do tipo "para construir **este alvo**, que **depende destes arquivos**, execute **estes comandos**", e **só refaz** o que está **desatualizado**.

Cada regra tem três partes:

```make
alvo: dependência1 dependência2
<TAB>comando que constrói o alvo
```

| Parte | Significado |
|---|---|
| **Alvo** (*target*) | o arquivo a construir (`app`, `main.o`) ou um nome de ação (`clean`) |
| **Dependências** (*prerequisites*) | arquivos de que o alvo **depende** |
| **Receita** (*recipe*) | comandos de shell que constroem o alvo, **iniciados por TAB** |

> ⚠️ **A receita começa com TAB, não com espaços.** Com espaços, o `make` reclama: `Makefile:2: *** missing separator. Stop.` (medido). É o erro mais comum de iniciantes, e o editor deve estar configurado para não converter TAB em espaços.

## O truque: comparar datas

O `make` não "entende" C: ele só compara **datas de modificação**. Para cada alvo, a pergunta é: **alguma dependência é mais nova que o alvo** (ou o alvo **não existe**)? Se sim, **executa a receita**; se não, **pula**. Como a regra de um `.o` depende do seu `.c`, editar o `.c` o deixa mais novo e só aquele `.o` é refeito (depois, o executável, que depende de todos os `.o`).

```
   main.c ──► main.o ─────┐
   matematica.c ► matematica.o ──► app        (editou util.c? só util.o e app são refeitos)
   util.c ───► util.o ────┘
```

O `make` percorre esse **grafo de dependências** de baixo para cima.

---

# 🧪 3. Primeiro `Makefile`

O mais simples possível (compila tudo de uma vez):

```make
app: src/main.c src/matematica.c src/util.c
	gcc -Iinclude src/main.c src/matematica.c src/util.c -o app
```

```
$ make
gcc -Iinclude src/main.c src/matematica.c src/util.c -o app
$ make
make: 'app' is up to date.
```

Funciona, mas recompila **os três** `.c` sempre que algum muda. Para compilar **incrementalmente**, divida em um `.o` por `.c`:

```make
app: main.o matematica.o util.o
	gcc main.o matematica.o util.o -o app

main.o: src/main.c
	gcc -Iinclude -c src/main.c

matematica.o: src/matematica.c
	gcc -Iinclude -c src/matematica.c

util.o: src/util.c
	gcc -Iinclude -c src/util.c
```

Agora, ao editar só `util.c`, são refeitos `util.o` e `app`.

---

# 🐛 4. O bug dos cabeçalhos esquecidos

A versão acima tem um **defeito grave**. Veja: você altera `include/matematica.h` (por exemplo, a assinatura de uma função), e...

```
$ touch include/matematica.h
$ make
make: 'app' is up to date.            ← o make não percebeu nada!
```

Como `main.o` depende **só** de `src/main.c` (e não do `.h`), o `make` acha que está tudo atualizado. O programa continua usando o **código velho** com o cabeçalho **novo**: um bug de execução difícil de achar ([[Arquivos de Cabeçalho em C]]: as duas pontas precisam concordar). O remédio **manual** é listar o `.h` como dependência:

```make
main.o: src/main.c include/matematica.h
	gcc -Iinclude -c src/main.c
```

(Testado: com `.h` nas dependências, mudar o cabeçalho **recompilou os 3 arquivos**.) Mas manter essa lista **à mão** em projeto grande é inviável: esqueceu uma linha, bug sutil. Há uma saída **automática**.

## A solução: o próprio `gcc` gera as dependências (`-MMD -MP`)

```
$ gcc -MMD -MP -c src/main.c -o build/main.o
```

O `-MMD` cria, junto com o `.o`, um arquivo **`build/main.d`** que **lista todos os cabeçalhos do projeto** que `main.c` inclui (direta ou indiretamente). O conteúdo real:

```make
build/main.o: src/main.c include/matematica.h
include/matematica.h:
```

O `Makefile` apenas **inclui** esses `.d` (`-include $(DEP)`), e as dependências ficam **sempre corretas e atualizadas**. O `-MP` cria a regra "vazia" para cada `.h` (a segunda linha), de modo que, se você **apagar ou renomear** um cabeçalho, o `make` não quebra com "No rule to make target". O `-MMD` ignora os cabeçalhos do **sistema** (`<stdio.h>`), que não mudam (`-MD` os incluiria).

---

# 🏗️ 5. Um `Makefile` profissional

```make
CC      = gcc
CFLAGS  = -std=c17 -Wall -Wextra -Iinclude
LDFLAGS =
LDLIBS  =

SRC  = $(wildcard src/*.c)             # todos os .c de src/
OBJ  = $(SRC:src/%.c=build/%.o)        # src/x.c  →  build/x.o
DEP  = $(OBJ:.o=.d)                    # build/x.o → build/x.d
BIN  = app

.PHONY: all clean run

all: $(BIN)

$(BIN): $(OBJ)
	$(CC) $(LDFLAGS) $^ $(LDLIBS) -o $@

build/%.o: src/%.c | build
	$(CC) $(CFLAGS) -MMD -MP -c $< -o $@

build:
	mkdir -p build

run: $(BIN)
	./$(BIN)

clean:
	rm -rf build $(BIN)

-include $(DEP)
```

## Linha a linha

| Trecho | O que faz |
|---|---|
| `CC`, `CFLAGS`, `LDFLAGS`, `LDLIBS` | **variáveis** com nomes **convencionais**: compilador, flags de compilação (`-Wall`, `-I`, `-D`), flags do *linker* (`-L`) e bibliotecas (`-lm`) ([[Bibliotecas Estáticas e Dinâmicas em C]]) |
| `$(wildcard src/*.c)` | lista os `.c` automaticamente (novo arquivo entra sozinho) |
| `$(SRC:src/%.c=build/%.o)` | **substituição**: troca `src/x.c` por `build/x.o` |
| `build/%.o: src/%.c` | **regra de padrão**: "qualquer `build/X.o` se constrói a partir de `src/X.c`" (uma regra para **todos** os arquivos) |
| `$@`, `$<`, `$^` | **variáveis automáticas**: `$@` = o **alvo**, `$<` = a **primeira** dependência, `$^` = **todas** as dependências |
| `\| build` | dependência **só de ordem** (cria a pasta antes, sem refazer tudo quando a pasta muda) |
| `.PHONY: all clean run` | declara **alvos que são ações**, não arquivos (veja abaixo) |
| `-include $(DEP)` | carrega as dependências geradas pelo `-MMD`; o `-` ignora o erro na primeira execução (os `.d` ainda não existem) |

Saída real da **primeira** execução, e das seguintes:

```
$ make
mkdir -p build
gcc -std=c17 -Wall -Wextra -Iinclude -MMD -MP -c src/main.c -o build/main.o
gcc -std=c17 -Wall -Wextra -Iinclude -MMD -MP -c src/matematica.c -o build/matematica.o
gcc -std=c17 -Wall -Wextra -Iinclude -MMD -MP -c src/util.c -o build/util.o
gcc  build/main.o build/matematica.o build/util.o  -o app

$ make
make: Nothing to be done for 'all'.

$ touch src/util.c && make               # só um .c mudou
gcc ... -c src/util.c -o build/util.o
gcc  build/main.o build/matematica.o build/util.o  -o app

$ touch include/matematica.h && make     # o cabeçalho mudou: os 3 que o incluem são refeitos
(3 compilações)
```

## `.PHONY`: alvos que são ações

`clean` e `run` **não** geram um arquivo com esse nome. Se existisse um arquivo chamado `clean` na pasta, o `make` pensaria que o alvo está atualizado e **não rodaria** a receita (testado: `make: 'clean' is up to date.`). `.PHONY` diz: "isto é uma **ação**, rode sempre".

O **primeiro alvo** do `Makefile` (`all`) é o **padrão**: o que `make` sem argumentos constrói. Convenção: `all`, `clean`, `run` e `test`.

## Regras implícitas

O `make` já sabe compilar C sozinho: num diretório com `prog.c` e **sem Makefile**, `make prog` executa `cc prog.c -o prog` (medido). Os nomes `CC`, `CFLAGS`, `LDFLAGS` e `LDLIBS` são os que essas **regras embutidas** usam, por isso convém mantê-los.

---

# 🎛️ 6. Opções úteis da linha de comando

| Comando | Efeito |
|---|---|
| `make` | constrói o **primeiro** alvo (`all`) |
| `make clean` / `make run` | constrói um alvo específico |
| `make -n` | **simulação** (*dry run*): mostra os comandos **sem executar** (ótimo para depurar o `Makefile`) |
| `make -j4` | executa **4 tarefas em paralelo** (os `.c` independentes compilam ao mesmo tempo) |
| `make -B` | **força** refazer tudo |
| `make -s` | modo silencioso (não imprime os comandos) |
| `make -k` | continua mesmo com erro (compila o que der) |
| `make CFLAGS="-O2"` | **sobrescreve** variável pela linha de comando |
| `make DEBUG=1` | passa uma variável, útil para `ifeq ($(DEBUG),1)` |

Exemplos: `make -n` listou `main.c` e a linkagem quando só `main.c` foi tocado (ou seja, o `make` sabia exatamente o que **faria**), e `make CFLAGS="-std=c17 -O2 -Iinclude"` trocou as flags (**e** perdeu o `-Wall`, pois a variável foi substituída inteira). Com `-j`, os arquivos independentes compilam **ao mesmo tempo**, o que acelera muito projetos grandes (`make -j$(nproc)`).

## Duas versões da mesma build (*debug* × *release*)

```make
debug:   CFLAGS += -g -O0 -DDEBUG
release: CFLAGS += -O2 -DNDEBUG
debug release: all
```

Usa `-D` ([[Pré-processador em C]]) para ligar/desligar `assert`, *logs* e símbolos de depuração; os sanitizadores de [[Erros Clássicos de Memória em C]] entram do mesmo jeito: `make CFLAGS+="-fsanitize=address,undefined"`.

## Construindo uma biblioteca no Makefile

```make
libvetor.a: build/media.o build/maximo.o
	ar rcs $@ $^
```

(O alvo **depende** dos `.o`; a receita usa `ar` como em [[Bibliotecas Estáticas e Dinâmicas em C]].)

---

# 🧯 7. Erros comuns

| Erro | Mensagem / efeito | Causa | Correção |
|---|---|---|---|
| Espaços no lugar do **TAB** | `*** missing separator. Stop.` | receita sem TAB | TAB no início da receita |
| `.h` fora das dependências | `make: 'app' is up to date.` mesmo após mudar o `.h` | `.o` depende só do `.c` | `-MMD -MP` + `-include $(DEP)` |
| Esquecer `.PHONY` | `make: 'clean' is up to date.` | existe um arquivo `clean` | `.PHONY: clean` |
| Pasta `build` inexistente | `No such file or directory` ao gerar `.o` | ninguém criou a pasta | `\| build` com `mkdir -p` |
| `make` refaz tudo sempre | relógios errados / alvo que nunca é criado | data de arquivo no futuro, receita não gera o alvo | `touch`, conferir o nome do alvo |
| Variável sobrescrita sem querer | perdeu flags (`-Wall`) | `make CFLAGS=...` substitui tudo | `CFLAGS += ...` ou `make CFLAGS+=...` |
| `$(wildcard)` com `.c` indesejados | compila arquivos de teste no binário | wildcard abrangente | separar pastas (`src/`, `tests/`) |
| Biblioteca antes dos objetos | `undefined reference` | ordem do *linker* | `$^ $(LDLIBS)`: `.o` primeiro, `-l` depois |
| `-include` sem o `-` | erro na 1ª execução | `.d` ainda não existe | `-include $(DEP)` |
| Receita com `cd` em linha separada | o `cd` não vale para a próxima linha | cada linha roda em **um shell novo** | `cd dir && comando` na mesma linha |
| Esquecer `build/` no `clean` | `.o` velhos | `clean` incompleto | `rm -rf build $(BIN)` |

---

# 🧭 8. Para além do Make

| Ferramenta | Para que serve |
|---|---|
| **GNU Make** | o clássico, simples, onipresente (é o que vemos aqui) |
| **CMake** | **gera** `Makefile`s (ou outros) a partir de uma descrição portável; muito usado em C/C++ |
| **Meson + Ninja** | sistema moderno e **rápido**; o Ninja é um "make" mínimo para builds enormes |
| **Autotools** (`./configure && make`) | detecta recursos da máquina; comum em pacotes Unix antigos |
| **PlatformIO / Arduino / ESP-IDF** | sistemas de build para **microcontroladores** (por baixo, usam compilador cruzado e `make`/`ninja`: [[O Compilador]]) |

Todas fazem o **mesmo trabalho**: montar o grafo de dependências e recompilar **só o necessário**. Entender o `Makefile` simples facilita ler qualquer uma delas.

---

# ✅ Resumo do Conceito

- **`make`** lê um `Makefile` com **regras** `alvo: dependências` + **receita** (iniciada por **TAB**) e refaz **só o desatualizado**, comparando **datas de modificação**
- **Compilação incremental**: um `.o` por `.c`; editar um `.c` refaz só o seu `.o` e o executável
- **Bug dos cabeçalhos**: se o `.o` não depende do `.h`, mudar o cabeçalho **não** recompila (`'app' is up to date`); **solução**: `gcc -MMD -MP` gera `.d` com as dependências e o `Makefile` faz `-include $(DEP)`
- **Variáveis convencionais**: `CC`, `CFLAGS` (`-Wall`, `-I`, `-D`), `LDFLAGS` (`-L`), `LDLIBS` (`-l`); **automáticas**: `$@` alvo, `$<` 1ª dependência, `$^` todas; **regra de padrão** `build/%.o: src/%.c`; `$(wildcard)` e substituição `$(SRC:.c=.o)`
- **`.PHONY`** para alvos-ação (`all`, `clean`, `run`); o **1º alvo** é o padrão
- **Opções**: `-n` (simular), `-j` (paralelo), `-B` (refazer tudo), `-s`, `-k`, `VAR=valor`; versões *debug*/*release* com `-g -O0 -DDEBUG` e `-O2 -DNDEBUG`
- **Alternativas**: CMake, Meson/Ninja, Autotools; mesmos conceitos

---

# 🔗 Conexões com outras anotações

- [[Arquivos de Cabeçalho em C]] — por que o `.h` precisa estar nas dependências do `.o`
- [[Bibliotecas Estáticas e Dinâmicas em C]] — `ar`, `-L`, `-l` e a ordem dos argumentos no `Makefile`
- [[static, extern e Linkagem em C]] — o que acontece em cada linkagem
- [[Pré-processador em C]] — `-D` e `-I` em `CFLAGS`, `NDEBUG`
- [[Fases da Compilação]] — as 4 fases que o `make` automatiza (`-c` compila, o último `gcc` linka)
- [[O Compilador]] — flags de otimização, `-Wall` e compilação cruzada
- [[Erros Clássicos de Memória em C]] — ASan/UBSan nas flags de build
- [[Convenções e Estilo]] — organização `include/`, `src/`, `build/` e flags de aviso
- [[Arquivos de Cabeçalho e o Modelo de Execução]] — o papel do `make` em grandes projetos (visão do Tanenbaum)
