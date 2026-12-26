---
tags:
  - c
  - c/modularizacao
  - c/linkagem
  - c/bibliotecas
source: "Manual do GNU binutils (ar, nm, readelf) e do GCC/ld (-l, -L, -shared, -fPIC, -rpath, -static); ld.so(8); experimentos com gcc 13.3 em Linux x86-64"
---
# Bibliotecas Estáticas e Dinâmicas em C

📚 **Referência:** manuais do GCC, GNU `ld` e `binutils` (`ar`, `nm`, `readelf`), `ld.so(8)`; todos os comandos abaixo foram **executados** com `gcc` 13.3 em Linux x86-64 | Anterior: [[static, extern e Linkagem em C]] | Próxima: [[Make e Build em C]] | A teoria do compartilhamento em [[Bibliotecas Compartilhadas]]

> 🧭 **Como ler esta nota:** a ideia é **empacotar** vários `.o` (e seus `.h`) num único arquivo reaproveitável: uma **biblioteca**. Há **dois jeitos**: **estática** (`.a`, o código é **copiado** para o executável) e **dinâmica** (`.so`, o código fica **fora** e é carregado na execução). A nota constrói **as duas** com o mesmo código, mostra como usar (`-I`, `-L`, `-l`), os problemas clássicos (**ordem dos argumentos**, `cannot open shared object file`) e quando escolher cada uma.

---

# 📚 1. O que é uma biblioteca

> 💡 **Biblioteca (*library*):** um conjunto de funções **já compiladas**, reunidas num arquivo, para serem **reutilizadas** por vários programas sem copiar o código-fonte. Quem usa precisa de **dois** itens: o **cabeçalho** (`.h`, com as declarações: [[Arquivos de Cabeçalho em C]]) e o **arquivo da biblioteca** (`.a` ou `.so`, com o código compilado).

Você já usa uma: a **biblioteca C padrão** (`libc`), que fornece `printf`, `malloc`, `strlen`... O `gcc` a liga **sem você pedir**. As outras (matemática `libm`, *threads*, `zlib`, `sqlite`...) precisam ser **pedidas**.

|                                   | **Estática** (`.a`)                       | **Dinâmica / compartilhada** (`.so`) |
| --------------------------------- | ----------------------------------------- | ------------------------------------ |
| Nome no Linux                     | `libNOME.a` (*archive*)                   | `libNOME.so` (*shared object*)       |
| Nome no Windows                   | `.lib`                                    | `.dll`                               |
| Quando o código entra no programa | na **linkagem** (cópia)                   | na **execução** (carregamento)       |
| Tipo de arquivo                   | **arquivo de objetos** (um "zip" de `.o`) | objeto ELF independente              |

---

# 🧱 2. O exemplo: uma mini-biblioteca de vetores

Vamos criar `libvetor` com duas funções, cada uma num `.c`:

```c
/* vetor.h */
#ifndef VETOR_H
#define VETOR_H
double media(const double *v, int n);
double maximo(const double *v, int n);
#endif

/* media.c */
#include "vetor.h"
double media(const double *v, int n) { 
	double s = 0; 
	for (int i = 0; i < n; i++) 
	s += v[i]; 
	return n ? s / n : 0; 
}

/* maximo.c */
#include "vetor.h"
double maximo(const double *v, int n) { 
	double m = v[0];
	for (int i = 1; i < n; i++) 
	if (v[i] > m) m = v[i]; 
	return m; 
}

/* main.c : o PROGRAMA que usa a biblioteca */
#include <stdio.h>
#include "vetor.h"
int main(void) { double v[] = {1, 5, 3}; printf("media=%.2f\n", media(v, 3)); return 0; }
```

---

# 📦 3. Biblioteca **estática** (`.a`)

> 💡 **Biblioteca estática:** um arquivo que **empacota** vários `.o`. Na linkagem, o *linker* **copia** para o executável os `.o` de que o programa precisa. O executável final **não depende** mais do `.a`.

## Criando e usando

```
$ gcc -std=c17 -Wall -Wextra -c media.c maximo.c        # gera media.o e maximo.o
$ ar rcs libvetor.a media.o maximo.o                    # empacota
$ ar t libvetor.a                                       # lista o conteúdo
media.o
maximo.o
$ nm -A libvetor.a | grep " T "                         # funções oferecidas
libvetor.a:media.o:0000000000000000 T media
libvetor.a:maximo.o:0000000000000000 T maximo
```

