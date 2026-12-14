# Winple Player 3.0.0

## Novidades

- **Colabore com o Winple Player:** novo item no menu Ajuda, que abre a página de colaboração do projeto no navegador. O Winple continua gratuito e não mostra nenhum pedido ou lembrete: o convite fica só nesse item do menu e numa frase no fim da janela de novidades.
- **Instalação Padrão ou Personalizada:** o instalador agora pergunta o tipo de instalação.
  - A **Padrão** instala tudo e substitui o que já existe, como antes, e passa a atualizar também os plugins que acompanham o Winple.
  - A **Personalizada** mostra a lista desmarcada para você marcar o que deseja instalar: o soundfont, os plugins, a parte de vídeos e o 7-Zip (que abre compactados RAR e 7z). O que ficar desmarcado não é mexido. O Winple Player em si é sempre instalado.
  - A escolha fica guardada, e as atualizações por dentro do programa a respeitam.
  - **Importante:** quem vem da versão 2.x ainda não tem escolha guardada, e a primeira atualização vai pelo tipo Padrão. Para usar a Personalizada, instale a 3.0.0 uma vez com o instalador baixado desta página.
- **Cópia portátil:** como ela não passa pela tela do instalador, a escolha fica nas Preferências, seção Geral, em quatro caixas que só aparecem no portátil: substituir o soundfont, os plugins, a parte de vídeos e o 7-Zip ao atualizar. Todas vêm marcadas; o que ficar desmarcado não é mexido nas atualizações seguintes.
  - **Atenção:** a atualização para a 3.0.0 ainda é feita pela versão anterior, que não conhece essas caixas, e substitui tudo. Quem mexeu nos plugins ou no soundfont deve copiar as pastas plugins e soundfonts para outro lugar antes de atualizar e devolvê-las depois.

## Correções

- **Favoritar a rádio que está tocando (Ctrl+Shift+F):** o nome agora vem preenchido também quando a rádio foi aberta por uma lista .m3u ou .pls, usando o nome escrito na lista. Sem nome na lista, vale o nome que o servidor da rádio manda, agora também nos formatos menos comuns; sem nenhum, o endereço do servidor, para o campo nunca vir vazio. E, se a rádio já estiver nas favoritas, a janela avisa, em vez de abrir vazia sem explicação.
- **Arquivo que não existe mais:** quando uma música ou vídeo da lista foi renomeado, movido ou apagado, ou veio com o nome errado numa lista .m3u (o DOSVOX, por exemplo, apaga o apóstrofo curvo de alguns nomes), o programa agora avisa "Arquivo não encontrado" e pula para a próxima, em vez de dizer que não consegue reproduzir.
- **Rádio sem internet:** quando a rádio não conecta porque a internet caiu, o aviso agora é "Não foi possível conectar à rádio. Verifique sua conexão com a internet.", em vez de "esse tipo de arquivo não é suportado".
- **Avançar e retroceder durante o crossfade:** trocar de música (B, Z) e logo usar as setas, Home, End, Ctrl+T ou um clique na barra de progresso agora age na música que está entrando. Antes, o pulo ia para a música anterior, que ainda estava sumindo, e parecia que a seta não funcionava. O T também passa a falar o tempo da música nova.

As novidades das versões anteriores podem ser vistas no próprio programa, com **Shift+F1**.

## Como instalar / atualizar

Quem está na versão 2.0.4 ou mais nova recebe esta atualização por dentro do programa: basta responder "Sim, baixar e instalar" no aviso de versão nova.

Quem está numa versão anterior baixa o **WinplePlayer_Setup_V3.0.0.exe** abaixo e executa. Ele instala por cima da versão anterior, mantendo suas configurações.
