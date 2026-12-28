# Message Window

As mensagens todas numa janela com separadores.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Message-Window/releases/latest) · [Manual em PDF](manual/Message-Window-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Message-Window/total?label=downloads)

![Message Window](images/message-window.png)

## Instalar e usar, em resumo

1. Descarrega [`Message-Window-Quick.exe`](https://github.com/pmlgdfp/Message-Window/releases/latest/download/Message-Window-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. A janela aparece no radar. Escreve `.LFRMSG` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

A **Message Window** junta a frequência, as conversas privadas e os avisos numa só janela.

### Para que serve

- Mandar texto ao avião certo com um clique.
- Ver a amarelo o que ainda não leste.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Message-Window/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Message-Window-Quick.exe`](https://github.com/pmlgdfp/Message-Window/releases/latest/download/Message-Window-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Message-Window-Setup.exe`](https://github.com/pmlgdfp/Message-Window/releases/latest/download/Message-Window-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Message-Window.zip`](https://github.com/pmlgdfp/Message-Window/releases/latest/download/Message-Window.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Message-Window.dll`](https://github.com/pmlgdfp/Message-Window/releases/latest/download/Message-Window.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Message-Window-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **Message Window** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **Message-Window-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **Message-Window-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **Message-Window.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Linhas das definições

Só à mão. O rápido e o instalador já as juntam.

Assim a janela de mensagens recebidas do TopSky fica fechada ao abrir.

| Ficheiro | Onde | O que escrever |
|---|---|---|
| `TopSkySettingsLocal.txt` (pasta do TopSky) | No princípio | `Window_MsgIn=0` |

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Message-Window.dll**.
3. Clica em **Message Window** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **Message-Window-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **Message-Window-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **Message Window**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

## A janela

### A Message Window

![A Message Window](images/message-window-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Barra de título: arrasta-a para mudar a janela de sítio. O quadrado da direita fecha. |
| **2** | Separadores: **FREQ** (a tua frequência), **ATC** (controladores), **INFO** (avisos) e um por cada privada. |
| **3** | **+** abre uma conversa nova. |
| **4** | Amarelo é o que os outros disseram. Cinzento é teu. |
| **5** | Onde se escreve. O destinatário aparece antes do texto. |
| **6** | Puxa para mudar o tamanho. |

## Passo a passo

### Mandar uma mensagem a um avião

1. Clica no avião: no mapa, numa lista ou numa fita.
2. Escreve logo. O indicativo aparece à frente do texto.
3. Carrega em <kbd>Enter</kbd>. Vai para esse avião, na frequência.

### Falar para todos

1. Clica em **ALL**, à direita da caixa de texto.
2. Escreve e carrega em <kbd>Enter</kbd>.

### Ler para trás

1. Põe o rato em cima da janela e usa a roda.

> [!NOTE]
> A meio de uma mensagem, o destinatário só muda se clicares noutro avião.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRMSG` | Abre ou fecha a janela. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Message-Window/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Message-Window
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