`ar rcs`: **r** insere/substitui os arquivos, **c** cria o `.a` se não existir, **s** grava o **índice** de símbolos (equivale a rodar `ranlib`).

```
$ gcc -std=c17 main.c -L. -lvetor -o app_est
$ ./app_est
media=3.00
```

## As três opções que importam: `-I`, `-L`, `-l`

| Opção | Significa | Exemplo |
|---|---|---|
| **`-I dir`** | onde procurar **cabeçalhos** (`#include`) | `-I include` |
| **`-L dir`** | onde procurar **bibliotecas** | `-L .` (pasta atual), `-L lib` |
| **`-lNOME`** | linkar com a biblioteca **`libNOME`** (sem o `lib` e sem a extensão) | `-lvetor` → `libvetor.a`/`.so`; `-lm` → `libm` |

Exemplo clássico: funções de `<math.h>` vivem em `libm`, que **não** é ligada por padrão:

```
$ gcc m.c -o m
undefined reference to `sqrt'
$ gcc m.c -o m -lm          # funciona
```

## O linker copia só o que é usado

O programa só chamou `media`; olhando o executável:

```
$ nm app_est | grep -E " (media|maximo)$"
00000000000011f5 T media          ← só media entrou; maximo ficou de fora
```

O `ar` guarda os `.o` **separados** justamente para isso: o linker puxa **só os membros** que resolvem símbolos pendentes. Por isso **uma função por `.c`** é um padrão comum em bibliotecas estáticas: o programa final só carrega o que usa.

## ⚠️ A ordem dos argumentos importa

```
$ gcc -std=c17 -L. -lvetor main.c -o x
main.c:(.text+0x4f): undefined reference to `media'       ← ERRO
$ gcc -std=c17 main.c -L. -lvetor -o x                    ← certo
```

O *linker* lê a linha **da esquerda para a direita**: ao encontrar `-lvetor` **antes** de `main.c`, ainda **não havia** símbolo pendente, então ele **não puxou nada** da biblioteca. **Regra:** `.c`/`.o` primeiro, bibliotecas **depois**, e, se uma biblioteca depende de outra, a **dependente vem antes** da dependência (`-lA -lB` se A usa B).

---

# 🔗 4. Biblioteca **dinâmica** (`.so`)

> 💡 **Biblioteca dinâmica (compartilhada):** o código **fica no `.so`**, fora do executável. O executável guarda só o **nome** da biblioteca; quando o programa **inicia**, o **carregador dinâmico** (`ld.so`) procura o `.so`, carrega-o na memória e **liga** os símbolos. Vários programas **compartilham** a mesma cópia na memória ([[Bibliotecas Compartilhadas]]).

## Criando: `-fPIC` e `-shared`

```
$ gcc -std=c17 -fPIC -c media.c maximo.c           # objetos "independentes de posição"
$ gcc -shared -o libvetor.so media.o maximo.o      # monta a biblioteca dinâmica
$ file libvetor.so
libvetor.so: ELF 64-bit LSB shared object, x86-64, ... dynamically linked
```

> 💡 **`-fPIC` (*Position-Independent Code*):** gera código que funciona **em qualquer endereço de memória**. É necessário porque o `.so` pode ser carregado em **endereços diferentes** em cada programa (e cada vez que roda), e nenhum pode ser fixado antes ([[Bibliotecas Compartilhadas]], sobre relocação).

Para ver o que ela **oferece**: `nm -D --defined-only libvetor.so` lista `media` e `maximo` (a tabela de **símbolos dinâmicos**).

## Usando... e o erro mais famoso

```
$ mkdir dyn && cp libvetor.so dyn/
$ gcc -std=c17 main.c -Ldyn -lvetor -o app_din       # compila e linka: SEM ERRO
$ ./app_din
./app_din: error while loading shared libraries: libvetor.so: cannot open shared object file: No such file or directory
```

Compilou, mas **não executou**: `-L` só ajuda o **linker** em **tempo de compilação**. Na hora de **rodar**, o carregador dinâmico procura o `.so` **por conta própria**, **não** em `dyn/`. O `ldd` mostra a dependência quebrada:

```
$ ldd app_din | grep vetor
        libvetor.so => not found
```

## Como dizer onde está a biblioteca (3 formas)

