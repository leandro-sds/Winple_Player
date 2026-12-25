# Histórico de versões

> **Sobre o nome:** este programa já se chamou *LS AudioPlayer*. A
> partir da versão 1.0.0 passou a se chamar **Winple Player** — um
> nome próprio, que não depende mais das iniciais do autor. É o mesmo
> programa, recomeçando a numeração de versões do zero sob o novo nome.

## 3.0.2

- A suavização vale também para o X, o C e o Espaço quando começam a
  tocar com tudo parado, e para o X e o Home ao voltar ao começo da
  música
- Novos tempos de suavização: 300, 550, 1000, 1500 e 2000 ms, ou
  desligada; padrão 550
- Fades curtos mais naturais: o volume anda por igual em decibéis,
  como no Winamp clássico
- Pular de pasta (Ctrl+Shift+B / Ctrl+Shift+Z) passa por todas as
  pastas, na ordem, em vez de ir direto para a última ou a primeira;
  com pastas dentro de pastas, fala o caminho (ex.: "1990, Rock")
- Ligar e desligar um plugin com a música tocando não muda mais o som
  em degraus: vale na hora, com uma subida suave de um segundo

## 3.0.1

- Crossfade mais cheio: o volume das duas músicas segue uma curva que
  mantém o som cheio durante todo o cruzamento, sem afundar no meio
- Com o crossfade desligado, a troca com B, Z e afins é mais rápida:
  a anterior some num fade curto e a nova entra no volume cheio
- Nova opção "Suavização ao trocar de música, avançar, retroceder,
  pausar e parar": um tempo só, de 100 a 1500 ms ou desligada (padrão
  500), para a troca, as setas, Ctrl+T, barra de progresso, X e Home,
  pausar e continuar, e o V, que agora para com o som sumindo
- Shift+B e Shift+Z avançam e voltam 10 faixas, para teclados sem a
  parte numérica
- Ctrl+Shift+B e Ctrl+Shift+Z vão para a próxima pasta e para a pasta
  anterior da lista, falando o nome da pasta

## 3.0.0

- Novo: Ajuda, Colabore com o Winple Player, que abre a página de
  colaboração do projeto. O programa continua gratuito e não mostra
  pedidos nem lembretes
- Instalação Padrão ou Personalizada. A Padrão instala tudo e substitui
  o que já existe, e passa a atualizar também os plugins que acompanham
  o Winple. A Personalizada mostra a lista desmarcada para marcar o que
  instalar: soundfont, plugins, parte de vídeos e 7-Zip; o que fica
  desmarcado não é mexido. A escolha fica guardada e as atualizações
  por dentro do programa a respeitam
- Na cópia portátil, a mesma escolha fica nas Preferências, seção Geral,
  em quatro caixas que só aparecem no portátil
- Ctrl+Shift+F (favoritar a rádio que está tocando) preenche o nome
  também para rádios abertas por listas .m3u e .pls, usando o nome da
  lista, o nome enviado pelo servidor ou, sem nenhum, o endereço do
  servidor. Se a rádio já é favorita, a janela avisa
- Arquivo da lista que não existe mais (renomeado, movido, apagado ou
  com o nome errado numa lista .m3u): o aviso agora é "Arquivo não
  encontrado", e o programa pula para a próxima
- Rádio sem internet: o aviso agora pede para verificar a conexão, em
  vez de dizer que o tipo de arquivo não é suportado
- Setas, Home, End, Ctrl+T e a barra de progresso no meio de um
  crossfade agora agem na música que está entrando, e o T fala o tempo
  dela

## 2.0.9

- Vídeos dublados: a faixa em português é reconhecida também pelo
  idioma guardado no arquivo e por mais formas de escrever (BR, Dub,
  dublagem). Se nenhuma faixa diz que é em português, mas outra diz
  que é em inglês ou outro idioma, o Winple escolhe a que sobra. O F2
  continua trocando a faixa, e a escolha automática não passa por cima
- Com o registro de diagnóstico ligado, cada vídeo registra as faixas
  de áudio e legendas, o idioma de cada uma, qual foi escolhida e por
  quê, e também as trocas feitas pela pessoa

## 2.0.8

- Novo: Ajuda, Manual do Winple Player. Abre no navegador o manual
  completo, que vem junto com o programa e funciona sem internet
