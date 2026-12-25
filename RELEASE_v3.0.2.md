# Winple Player 3.0.2

## Correções

- **Suavização também ao começar a tocar:** o X, o C e o Espaço, quando começam a tocar com tudo parado (depois do V, ou ao abrir o programa), agora fazem a música entrar subindo no mesmo tempo escolhido em "Suavização" nas Preferências, igual a pausar, parar, avançar e retroceder. Com a suavização desligada, entra direto.
- **Novos tempos de suavização:** as opções agora são 300, 550, 1000, 1500 e 2000 milissegundos, ou desligada, e o padrão voltou a ser 550, o tempo que as setas sempre usaram. Quem tinha escolhido um valor que saiu da lista passa a usar o padrão.
- **X e Home voltam ao começo com fade:** com a música tocando, o X e o Home agora voltam ao começo dela com a suavização. Antes, logo depois do pulo, o programa às vezes achava que a música não estava tocando e pulava o fade, e ela recomeçava no volume normal.
- **Fades mais naturais, como no Winamp clássico:** nos fades curtos (suavização, pausar, continuar, parar, setas, começo da música), o volume agora anda por igual em decibéis, que é como o ouvido percebe. Antes andava em linha reta, o que soava como subir de repente no começo e, ao sair, ficar alto e despencar só no fim.
- **Pular de pasta passa por todas as pastas:** o Ctrl+Shift+B e o Ctrl+Shift+Z iam direto para a última (ou para a primeira) pasta da lista, porque o Windows confundia o atalho com o Ctrl+B e o Ctrl+Z (última e primeira faixa). Agora passam por todas, na ordem. Com pastas dentro de pastas, o programa fala o caminho a partir da pasta aberta, por exemplo "1990, Rock", para não repetir só "Rock" em todos os anos.
- **Ligar e desligar plugins sem degraus:** com a música tocando, ligar ou desligar um plugin (como o PC_broadcast) fazia o som mudar em degraus, subindo e, um segundo depois, subindo de novo. Agora a mudança vale na hora e o volume se ajusta numa subida suave de um segundo.

As novidades das versões anteriores podem ser vistas no próprio programa, com **Shift+F1**.

## Como instalar / atualizar

Quem está na versão 2.0.4 ou mais nova recebe esta atualização por dentro do programa: basta responder "Sim, baixar e instalar" no aviso de versão nova.

Quem está numa versão anterior baixa o **WinplePlayer_Setup_V3.0.2.exe** abaixo e executa. Ele instala por cima da versão anterior, mantendo suas configurações.