| Forma                                 | Como                                                 | Quando usar                                                                          |
| ------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **`LD_LIBRARY_PATH`**                 | `LD_LIBRARY_PATH=dyn ./app_din` → `media=3.00`       | **testes** e desenvolvimento (variável de ambiente, vale só para esse comando)       |
| **`-rpath`** (embutido no executável) | `gcc ... -Wl,-rpath,'$ORIGIN/dyn'`                   | programas que carregam suas próprias bibliotecas (`$ORIGIN` = a pasta do executável) |
| **Pasta do sistema** + `ldconfig`     | copiar para `/usr/local/lib` e rodar `sudo ldconfig` | bibliotecas **instaladas** para todo o sistema                                       |

Com o `-rpath`, o executável passou a funcionar sem variável: `readelf -d app_rpath` mostra `NEEDED libvetor.so` (a dependência) e `RUNPATH $ORIGIN/dyn` (onde procurar). O `ldd` e o `LD_DEBUG=libs` ajudam a investigar o que o carregador está fazendo.

## Se existem `.a` **e** `.so` com o mesmo nome

Com `-lvetor` e **os dois** na pasta, o `gcc` **prefere o `.so`**: no teste, o `ldd` mostrou a dependência `libvetor.so` (dinâmica). Para **forçar** a estática, use `-l:libvetor.a` (nenhuma dependência dinâmica restou) ou `-static`.

## Versões: `soname`

Bibliotecas evoluem. A convenção de nomes no Linux:

```
libvetor.so.1.0      ← o arquivo real (versão completa)
libvetor.so.1        ← o "soname": a versão de INTERFACE (muda só quando quebra compatibilidade)
libvetor.so          ← o nome de desenvolvimento, usado em -lvetor
```

O `soname` é gravado com `gcc -shared -Wl,-soname,libvetor.so.1 ...` (`readelf -d` mostra `SONAME libvetor.so.1`) e o executável guarda **esse** nome em `NEEDED`: assim, atualizar de `1.0` para `1.1` **não** exige recompilar o programa, mas uma `libvetor.so.2` incompatível **coexiste** com a `.1` sem quebrar os antigos.

---

# ⚖️ 5. Estática × dinâmica: como escolher

| | **Estática** | **Dinâmica** |
|---|---|---|
| Executável | **autocontido** (não precisa de nada instalado) | precisa do `.so` no sistema |
| Tamanho do executável | maior (cópia do código) | menor |
| Atualizar a biblioteca (ex.: correção de segurança) | **recompilar** todos os programas | trocar o `.so` e **todos** se beneficiam |
| Memória | cada programa tem sua cópia | **uma só** cópia compartilhada |
| Início do programa | mais rápido (nada a ligar) | um pouco mais lento (carrega e liga) |
| Problema típico | binários grandes e duplicação | `cannot open shared object file`; "inferno de versões" |

Os tamanhos medidos aqui são quase iguais (16 072 bytes na versão estática e 16 040 na dinâmica) porque a biblioteca do exemplo é minúscula; o mesmo vale para `libc`: `gcc -static` num programa mínimo gerou um executável de **785 392 bytes** (`statically linked`), contra ~16 mil do dinâmico, pois o `printf` e o resto da `libc` foram copiados. A nota [[Fases da Compilação]] já mostrou a diferença com `ldd`.

**Regra prática:**

- **Dinâmica** é a escolha **padrão** em sistemas Linux: economiza memória e permite corrigir bibliotecas sem recompilar tudo.
- **Estática** vale a pena para **ferramentas autossuficientes** (um único binário para distribuir), contêineres mínimos, **sistemas embarcados** e quando se quer **controlar a versão exata** da dependência. Em microcontroladores (por exemplo, o ESP32 do [[MOC - Protocolos de Hardware]]), quase tudo é linkado **estaticamente** no firmware.

> 💡 Existe um terceiro modo: **carregar um `.so` em tempo de execução** por decisão do programa (`dlopen`/`dlsym`), usado em **plugins**. Aparece mais à frente, no módulo *C e o Sistema Operacional*.

---

# 🧰 6. Ferramentas de inspeção

| Comando | Para que serve |
|---|---|
| `ar t lib.a` | lista os `.o` dentro de uma estática |
| `nm -A lib.a` / `nm -D lib.so` | lista símbolos (`T` definido, `U` pendente) |
| `ldd programa` | mostra de quais `.so` o executável depende e **onde** o carregador os acha |
| `readelf -d programa` | mostra `NEEDED`, `SONAME`, `RUNPATH` |
| `LD_DEBUG=libs ./programa` | mostra o carregador **procurando** as bibliotecas |
| `ldconfig -p` | lista a cache de bibliotecas do sistema |
| `pkg-config --cflags --libs NOME` | dá as flags `-I`, `-L`, `-l` certas para bibliotecas instaladas |