- Gravação: qualidades novas de 192, 256 e 320 kbps
- Gravação de rádio: o arquivo leva só a data, a hora e o nome da
  rádio. A qualidade vai no nome, entre parênteses, o que pode ser
  desligado nas Preferências
- Se uma atualização por dentro do programa não for concluída, o
  Winple avisa na próxima vez que abrir e oferece baixar pelo navegador
- No menu Ajuda, "Verificar arquivos do Winple" passou a usar a letra
  F, que antes repetia o V de "Verificar atualizações"

## 2.0.7

- Correção: a gravação (Ctrl+G) da 2.0.6 não funcionava porque dois
  arquivos necessários, bassenc.dll e bassenc_mp3.dll, ficaram de fora
  do instalador. A 2.0.7 traz os dois

## 2.0.6

- Novo: gravação em MP3 do que está tocando (Ctrl+G), com tempo
  escolhido numa lista ou sem limite. A gravação sai com o equalizador
  e os efeitos, não depende do volume e não pega a voz do leitor de
  tela. Ctrl+Shift+G abre a pasta de gravações. Nas Preferências,
  seção Gravação, dá para escolher a pasta, a qualidade e gravar direto,
  sem perguntar o tempo
- Novo: campo Pesquisar em todas as listas (episódios, Meus podcasts,
  rádios favoritas, lista de reprodução e biblioteca), com Alt+P. Cada
  palavra é procurada separadamente, em qualquer ordem, sem diferença
  de maiúsculas e acentos
- Copiar igual em todas as listas: Ctrl+C copia o link principal e
  Ctrl+Shift+C o outro. Nas rádios favoritas, copiar o endereço é novo
- Teclas que mudaram: a pesquisa da lista de reprodução e da biblioteca
  passou de Alt+B para Alt+P; os botões de copiar das telas de podcast
  e o botão Pastas da biblioteca perderam a letra com Alt
- No modo portátil, tudo fica na pasta do programa, inclusive episódios
  baixados e gravações. Instalado, episódios e gravações ficam na pasta
  Música, onde quer que ela esteja. O registro de diagnóstico passou a
  ficar junto das configurações
- O desinstalador pergunta se deve remover também as configurações; a
  resposta padrão é Não

## 2.0.5

- Botões de mídia: o Winple responde aos botões de fones de ouvido e
  caixas de som Bluetooth (tocar e pausar, próxima e anterior) e às
  teclas de mídia do teclado (tocar/pausar, próxima, anterior e parar),
  mesmo minimizado. No Windows 10 e 11, aparece no painel de mídia do
  Windows mostrando o que está tocando. Pode ser desligado nas
  Preferências, em "Responder aos botões de mídia"
- Novo: Arquivo, Abrir arquivo compactado (Ctrl+Alt+L). Abre ZIP, RAR,
  7z e TAR (inclusive .tar.gz, .tar.bz2 e .tar.xz) e toca as músicas e
  vídeos que estão dentro, com todos os recursos de sempre. Descompacta
  só o áudio e o vídeo, dá para cancelar, e apaga tudo quando o Winple
  fecha. Arquivos protegidos por senha ou danificados são avisados
- Abrir um compactado por engano em "Abrir lista de reprodução"
  (Ctrl+Shift+L) mostra o aviso "Para abrir arquivo compactado,
  pressione Ctrl+Alt+L"
- Quando um vídeo não toca porque falta um arquivo do VLC (em geral,
  removido pelo antivírus), o Winple diz qual arquivo falta e como
  resolver, em vez da mensagem genérica
- Novo: Ajuda, Verificar arquivos do Winple. Confere os arquivos de
  áudio e vídeo do programa e, se houver problema, copia um relatório
  para colar num e-mail ao suporte
- Novo: Preferências, Gravar registro de diagnóstico (desligado por
  padrão), que se abre por Ajuda, Abrir pasta do registro de
  diagnóstico. Substitui as duas opções de registro que existiam antes
- A cada atualização, a parte de vídeos (VLC) é instalada de novo por
  inteiro, reparando arquivos que tenham sido apagados
- Novo: Shift+F1, ou Ajuda, O que há de novo nesta versão. Depois de
  cada atualização, as novidades também aparecem sozinhas, uma vez
