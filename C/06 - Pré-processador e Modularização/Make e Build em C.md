---
tags:
  - c
  - c/modularizacao
  - c/build
source: "Manual do GNU Make 4.3 (regras, variáveis, variáveis automáticas, regras de padrão, --trace, -d), manual do GCC (-MMD, -MP); experimentos com gcc 13.3 e GNU Make 4.3 em Linux x86-64"
---
# Make e Build em C

📚 **Referência:** manual do GNU Make e do GCC (`-MMD`, `-MP`); todos os `Makefile`s e saídas abaixo foram **executados** com GNU Make 4.3 e `gcc` 13.3 | Anterior: [[Bibliotecas Estáticas e Dinâmicas em C]] | Próxima: [[Entrada e Saída (stdio) em C]] (módulo 07) | Visão geral do papel do `make` em [[Arquivos de Cabeçalho e o Modelo de Execução]]

> 🧭 **Como ler esta nota:** ela vai do **zero**. Primeiro, **o que é "build"** e por que fazê-lo à mão não funciona. Depois, **o que é o `make`** e a **anatomia de uma regra**. A parte central explica **como o `make` decide** o que refazer (o *grafo* e as *datas*) e acompanha **um projeto pequeno passo a passo**, com a saída real de cada situação. Só então entram **variáveis**, **regras de padrão**, **`.PHONY`**, o problema dos **cabeçalhos** e a **estrutura de um projeto de verdade** (`src/`, `include/`, `build/`).

---

#  1. O que é "build"

> 💡 **Build (construção):** o conjunto de passos que transforma o **código-fonte** (`.c`, `.h`) no **programa pronto** (o executável ou a biblioteca). Em C, são as fases que já vimos em [[Fases da Compilação]]: **pré-processar → compilar → montar** (cada `.c` vira um `.o`) e depois **linkar** (os `.o` viram um executável).

Pense numa **cozinha**: o prato final (o executável) é feito de várias **preparações** intermediárias (os `.o`), e cada uma depende de **ingredientes** (os `.c` e `.h`). Se você trocou **só o tempero** de um molho, não precisa refazer o prato inteiro: refaz **aquele molho** e **remonta** o prato. O `make` é o **chef** que sabe, olhando a lista de pedidos, **o que precisa ser refeito**.

---

# 2. O problema: compilar à mão não escala

Um projeto com 3 arquivos já exige uma sequência de comandos:

```
gcc -std=c17 -Wall -Wextra -Iinclude -c src/main.c       -o build/main.o
gcc -std=c17 -Wall -Wextra -Iinclude -c src/matematica.c -o build/matematica.o
gcc -std=c17 -Wall -Wextra -Iinclude -c src/util.c       -o build/util.o
gcc build/main.o build/matematica.o build/util.o -o app
```

Isso traz **três dores**:

| Dor | Por quê |
|---|---|
| **Digitar tudo de novo** | com 200 arquivos, é impraticável (e fácil de errar) |
| **Recompilar demais** | mudou **uma linha** de um `.c` e recompilou os 200? Em projetos grandes, são minutos ou horas |
| **Recompilar de menos** | mudou um `.h` e esqueceu de recompilar os `.c` que o incluem: o programa roda com **código velho** ([[Arquivos de Cabeçalho em C]]) |

O que queremos é **um comando só** (`make`) que refaça **exatamente o necessário**: nem mais, nem menos.

---

# 🧠 3. O que é o `make`

> 💡 **`make`:** um programa que lê um arquivo chamado **`Makefile`**, onde você descreve **o que depende de quê** e **como construir cada coisa**. Ao rodar `make`, ele compara as **datas de modificação** dos arquivos e executa **só os comandos** dos itens que estão **desatualizados**.

Três ideias para guardar:

1. **Você descreve, o `make` decide.** Em vez de escrever "faça A, depois B, depois C", você escreve "**A depende de B e C**, e assim se constrói A". A **ordem** e o **que pular** são deduzidos.
2. **O `make` não entende C.** Ele não sabe o que é `#include` nem `gcc`: só sabe **rodar comandos de shell** e **comparar datas**. Por isso serve para **qualquer** coisa que se constrói a partir de arquivos (C, documentos, imagens...).
3. **O critério é sempre a data.** Um item está **desatualizado** se **não existe** ou se **alguma dependência é mais nova** que ele.