`pkg-config` é a forma de não "adivinhar" as flags: `gcc main.c $(pkg-config --cflags --libs zlib) -o app`.

---

# 🧯 7. Erros comuns

| Erro | Mensagem | Causa | Correção |
|---|---|---|---|
| Biblioteca **antes** dos `.c` | `undefined reference to 'media'` | o linker leu `-l` cedo demais | `.c` primeiro, `-l` por último |
| Faltou `-l` | `undefined reference to 'sqrt'` | `libm` não é padrão | `-lm` |
| `.so` fora do caminho de execução | `cannot open shared object file` | `-L` vale só na compilação | `LD_LIBRARY_PATH`, `-rpath` ou `ldconfig` |
| `.so` sem `-fPIC` | `relocation ... can not be used when making a shared object` | código não relocável | recompilar com `-fPIC` |
| Cabeçalho não encontrado | `fatal error: vetor.h: No such file` | falta `-I` | `-I include` |
| Biblioteca não encontrada | `cannot find -lvetor` | falta `-L` ou o nome não é `libvetor.*` | `-L dir`, conferir o nome |
| Executável estático enorme | binário de ~800 KB | `-static` copia a `libc` | usar dinâmico, se possível |
| Esquecer de atualizar o `.so` em produção | comportamento antigo | carregou outra versão | `ldd` e `LD_DEBUG=libs` |
| Misturar versões incompatíveis | símbolos faltando ou travamento | `soname` ignorado | manter o `soname` e a ABI estável |
| Distribuir binário dinâmico sem as `.so` | "não roda na outra máquina" | dependência ausente | `ldd`, empacotar, ou ligar estático |

---

# ✅ Resumo do Conceito

- **Biblioteca** = código compilado reutilizável; quem a usa precisa do **`.h`** (declarações) e do **`.a`/`.so`** (código)
- **Estática (`.a`)**: criada com `ar rcs libX.a a.o b.o`; o linker **copia** só os `.o` necessários para o executável; sem dependência na execução; ordem importa (`.c` **antes** de `-l`)
- **Dinâmica (`.so`)**: `gcc -fPIC -c` + `gcc -shared`; o executável guarda só o **nome** (`NEEDED`) e o carregador (`ld.so`) a acha **na execução**; `-fPIC` gera código independente de endereço
- **`-I`** (cabeçalhos), **`-L`** (onde procurar bibliotecas na **compilação**), **`-lNOME`** (linka `libNOME`); `-lm` para `<math.h>`
- **`-L` não vale na execução**: use `LD_LIBRARY_PATH` (testes), `-Wl,-rpath,'$ORIGIN/...'` (embutido) ou instale em pasta do sistema + `ldconfig`; `ldd` mostra `not found`
- Com `.a` e `.so` iguais, o `gcc` **prefere `.so`**; `-l:libX.a` e `-static` forçam a estática; `soname` (`libX.so.1`) versiona a interface
- **Dinâmica**: menor, atualizável sem recompilar, compartilha memória; **estática**: autocontida, ideal para distribuir um binário único e para embarcados

---

# 🔗 Conexões com outras anotações

- [[Arquivos de Cabeçalho em C]] — o `.h` que acompanha a biblioteca; a interface pública
- [[static, extern e Linkagem em C]] — símbolos externos (`T`) que a biblioteca exporta e `static` para o que fica escondido
- [[Make e Build em C]] — automatizar `ar`, `-fPIC`, `-shared` e a ordem dos argumentos
- [[Fases da Compilação]] — a 4ª fase (linkagem), `ldd` e `nm`
- [[Bibliotecas Compartilhadas]] — por que compartilhar e como funciona a relocação
- [[Como C Funciona]] — carregamento do executável e do `ld.so`
- [[O Compilador]] — `gcc` como *driver* que chama `ld`
- [[Pré-processador em C]] — `-I` e `-D` na linha de comando
- *C e o Sistema Operacional* — `dlopen`/`dlsym` e plugins (módulo futuro)
- [[MOC - Protocolos de Hardware]] — firmware de microcontroladores, linkado estaticamente