- "Abrir lista de reprodução" recusa arquivos que não são listas.
  Antes, abrir um arquivo assim por ali podia deixar o arquivo de
  configurações enorme e o Winple lento para abrir
- Se o arquivo de configurações estiver danificado e grande demais, o
  Winple o deixa de lado sozinho, volta às configurações padrão e
  avisa. Rádios, podcasts e biblioteca não são afetados

## 2.0.4

- O Winple Player se atualiza por dentro, sem abrir o navegador:
  respondendo "Sim, baixar e instalar", ele baixa a atualização,
  falando o andamento, confere se o arquivo chegou inteiro, instala e
  abre de novo sozinho, já atualizado. O download pode ser cancelado, e
  se falhar o programa oferece o navegador, como antes
- O Winple portátil também se atualiza por dentro, na mesma pasta,
  mantendo as configurações e sem a pergunta de permissão do Windows
  (ela só aparece se a pasta for protegida, como Arquivos de Programas)
- Como quem baixa a atualização é a versão já instalada, a chegada à
  2.0.4 ainda foi pelo navegador; da 2.0.5 em diante é tudo por dentro

## 2.0.3

- "Pular para um tempo" agora é Ctrl+T, no lugar de Ctrl+J. Os atalhos
  de tempo ficam todos na letra T: T fala o tempo, Shift+T fala o que
  está tocando e Ctrl+T pula para um tempo
- Novo atalho Ctrl+I: copia o artista e a música que estão tocando e
  fala o que copiou. Na rádio, copia só a música do momento; no
  podcast, o título do episódio e o nome do podcast. Duas vezes rápido
  copia todas as informações, o mesmo texto da janela da letra I
- O texto copiado pelo Winple (informações da música, links de
  episódios e de podcasts) continua na área de transferência mesmo
  depois de fechar o programa

## 2.0.2

- Na lista de episódios, Espaço marca e desmarca episódios, Ctrl+A
  marca todos e Ctrl+Shift+A desmarca todos. O leitor de tela fala
  "Marcado" no começo de cada um marcado
- Com episódios marcados, o botão Baixar (Alt+B) vira "Baixar 5
  marcados", por exemplo, e coloca todos na fila de uma vez, pulando os
  que já estão baixados ou na fila
- Com episódios marcados, Ctrl+C e "Copiar links dos marcados" (Alt+C)
  copiam os links de todos, um por linha; Ctrl+Shift+C e "Copiar links
  do áudio dos marcados" (Alt+L) copiam os links diretos do áudio
- Novo botão "Cancelar todos os downloads" (Alt+N), que aparece só
  enquanto há downloads em andamento ou na fila
- Downloads que falham por instabilidade do servidor são tentados de
  novo sozinhos, até 3 vezes; um download cortado no meio é percebido e
  baixado de novo
- Tocar um episódio pela internet também tenta de novo sozinho, até 3
  vezes, quando o servidor responde mal (o antigo "erro 47")
- Mensagens de erro ao baixar e tocar episódios em português claro, e
  um aviso próprio quando o arquivo do episódio não existe mais no
  servidor

## 1.1.5 a 2.0.1

Resumo das novidades destas versões (os detalhes de cada uma estão nas
notas de lançamento da época):

- Vídeos (2.0.0): MP4, MKV, AVI, MOV, WMV, WebM e outros, tocados pelo
  VLC, com o som passando pelo volume, balanço, equalizador,
  normalizador e plugins VST. Sincronia automática entre voz e imagem,
  F2 para trocar o áudio, F3 para a legenda, Alt+V para o menu Vídeo,
  F11 para tela cheia, e a opção "Preferir áudio em português nos
  vídeos"
- Biblioteca (Ctrl+M): as músicas por artista, álbum, gênero e ano,
  com busca, "Ver por", tocar tudo, fila a seguir e enfileirar. A
  primeira leitura roda em segundo plano; depois, só o que mudou
- Arquivos MIDI, com o soundfont GeneralUser GS incluído e a escolha de
  outros soundfonts nas Preferências
- Novos formatos de áudio: Opus, APE, MPC, WavPack, TTA e OptimFROG
- Lista de reprodução (J) com busca (Alt+B) e Shift+Enter para pôr a
  música na fila a seguir