---

# 🔬 4. Anatomia de uma regra

O `Makefile` é uma lista de **regras**. Cada regra tem **três partes**:

```make
alvo: dependência1 dependência2
	comando que constrói o alvo
```

```
   hello:  main.o  saudacao.o          ← LINHA DE DEPENDÊNCIA
   ↑        └────────┬───────┘
  ALVO          DEPENDÊNCIAS
   ⇥  gcc main.o saudacao.o -o hello   ← RECEITA (começa com TAB)
```

| Parte                              | O que é                                           | Leitura em português                       |
| ---------------------------------- | ------------------------------------------------- | ------------------------------------------ |
| **Alvo** (*target*)                | o que a regra **constrói**; geralmente um arquivo | "para ter `hello`..."                      |
| **Dependências** (*prerequisites*) | os arquivos de que o alvo **precisa**             | "...eu preciso de `main.o` e `saudacao.o`" |
| **Receita** (*recipe*)             | os comandos de shell que **produzem** o alvo      | "...e então rodo `gcc ...`"                |

> ⚠️ **A receita começa com TAB, não com espaços.** Com espaços o `make` falha com `*** missing separator. Stop.` (medido). Configure o editor para **não** trocar o TAB por espaços nos `Makefile`s.

Leia **uma regra** como a frase: **"Para construir o ALVO, preciso que as DEPENDÊNCIAS estejam prontas e atualizadas; então executo a RECEITA."**

---

# 🌳 5. Como o `make` decide: o grafo e as datas

As dependências formam uma **árvore** (mais exatamente, um **grafo**). Para o projeto de exemplo da seção 6:

```
                     hello                  ← o que queremos (executável)
                    ╱     ╲
              main.o       saudacao.o       ← objetos
              ╱    ╲        ╱      ╲
        main.c  saudacao.h  saudacao.c  saudacao.h   ← arquivos-fonte (as "folhas")
```

Quando você roda `make hello`, ele faz, **para cada alvo**, o seguinte (um **algoritmo recursivo**):

1. **Primeiro**, garante que cada **dependência** esteja atualizada (se a dependência também é alvo de outra regra, aplica este mesmo passo **nela**: de baixo para cima);
2. **Depois**, compara: o alvo **não existe**, ou **alguma dependência é mais nova** que ele? Se **sim**, **executa a receita**; se **não**, **pula**.

As "folhas" (`main.c`, `saudacao.h`...) não têm regra: são arquivos que **você** edita, e o `make` só olha a **data** deles.

## A ordem real das dependências

As dependências são visitadas **da esquerda para a direita, em profundidade**. Teste com este `Makefile`, que apenas imprime o nome de cada alvo:

```make
final: a b c
	@echo "final"
a: base
	@echo "a"
b: base
	@echo "b"
c:
	@echo "c"
base:
	@echo "base"
```

```
$ make
base
a
b
c
final
```

`final` precisa de `a`, que precisa de `base`: então `base` roda **primeiro**, depois `a`, depois `b` (a `base` **não repete**: já está pronta), `c` e, por último, `final`. **Cada alvo é construído no máximo uma vez** por execução.

---

# 🧪 6. Um projeto pequeno, passo a passo

Três arquivos: um módulo `saudacao` (`.h` + `.c`) e o `main.c` que o usa ([[Arquivos de Cabeçalho em C]]).

```c
/* saudacao.h */
#ifndef SAUDACAO_H
#define SAUDACAO_H
void saudar(const char *nome);
#endif

/* saudacao.c */
#include <stdio.h>
#include "saudacao.h"
void saudar(const char *nome) { printf("Ola, %s!\n", nome); }

/* main.c */
#include "saudacao.h"
int main(void) { saudar("Matheus"); return 0; }
```

O **Makefile** (o arquivo se chama exatamente `Makefile`, na mesma pasta):

