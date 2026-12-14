# Winple Player 2.0.6

## Gravação
- Novo: Ctrl+G grava o que está tocando, em MP3: rádio, música, podcast, vídeo ou MIDI. Também fica no menu Reprodução, em Gravar.
- O tempo se escolhe numa lista, de meia em meia hora até 6 horas. Também dá para escolher "Outro tempo" e digitar os minutos, ou deixar sem limite. Ctrl+G de novo para a gravação a qualquer momento; com tempo escolhido, ela para sozinha no fim.
- A gravação sai com o equalizador e os efeitos, como você ouve, mas não depende do volume: abaixar ou tirar o som do Winple não atrapalha, e a voz do leitor de tela não entra. Se a faixa mudar, a gravação continua no mesmo arquivo.
- Os arquivos levam no nome a data, a hora e o que estava tocando, e ficam na pasta Gravações (veja "Onde o Winple guarda as coisas", abaixo). Ctrl+Shift+G, ou Reprodução, Abrir pasta de gravações, abre essa pasta.
- Nas Preferências, a seção Gravação permite escolher outra pasta para as gravações, a qualidade (64, 80, 96, 128 ou 160 kbps; o padrão é 128) e a opção "Gravar direto, sem perguntar o tempo": marcada, o Ctrl+G já começa a gravar, e a gravação só para com Ctrl+G. Se a pasta escolhida não estiver disponível, como um pendrive retirado, a gravação vai para a pasta padrão, e o programa avisa.

## Pesquisa nas listas
- Todas as listas agora têm um campo Pesquisar, acima da lista: episódios, Meus podcasts, rádios favoritas, lista de reprodução (J) e biblioteca. Alt+P vai para ele, e da lista um Shift+Tab também chega lá.
- Conforme você digita, a lista mostra só o que tem aquelas palavras no nome, e o programa fala quantos encontrou. Enter ou seta para baixo volta para a lista.
- Cada palavra é procurada separadamente, em qualquer ordem, sem diferença entre maiúsculas, minúsculas e acentos: digitando "natal especial", aparece "Especial de Natal".
- Na lista de episódios, com a pesquisa ativa, Ctrl+A marca só os episódios encontrados. Assim dá para pesquisar, marcar e baixar todos de uma vez.
- Com a pesquisa ativa, mudar a posição de uma rádio ou de um podcast fica bloqueado; é só limpar a pesquisa.

## Copiar nas listas
- Copiar agora é igual em todas as listas: Ctrl+C copia o link principal (o feed do podcast, a página do episódio ou o endereço da rádio) e Ctrl+Shift+C copia o outro link (a página do podcast ou o link do áudio do episódio).
- Nas rádios favoritas, Ctrl+C e o botão "Copiar endereço da rádio" são novos.

## Teclas que mudaram
- Alt+P agora vai para o campo Pesquisar em todas as listas. Na lista de reprodução (J) e na biblioteca, a pesquisa era Alt+B.
- Os botões de copiar das telas de podcast não têm mais letra com Alt (eram Alt+C, Alt+L e Alt+P). Use Ctrl+C e Ctrl+Shift+C, que já faziam o mesmo, ou chegue aos botões com Tab; o atalho aparece no nome de cada botão.
- Na biblioteca, o botão "Pastas da biblioteca" não tem mais o Alt+P. Ele continua na tela e no menu Biblioteca.

## Onde o Winple guarda as coisas
- Winple instalado: configurações, rádios, podcasts assinados, biblioteca e registro de diagnóstico ficam na pasta Winple Player, dentro de Roaming. Episódios baixados e gravações ficam na sua pasta Música, em Winple Player, onde quer que ela esteja, mesmo em outro disco.
- Winple portátil: tudo fica dentro da pasta do próprio programa, inclusive os episódios baixados (pasta Podcasts) e as gravações (pasta Gravações). Quem leva o Winple no pendrive leva junto o que baixou e gravou, e nada fica no computador onde foi usado.
- Os episódios que você já baixou continuam tocando de onde estão. Só os próximos downloads vão para a pasta nova.
- O registro de diagnóstico antes ficava em outra pasta, em Local. Ajuda, Abrir pasta do registro de diagnóstico já leva ao lugar novo.

## Correções
- Ao desinstalar, o Winple Player agora pergunta se você quer remover também as suas configurações: rádios favoritas, podcasts que você assina, biblioteca e preferências. A resposta padrão é Não, e aí tudo fica guardado para quando você instalar de novo. Antes, as configurações eram sempre apagadas, sem perguntar. Os episódios baixados e as gravações nunca são apagados pelo desinstalador.