- E e Shift+E enfileiram arquivos e pastas no fim da lista, sem
  interromper; no Explorer, "Enfileirar no Winple Player"
- I ou Alt+3 mostra as informações do que está tocando

## 1.1.4

- Nova opção em Preferências: "Número antes do nome da música, no
  título". Escolha entre o número da faixa gravado no arquivo (padrão),
  a posição da música na lista de reprodução (como até a versão 1.1.1)
  ou nenhum número. A mudança vale na hora, para a música que está
  tocando
- Nova opção em Preferências: "Entrada suave no começo de cada música e
  episódio". Ligada por padrão, como sempre foi; desligada, a faixa
  começa direto no volume escolhido. Os outros fades (setas, Shift+V,
  cruzamento entre faixas) não mudam
- A entrada suave ficou um pouco mais longa: 1,5 segundo (era 1,1)
- Abrir um arquivo pelo DOSVOX com o Winple Player já aberto (por
  exemplo, ouvindo uma rádio) não dá mais "não foi possível tocar": o
  DOSVOX manda só o nome do arquivo, e agora o programa completa com a
  pasta antes de abrir
- Arquivos abertos pelo Explorer ou pelo DOSVOX começam a tocar mais
  rápido: cerca de meio segundo depois do Enter, em vez de até 2
  segundos. Numa seleção grande, um arquivo que chegue atrasado entra na
  lista no lugar certo da ordem alfabética, sem interromper o que está
  tocando

## 1.1.3