```make
hello: main.o saudacao.o
	gcc main.o saudacao.o -o hello

main.o: main.c saudacao.h
	gcc -c main.c -o main.o

saudacao.o: saudacao.c saudacao.h
	gcc -c saudacao.c -o saudacao.o

clean:
	rm -f main.o saudacao.o hello
```

Leitura em português:

- `hello` (o executável) precisa de `main.o` e `saudacao.o`; junta-os com o *linker* (`gcc a.o b.o -o hello`);
- `main.o` precisa de `main.c` **e** de `saudacao.h` (porque `main.c` inclui esse cabeçalho); compila com `-c`;
- `saudacao.o` precisa de `saudacao.c` e de `saudacao.h`;
- `clean` é uma **ação** que apaga o que foi gerado.

## O que acontece em cada situação (saídas reais)

**1. Primeira vez** (nada existe): constrói tudo, de baixo para cima.

```
$ make
gcc -c main.c -o main.o
gcc -c saudacao.c -o saudacao.o
gcc main.o saudacao.o -o hello
$ ./hello
Ola, Matheus!
```

**2. Rodar de novo, sem mudar nada:** o `make` vê que ninguém é mais novo que seus alvos e **não faz nada**.

```
$ make
make: 'hello' is up to date.
```

**3. Editei só `saudacao.c`:** só o que **depende** dele é refeito: `saudacao.o` e depois `hello`. O `main.o` é **reaproveitado**.

```
$ touch saudacao.c && make
gcc -c saudacao.c -o saudacao.o
gcc main.o saudacao.o -o hello
```

**4. Editei o cabeçalho `saudacao.h`:** como **os dois** `.o` o listam como dependência, **os dois** são refeitos (e o `hello` também).

```
$ touch saudacao.h && make
gcc -c main.c -o main.o
gcc -c saudacao.c -o saudacao.o
gcc main.o saudacao.o -o hello
```

**5. Pedir só um alvo:** `make main.o` constrói apenas aquele item (e o que ele exige), sem mexer no resto.

```
$ touch main.c && make main.o
gcc -c main.c -o main.o
```

| O que mudou | O que o `make` refaz |
|---|---|
| nada | nada |
| `saudacao.c` | `saudacao.o` → `hello` |
| `main.c` | `main.o` → `hello` |
| `saudacao.h` | `main.o`, `saudacao.o` → `hello` |
| apaguei `hello` | só o `hello` (relinka os `.o` existentes) |

Esse é o ganho: em um projeto com milhares de arquivos, mudar **um** `.c` recompila **um** `.o` e faz **uma** linkagem.

## Como **ver** o raciocínio do `make`

| Comando | O que mostra |
|---|---|
| `make -n` | **simulação**: imprime os comandos que **executaria**, sem executar |
| `make --trace` | para cada alvo refeito, **o motivo**: `update target 'saudacao.o' due to: saudacao.c` |
| `make -d` | o **diário completo** da decisão: `Considering target file 'hello'`, `Prerequisite 'saudacao.c' is newer than target 'saudacao.o'`, `Must remake target 'saudacao.o'` |

```
$ touch saudacao.c && make --trace
Makefile:8: update target 'saudacao.o' due to: saudacao.c
gcc -c saudacao.c -o saudacao.o
Makefile:2: update target 'hello' due to: main.o saudacao.o
gcc main.o saudacao.o -o hello
```

Quando o `make` fizer algo inesperado (ou **não** fizer o esperado), comece por `make -n` e `make --trace`.

---

# 📦 7. Variáveis: não repetir

No exemplo, `gcc` e as flags aparecem várias vezes. Se você quiser trocar `-c` por `-c -Wall -O2`, teria que editar cada linha. Para isso existem **variáveis**:

```make
CC     = gcc
CFLAGS = -Wall -Wextra -O2

main.o: main.c saudacao.h
	$(CC) $(CFLAGS) -c main.c -o main.o
```

Usa-se `$(NOME)` (ou `${NOME}`) para **ler** a variável. Os nomes abaixo são **convenção** (e as regras embutidas do `make` os usam):

