<p align="center"><img src="icone.png" width="120" alt="Robô do Chaves Bot"></p>

# Chaves Bot

Um programa para Windows que automatiza tarefas repetitivas no AQWorlds: combate, quests, coleta de itens e viagens.

**[Baixar a versão mais recente](https://github.com/chavesbot/chaves-bot/releases/latest)**

## O que você precisa

- Windows 10 ou 11, de 64 bits.
- O Artix Games Launcher instalado.

## Como instalar

1. Na página de download, baixe o arquivo `Chaves-Bot-1.0.0.zip` (o número muda a cada versão). Os arquivos "Source code" não são o programa.
2. Extraia a pasta inteira. Não abra o programa de dentro do `.zip`.
3. Abra `Chaves Bot.exe`. Mantenha a pasta `_internal` ao lado dele.
4. Na primeira vez, escolha o `Artix Games Launcher.exe` quando o bot pedir.
5. Clique em **Abrir o jogo** e entre na sua conta pelo próprio jogo.

Um botão redondo aparece em cima do jogo: ele mostra e esconde o painel.

## Antes do primeiro script

Na aba **Scripts**, em **Funções Globais**, defina as suas funções **Solo** e **Farm**. Cada uma tem um conjunto de habilidades e um equipamento. Os scripts usam essas funções para saber como o seu personagem luta.

## O que ele faz

- Scripts por passos: viajar, lutar, fazer quests, comprar, vender, guardar no banco e equipar.
- Combate com conjuntos de habilidades que você monta.
- Aceita e entrega quests, e recolhe os itens que você escolher.
- Usa boosts, poções e elixires.
- Reconecta sozinho quando a conexão cai.
- Abre mais de um bot ao mesmo tempo, cada um com o seu jogo.

## Atualizações

Quando houver uma versão nova, o bot avisa ao abrir. Feche o jogo e clique em **Atualizar**. Os seus scripts e opções continuam salvos.

## O Windows mostrou um alerta

O programa não tem assinatura digital, então o Windows ou o antivírus pode avisar que não o conhece. Baixe somente desta página. Se quiser conferir o arquivo, compare o SHA-256 dele com o que aparece na página da versão.

## Algo deu errado

- Em **Configurar**, clique em **Copiar diagnóstico** e cole o texto em uma [issue](https://github.com/chavesbot/chaves-bot/issues). Ele não leva senha nem dados da sua conta.
- Se o bot não abrir, veja o arquivo `erro.txt` na pasta `%LOCALAPPDATA%\ChavesCliente`.

## Aviso

O Chaves Bot não é feito nem aprovado pela Artix Entertainment. O uso de bots pode ir contra as regras do jogo e levar à punição da conta. Use por sua conta e risco.