- Selecionar mais de 15 arquivos no Explorer (por exemplo, com Ctrl+A)
  e apertar Enter agora abre no Winple Player; antes, o Windows abria o
  player padrão dele. O Windows permite até 100 arquivos de uma vez
  desse jeito; para mais que isso, abra a pasta ("Reproduzir pasta com
  Winple Player", Shift+L ou pastas favoritas), que não tem limite
- Vários arquivos selecionados entram todos numa lista só, em ordem
  alfabética, tanto com o programa fechado quanto já aberto. Antes,
  mesmo com poucos arquivos, só um deles chegava a tocar
- O instalador avisa o Windows das mudanças de associação de arquivos:
  não é mais preciso reiniciar o computador para valerem
- Build: a pasta Plugins, ao lado da pasta bass, é incluída no pacote e
  no instalador

## 1.1.2

Versão de revisão: o programa inteiro foi revisado em busca de falhas
antes desta versão.

- Nas músicas do computador, o número antes do nome vem da etiqueta de
  número da faixa gravada no arquivo (não mais da posição na lista), e
  o nome aparece sem a extensão (".mp3" e afins)
- Mexer no volume durante o cruzamento entre faixas não faz mais a
  faixa anterior reaparecer por um instante
- **C** ou **Espaço** depois de parar com **V** tocam de novo (antes
  diziam "Reproduzindo" e nada tocava)
- Escolher outra faixa ou rádio logo depois de **Shift+V** não faz mais
  ela parar meio segundo depois de começar
- Cruzamento entre rádios: quando a rádio nova não abre e o programa
  volta para a anterior, o título, o X e o B/Z também voltam para ela
  (antes só o som voltava); e a rádio nova não é mais aberta por outro
  caminho por cima da anterior, com as duas tocando juntas
- Lista de reprodução (J): episódios aparecem pelo título e rádios
  favoritas pelo nome, em vez do endereço de internet inteiro
- Rádios HLS fora das favoritas mostram o nome do servidor no título,
  em vez do endereço inteiro
- Depois de parar uma música, as setas, Home, End e o próprio relógio
  da barra de status não carregam mais à toa o motor de reserva do
  Windows (o que podia travar a tela por um instante)
- Uma configuração gravada com um valor inválido (arquivo editado à mão
  ou backup danificado) não impede mais o programa de abrir: vale o
  padrão daquela opção
- Importar todas as configurações não esquece mais quais episódios já
  estavam baixados neste computador
- Cancelar o Ctrl+L, ou abrir uma lista ou pasta sem nada tocável, não
  faz mais a próxima troca automática de música ser anunciada

## 1.1.1

- Listas vazias (podcasts, rádios favoritas, pastas favoritas, lista de
  reprodução) dizem o que está vazio, em vez de o leitor de tela falar
  só "indisponível"
- **Ctrl+D** na lista de episódios: o leitor de tela lê a descrição do
  episódio ali mesmo, sem abrir janela
- Plugins:
  - Enter na lista de plugins liga e desliga o plugin (antes tocava o
    som de erro do Windows); Enter nos campos de valor aplica o valor
  - Ligar ou desligar um plugin não recarrega mais os outros
  - Os plugins processam sempre depois do equalizador, dos efeitos e do
    normalizador, na ordem da lista
  - Quando um plugin não ativa, o programa diz o motivo exato, inclusive
    ao abrir uma música, em vez de só tocar o som de erro do Windows
  - Ajustes salvos de uma versão antiga de um plugin não são mais
    aplicados nos parâmetros errados depois que o plugin é atualizado
- Atualizar todos os podcasts: quem não pôde ser atualizado aparece com
  o nome e o motivo

## 1.1.0

### Podcasts (novo)

- **Meus podcasts** (Ctrl+Shift+P): cadastre podcasts pelo endereço do
  feed RSS e ouça os episódios direto da internet
- Enter num podcast busca os episódios mais recentes e avisa quantos
  são novos; a lista de episódios segue a ordem da plataforma
- O programa **lembra onde cada episódio parou** e continua dali -
  inclusive tocando pela internet, esperando o trecho chegar
- Ao terminar um episódio, segue para o próximo da lista (configurável)
- **Baixar episódios** (Alt+B) para a pasta Música\Winple Player\Podcasts,
  um de cada vez, em segundo plano; episódio baixado toca do
  computador, sem internet, com avanço e retrocesso instantâneos
- **Atualizar todos** (Alt+T): busca episódios novos de todos os
  podcasts, com andamento falado para listas grandes; podcasts que
  falharem aparecem com o nome e o motivo
- **Importar e exportar** a lista de podcasts em OPML, o formato padrão
  dos aplicativos de podcast
- **Copiar links**: endereço do feed, página do podcast, página do
  episódio e link do áudio (Ctrl+C, Ctrl+Shift+C ou botões)
- Ordem de Meus podcasts: minha ordem, nome (A a Z / Z a A), atualizados
  recentemente ou há mais tempo
- Quantidade de episódios guardados por podcast configurável (padrão:
  todos); marcar como ouvido / não ouvido; descrição do episódio

### Navegação

- **Esc volta um nível**: ouvindo um episódio, volta para a lista de
  episódios; ouvindo uma rádio favorita, volta para a lista de
  favoritas; mais um Esc volta para a janela principal, que fica limpa
- **Shift+T** fala o que está tocando

### Leitor de tela

- O NVDA não é mais interrompido a cada troca automática de música ou
  a cada música nova de uma rádio - e o NVDA+T continua lendo sempre o
  que está tocando agora
- Andar pelo que já está tocando (B, Z, Numpad, Ctrl+Z/B) é silencioso,
  igual em CD, rádios e podcasts; abrir algo novo anuncia o título na
  hora, uma vez
- Falas enxutas: sem "Pausado", "Reproduzindo", "Parado" e afins - só
  valores ajustados, modos, avisos e erros
- Sem mais "painel", "panel" e "gráfico" ao entrar na janela
- Dicas de atalho removidas das telas (estão no F1 e no manual)
- Ordem do Tab corrigida nas telas de podcasts

### Rádio

- O programa se apresenta aos servidores com o próprio nome
  (WinplePlayer), em vez de VLC
- Parar uma rádio ficou instantâneo (antes podia levar até alguns
  segundos em rádios de taxa baixa)
- Enquanto conecta, o título mostra o nome da favorita, não a URL

### Outros

- Capa do álbum anterior não fica mais presa ao abrir algo sem capa
- Fade do avanço dentro da faixa de volta ao tempo original, mais suave
- Programa mais leve: os podcasts só são carregados quando usados, e
  os arquivos de dados ficaram menores
- Preferências: log de conexões (diagnóstico), episódios guardados por
  podcast, tocar o próximo episódio ao terminar
- Instalador: pasta de plugins com permissão para o usuário, programa
  aberto após a instalação como usuário comum, aviso se o Winple
  estiver aberto durante a atualização

## 1.0.3

- O NVDA não fala mais "painel" nem "gráfico" ao voltar para a janela
- Alt+F4 fecha na hora, mesmo ouvindo rádio
- Álbuns e listas abertos pelo DOSVOX (ou pelo Explorer) substituem a
  lista atual em vez de acumular
- Fade ao avançar e retroceder na música mais curto

## 1.0.2

### Proteção contra bloqueio pelas rádios

- Corrigido laço infinito de reconexão quando o servidor aceitava e
  derrubava a conexão logo depois; agora desiste após 3 tentativas
- Limite de segurança de conexões por servidor, com aviso falado
- Servidor que recusa a conexão não recebe mais novas tentativas por
  outros caminhos
- Leitor de nome da música não fica mais consultando rádios que falharam
- X na mesma rádio não abre mais duas conexões; X repetido é ignorado
- Trocar rápido de favorita com B/Z conecta só a rádio onde você parou
- Rádio pausada por mais de 1 minuto libera a conexão

### Rádios em geral

- Rádios Shoutcast antigas abrem normalmente
- Quando uma rádio não abre, o NVDA avisa
- V enquanto uma rádio conecta cancela de verdade
- Endereço de rádio sem "http://" funciona

### Atalhos

- Ctrl+Z e Ctrl+B nas rádios favoritas (primeira e última)
- Navegação circular nas favoritas (B, Z, Numpad 1 e 3)
- B/Z não vão mais para a rádio errada depois de mover, remover ou
  importar favoritas
- Modo aleatório: Z, Numpad, Ctrl+Z e Ctrl+B voltaram a funcionar
  depois de mudar a lista
- Tecla barra (/) devolve velocidade e tom ao normal
- Volume, balanço, velocidade e tom avisam quando chegam no limite

## 1.0.1

### Rádio

- Reconexão automática **unificada**: agora rádios favoritas também
  tentam reconectar na mesma rádio (até 3 vezes, com espera crescente
  entre tentativas) antes de avançar pra próxima - antes, uma
  favorita pulava pra próxima na primeira queda, sem tentar voltar
  nela primeiro
- Reconexão configurável: opção "Tentar reconectar rádio antes de
  avançar" nas Preferências, ligada por padrão - desligando, volta a
  pular direto pro destino final assim que a rádio cair
- Proteção contra travamento quando a internet cai por completo: um
  limite total de falhas seguidas (em qualquer rádio, favorita ou
  não) faz o programa parar de vez, com um aviso único, em vez de
  ficar ciclando pelas favoritas sem parar - importante especialmente
  pra quem usa leitor de tela, já que tentativas rápidas demais em
  sequência podiam sobrecarregar o próprio NVDA
- Espera entre tentativas de reconexão agora é crescente (3s, 6s,
  12s), não fixa - mais respeitoso com os servidores das rádios, e
  reduz o risco de ser identificado como acesso automatizado

### Preferências

- Reorganizadas em duas seções: "Geral" primeiro, "Rádio" depois -
  antes as opções apareciam meio misturadas
- Corrigida a leitura pelo NVDA da opção "Tom/Velocidade": não é mais
  anunciada como se pertencesse ao grupo "Rádio"

### Desempenho

- Timer principal de atualização mais leve (1 segundo em vez de meio
  segundo) - os valores mostrados já não tinham mais resolução que
  essa, então rodar mais rápido só gastava processamento à toa
- Checagem de "outra instância tentou abrir o programa" separada num
  timer próprio, bem mais lento - antes rodava junto com o timer de
  reprodução, o tempo todo, mesmo com o programa parado
- Corrigido vazamento de memória: trocar de rádio favorita repetidas
  vezes numa sessão longa fazia a lista de reprodução crescer sem
  limite, pra sempre - agora a entrada atual é reaproveitada em vez
  de acumular

## 1.0.0

Primeira versão pública do **Winple Player**.

### Reprodução

- Toca MP3, WAV, OGG, FLAC, M4A, AAC, WMA e MPEG/MPG
- Rádios pela internet (Icecast, Shoutcast e HLS), sem cortes
- Listas de reprodução `.m3u`, `.m3u8` e `.pls` — abre e salva
- Modo aleatório que percorre todas as faixas antes de repetir,
  incluindo a primeira
- Repetir e aleatório ficam salvos entre sessões
- Volume salvo ao fechar
- Avanço automático para a próxima faixa quando uma falha, com
  proteção contra listas com várias faixas quebradas seguidas (para
  em vez de ficar tentando sem parar)
- Rádio avulsa (URL digitada, ou lista com uma única rádio) que cai
  sozinha durante a reprodução tenta reconectar na mesma URL antes de
  desistir, em vez de pular pra qualquer outra coisa - rádios
  favoritas continuam avançando pra próxima da lista normalmente,
  como sempre
- Reconhece na hora arquivos que claramente não são áudio (texto,
  manifestos de streaming de vídeo abertos por engano) - mostra um
  aviso direto, sem travar tentando
- Abrir um único arquivo pode carregar também as outras faixas da
  mesma pasta (configurável)

### Cruzamento entre faixas (crossfade)

- De 1 a 10 segundos, configurável nas Preferências
- Funciona ao avançar/retroceder manualmente (B, Z, Numpad 1/3,
  Ctrl+Z, Ctrl+B) e também na troca natural, no fim da faixa
- Equalizador/normalizador/VST/velocidade já aplicados na próxima
  faixa antes dela começar a tocar - sem salto perceptível
- Também funciona na troca de rádio (favoritas): técnica assimétrica
  - a rádio nova entra em volume cheio assim que conecta; a antiga
    desvanece suavemente só depois

### Rádios favoritas

- Cadastro com nome próprio, reordenável
- B e Z trocam entre as favoritas, como num radinho
- Exportar e importar em `.json`
- Nome da música ao vivo (metadados ICY) e nome da rádio, ambos no
  título da janela - formato "Artista - Música - Rádio - Winple
  Player", como no Winamp clássico
- Rádios em HLS tocam pela própria BASS (via `basshls.dll`), com a
  mesma confiabilidade das demais - o motor do Windows fica só como
  última reserva

### Pastas favoritas

- Cadastro de várias pastas
- Guarda o caminho, não a lista: músicas novas aparecem sozinhas

### Backup

- Exportar/importar só as rádios favoritas, num arquivo `.json`
- Exportar/importar TODAS as configurações de uma vez (preferências,
  pastas e rádios favoritas) - útil pra recuperar tudo rápido depois
  de reinstalar o programa ou trocar de computador

### Áudio

- Equalizador de três bandas (graves, médios, agudos)
- Efeitos: eco, reverberação, compressor, coro e flanger
- Normalizador de volume, com cinco intensidades
- Suporte a plugins VST 2.x, com vários simultâneos
- Velocidade e tom ajustáveis, com opção de preservar um ou o outro
- Por padrão, nada disso vale para rádio (cada uma já vem processada
  de quem transmite) - mas é configurável pra quem preferir
- Todos os ajustes ficam salvos

### Acessibilidade

- Uso completo por teclado
- Testado com NVDA
- Lista de atalhos navegável em F1
- Interface enxuta, sem avisos desnecessários
- Capa do álbum extraída dos arquivos
- Fala a porcentagem do volume ao ajustar nas setas (configurável) -
  o aviso de risco de distorção acima de 100% sempre fala, mesmo
  desligado

### Integração com o Windows

- Instalador com opções de menu de contexto e player padrão
- Instância única (configurável) - tentar abrir de novo traz a
  janela já aberta pra frente automaticamente, em vez de mostrar um
  aviso; reconectar na mesma rádio não gera mais instâncias
  sobrepostas
- Abre rápido: o motor de reserva do Windows só carrega quando
  realmente necessário, e o programa roda como uma pasta já pronta,
  sem precisar se descompactar toda vez
- Ferramenta para limpar entradas antigas do registro

### Notas técnicas

- Rádios tocam via BASS através de um proxy HTTP local, contornando
  problemas de negociação HTTPS do Windows Media Foundation com
  servidores Icecast
- A conexão com a rádio é montada manualmente (sem `urllib`), pra
  evitar bloqueio por parte de provedores que rejeitam especificamente
  esse tipo de pedido
- Arquivos locais também tocam pela BASS, para ter equalizador e
  efeitos; se a `bass.dll` faltar, volta ao motor do Windows
- Leitura de `.m3u`/`.pls` aceita UTF-8 e Latin-1, preservando acentos
  em arquivos salvos por ferramentas antigas
- Caminhos longos e com acentos tratados corretamente