| Variável | Para quê | Exemplo |
|---|---|---|
| `CC` | o compilador | `gcc`, `clang`, `arm-none-eabi-gcc` |
| `CFLAGS` | flags da **compilação** | `-std=c17 -Wall -Wextra -O2 -Iinclude -DDEBUG` |
| `LDFLAGS` | flags do ***linker*** | `-Llib` |
| `LDLIBS` | bibliotecas a linkar | `-lm -lvetor` ([[Bibliotecas Estáticas e Dinâmicas em C]]) |

## Os quatro jeitos de atribuir

```make
A  = $(B)          # "=": o valor é calculado QUANDO a variável é USADA (preguiçoso)
B  = 1
C := $(B)          # ":=": o valor é calculado AGORA, na linha (imediato)
B  = 2
D ?= padrao        # "?=": só atribui SE ainda não tiver valor (permite sobrescrever de fora)
CFLAGS = -Wall
CFLAGS += -O2      # "+=": ACRESCENTA ao valor existente
```

Resultado medido ao imprimir: `A=2  C=1  D=padrao  CFLAGS=-Wall -O2`.

- `A` vale **2** (e não 1): com `=`, a expansão de `$(B)` só acontece **quando `A` é usada**, e naquele momento `B` já era `2`;
- `C` vale **1**: com `:=` foi calculada **na hora**;
- `D` tem `padrao`, mas com `make D=cli` passa a valer `cli`: o valor dado **na linha de comando** tem **prioridade** sobre o `Makefile`.

> 💡 **Na dúvida, use `:=`**: o comportamento é o mesmo que o das variáveis de uma linguagem comum. Use `=` quando a variável precisar ver valores definidos **depois**.

Um detalhe: para o shell receber um `$` literal (como em `$HOME`), escreva **`$$HOME`** no `Makefile`, porque o `make` usa o `$` para as suas próprias variáveis.

---

# ✨ 8. Variáveis automáticas e regras de padrão

As três receitas de `.o` do exemplo são **iguais**, trocando só o nome. O `make` permite escrever **uma regra para todas**, com duas ferramentas.

## Variáveis automáticas

Dentro de uma receita, o `make` preenche sozinho:

| Variável | Significa | Na regra `main.o: main.c saudacao.h` |
|---|---|---|
| **`$@`** | o **alvo** | `main.o` |
| **`$<`** | a **primeira** dependência | `main.c` |
| **`$^`** | **todas** as dependências (sem repetir) | `main.c saudacao.h` |

## Regra de padrão (`%`)

O `%` é um **curinga** que casa com o mesmo trecho nos dois lados:

```make
%.o: %.c saudacao.h
	gcc -c $< -o $@
```

Leitura: "**qualquer** `X.o` se constrói a partir de `X.c` (e de `saudacao.h`) com `gcc -c X.c -o X.o`". Com isso, o `Makefile` inteiro encolhe:

```make
hello: main.o saudacao.o
	gcc $^ -o $@

%.o: %.c saudacao.h
	gcc -c $< -o $@
```

Testado: mesmo resultado (compila os dois `.o`, linka e, ao alterar `saudacao.h`, recompila ambos). Adicionar `util.o` à lista de dependências de `hello` já basta: a regra de padrão cuida do resto.

> 💡 O `make` já traz **regras embutidas** para C: num diretório com `prog.c` e **sem `Makefile`**, `make prog` executa `cc prog.c -o prog` (medido). É por isso que `CC`, `CFLAGS`, `LDFLAGS` e `LDLIBS` têm esses nomes.

---

# 🎭 9. Alvos que são ações: `.PHONY`

`clean` não gera um arquivo chamado `clean`: é uma **ação** (limpar). Mas o `make` **pensa** que todo alvo é um arquivo. Se existir um arquivo chamado `clean` na pasta, ele acha que "o alvo está atualizado" e **não executa** a receita (medido: `make: 'clean' is up to date.`). A solução é avisar:

```make
.PHONY: all clean run
```

> 💡 **`.PHONY` (alvo "falso"):** marca alvos que **não são arquivos**, e portanto **sempre** executam a receita.

Convenções de nomes e o **alvo padrão**:

| Alvo | Para quê |
|---|---|
| **`all`** | construir tudo; por convenção, o **primeiro** alvo |
| **`clean`** | apagar os arquivos gerados (`.o`, executáveis) |
| **`run`** | construir e executar |
| **`test`** | construir e rodar os testes |

O **primeiro alvo** do arquivo é o **padrão**: é o que `make` (sem argumentos) constrói. Por isso se põe `all` no topo.

---

# 🐛 10. O bug dos cabeçalhos esquecidos

Na seção 6, os `.o` listavam `saudacao.h` **à mão**. Se você esquecer de listar um `.h`, acontece o pior erro de `make`:

```make
main.o: main.c                  # esqueci o saudacao.h
	gcc -c main.c -o main.o
```

```
$ touch saudacao.h
$ make
make: 'hello' is up to date.        ← o make não percebeu que o cabeçalho mudou!
```

O `main.o` continua sendo **o antigo**, compilado com a versão **velha** do cabeçalho, enquanto o resto usa a nova: o programa roda com declarações **divergentes** (tamanhos de `struct`, assinaturas de funções), um bug de **execução** muito difícil de achar.

Manter essa lista na mão num projeto grande é inviável. **O próprio `gcc` gera a lista certa**, com a opção **`-MMD -MP`**:

```
$ gcc -MMD -MP -c main.c -o build/main.o
```

Além do `.o`, ele cria um arquivo **`build/main.d`** (de *dependências*) com o conteúdo:

```make
build/main.o: main.c include/saudacao.h
include/saudacao.h:
```

É **um pedaço de Makefile** que lista **todos os cabeçalhos do projeto** que `main.c` inclui, direta ou indiretamente. O `Makefile` principal apenas **inclui** esses arquivos com `-include $(DEP)`, e as dependências ficam **sempre corretas**:

| Opção | O que faz |
|---|---|
| `-MMD` | gera o `.d` junto da compilação, listando só os cabeçalhos **do projeto** (ignora os do sistema, como `<stdio.h>`) |
| `-MP` | adiciona uma regra **vazia** para cada `.h` (a 2ª linha acima), para que **apagar/renomear** um cabeçalho não quebre o `make` (`No rule to make target`) |
| `-include arquivo` | inclui o arquivo **sem reclamar** se ele não existir (na 1ª execução os `.d` ainda não existem) |

---

# 🏗️ 11. A estrutura de um projeto de verdade

Projetos reais separam **código-fonte**, **cabeçalhos públicos** e **arquivos gerados**:

```
projeto/
├── Makefile
├── include/            ← cabeçalhos (.h): a interface
│   └── matematica.h
├── src/                ← código-fonte (.c)
│   ├── main.c
│   ├── matematica.c
│   └── util.c
└── build/              ← arquivos GERADOS (.o, .d): pode apagar à vontade
```

Manter os arquivos gerados em `build/` deixa as pastas de código **limpas**, e o `clean` vira `rm -rf build app`. (Esse `build/` costuma ficar no `.gitignore`: não se versiona o que se pode regerar.)

## O `Makefile` completo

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

## Lendo, bloco a bloco

| Trecho | O que faz |
|---|---|
| `CC`, `CFLAGS`, `LDFLAGS`, `LDLIBS` | as **variáveis** convencionais (seção 7); `-Iinclude` ensina o `gcc` a achar os `.h` |
| `SRC = $(wildcard src/*.c)` | `wildcard` **lista os arquivos** que casam com o padrão: um `.c` novo em `src/` entra **sozinho** |
| `OBJ = $(SRC:src/%.c=build/%.o)` | **substituição**: troca `src/x.c` por `build/x.o` em cada nome |
| `DEP = $(OBJ:.o=.d)` | troca `.o` por `.d` |
| `all: $(BIN)` | alvo padrão: constrói o executável |
| `$(BIN): $(OBJ)` | o executável depende de **todos** os `.o` e **linka** (`$^` = todos os `.o`; **`$(LDLIBS)` depois**, por causa da ordem do *linker*) |
| `build/%.o: src/%.c \| build` | **regra de padrão**: cada `.o` vem do seu `.c`; o `\| build` é uma dependência **só de ordem** (a pasta precisa **existir** antes, mas mudar a pasta não obriga a recompilar tudo) |
| `-MMD -MP` | gera os `.d` (seção 10) |
| `build:` | cria a pasta `build` |
| `-include $(DEP)` | carrega as dependências de cabeçalhos |

## Saída real do dia a dia

```
$ make
mkdir -p build
gcc -std=c17 -Wall -Wextra -Iinclude -MMD -MP -c src/main.c -o build/main.o
gcc -std=c17 -Wall -Wextra -Iinclude -MMD -MP -c src/matematica.c -o build/matematica.o
gcc -std=c17 -Wall -Wextra -Iinclude -MMD -MP -c src/util.c -o build/util.o
gcc  build/main.o build/matematica.o build/util.o  -o app

$ make
make: Nothing to be done for 'all'.

$ touch src/util.c && make                     # só um .c mudou
gcc ... -c src/util.c -o build/util.o
gcc  build/main.o build/matematica.o build/util.o  -o app

$ touch include/matematica.h && make           # o cabeçalho mudou: os 3 que o incluem são refeitos
(3 compilações + linkagem)
```

---

# 🎛️ 12. Opções úteis da linha de comando

| Comando | Efeito |
|---|---|
| `make` | constrói o **primeiro** alvo (`all`) |
| `make clean`, `make run` | constrói um alvo específico |
| `make -n` | **simula**: mostra os comandos sem executar |
| `make --trace` / `make -d` | explica **por que** cada alvo é refeito (`-d` com todos os detalhes) |
| `make -j4` | executa **até 4 tarefas em paralelo** (`make -j$(nproc)` usa todos os núcleos); os `.c` independentes compilam ao mesmo tempo |
| `make -B` | **força** refazer tudo |
| `make -s` | silencioso (não imprime os comandos) |
| `make -k` | continua nos outros alvos mesmo após um erro |
| `make VAR=valor` | **sobrescreve** uma variável (`make CFLAGS="-O2"`: atenção, substitui o valor **inteiro**) |
| `make -f arquivo` | usa outro arquivo no lugar de `Makefile` |

## *Debug* × *release* com uma variável

```make
debug:   CFLAGS += -g -O0 -DDEBUG
release: CFLAGS += -O2 -DNDEBUG
debug release: all
```

Usa `-D` do [[Pré-processador em C]] para ligar/desligar `assert` e *logs*; os sanitizadores de [[Erros Clássicos de Memória em C]] entram do mesmo jeito: `make CFLAGS+="-fsanitize=address,undefined"`.

## Biblioteca no `Makefile`

```make
libvetor.a: build/media.o build/maximo.o
	ar rcs $@ $^
```

O alvo depende dos `.o` e a receita usa o `ar` como em [[Bibliotecas Estáticas e Dinâmicas em C]].

---

# 🧯 13. Erros comuns

| Erro | Mensagem / efeito | Causa | Correção |
|---|---|---|---|
| Espaços no lugar do **TAB** | `*** missing separator. Stop.` | receita sem TAB | TAB no início da receita |
| `.h` fora das dependências | `make: 'hello' is up to date.` mesmo após mudar o `.h` | o `.o` não depende do `.h` | `-MMD -MP` e `-include $(DEP)` |
| Esquecer `.PHONY` | `make: 'clean' is up to date.` | existe um arquivo `clean` | `.PHONY: clean` |
| Pedir um alvo que não existe | `No rule to make target 'clean'.  Stop.` | não há regra com esse nome | conferir o nome do alvo |
| Um comando da receita falha | `make: *** [Makefile:2: a] Error 1` | o `make` **para** no primeiro erro (e os comandos seguintes **não** rodam) | corrigir o comando (ou `-k`, ou prefixo `-` no comando) |
| Pasta `build` inexistente | `No such file or directory` ao gerar o `.o` | ninguém criou a pasta | `\| build` com `mkdir -p build` |
| `cd` numa linha e comando na seguinte | o `cd` "some" | **cada linha da receita roda num shell novo** | `cd dir && comando` na **mesma** linha |
| Variável sobrescrita sem querer | perdeu `-Wall` | `make CFLAGS=...` substitui tudo | usar `CFLAGS +=` no arquivo, ou passar só o extra |
| Biblioteca antes dos objetos | `undefined reference` | ordem do *linker* | `$^ $(LDLIBS)`: `.o` primeiro, `-l` depois |
| `-include` sem o `-` | erro na 1ª execução | os `.d` ainda não existem | `-include $(DEP)` |
| `wildcard` pegando `.c` demais | arquivos de teste entram no binário | padrão abrangente | pastas separadas (`src/`, `tests/`) |
| `$HOME` no `Makefile` vazio | o `make` tentou expandir | `$` é do `make` | `$$HOME` |

---

# 🧭 14. Para além do Make

| Ferramenta | Para que serve |
|---|---|
| **GNU Make** | o clássico, simples e onipresente (o que vimos) |
| **CMake** | **gera** `Makefile`s (ou projetos de outras ferramentas) a partir de uma descrição portável; muito usado em C/C++ |
| **Meson + Ninja** | sistema moderno e **rápido**; o Ninja é um "make" mínimo para builds enormes |
| **Autotools** (`./configure && make`) | detecta recursos da máquina; comum em pacotes Unix antigos |
| **PlatformIO / Arduino / ESP-IDF** | sistemas de build para **microcontroladores**, que por baixo usam compilador cruzado e `make`/`ninja` ([[O Compilador]]) |

Todas fazem o **mesmo trabalho**: montar o **grafo de dependências** e recompilar **só o necessário**. Entender o `Makefile` simples facilita ler qualquer uma delas.

---

# ✅ Resumo do Conceito

- **Build** = transformar fontes (`.c`, `.h`) em programa (`.o` → executável); à mão, repete comandos, recompila demais ou **de menos**
- **`make`** lê um **`Makefile`** com **regras** `alvo: dependências` + **receita** (comandos, iniciados por **TAB**) e refaz **só o desatualizado**: o alvo **não existe** ou **alguma dependência é mais nova**
- As dependências formam um **grafo** percorrido **de baixo para cima**, da esquerda para a direita; cada alvo é construído **uma vez** por execução
- **Exemplo `hello`:** mudar `saudacao.c` refaz `saudacao.o` e `hello`; mudar `saudacao.h` refaz **os dois** `.o` e o `hello`; nada mudou → `'hello' is up to date`
- **Depurar:** `make -n` (simula), `make --trace` (mostra o motivo), `make -d` (diário completo)
- **Variáveis:** `CC`, `CFLAGS`, `LDFLAGS`, `LDLIBS`; `=` (preguiçoso), `:=` (imediato), `?=` (só se vazio), `+=` (acrescenta); `$(VAR)` para usar
- **Automáticas:** `$@` alvo, `$<` 1ª dependência, `$^` todas; **regra de padrão** `%.o: %.c`; `$(wildcard)` e `$(SRC:.c=.o)`
- **`.PHONY`** para alvos-ação (`all`, `clean`, `run`); o **1º alvo** é o padrão
- **Cabeçalhos esquecidos** são o bug mais traiçoeiro: resolva com **`gcc -MMD -MP`** + **`-include $(DEP)`**
- **Estrutura:** `src/` (fontes), `include/` (cabeçalhos), `build/` (gerados, no `.gitignore`); `-j` compila em paralelo; alternativas: CMake, Meson/Ninja

---

# 🔗 Conexões com outras anotações

- [[Arquivos de Cabeçalho em C]] — por que o `.h` precisa estar nas dependências do `.o`
- [[Bibliotecas Estáticas e Dinâmicas em C]] — `ar`, `-L`, `-l` e a ordem dos argumentos no `Makefile`
- [[static, extern e Linkagem em C]] — o que a linkagem faz com os `.o`
- [[Pré-processador em C]] — `-D` e `-I` em `CFLAGS`, `NDEBUG`
- [[Fases da Compilação]] — as fases que o `make` automatiza (`-c` compila, o último `gcc` linka)
- [[O Compilador]] — flags de otimização, `-Wall` e compilação cruzada
- [[Erros Clássicos de Memória em C]] — ASan/UBSan nas flags de build
- [[Convenções e Estilo]] — organização de pastas e flags de aviso
- [[Arquivos de Cabeçalho e o Modelo de Execução]] — o papel do `make` em grandes projetos (visão do Tanenbaum)
