# Notas de cada versão

## 0.9.1 (01/01/2027)

### Novidades
- **Microfone na barra:** um botão de microfone, ao lado de Reproduzir na barra do visualizador, começa a gravar a narração e, durante a gravação, vira o botão de parar. Uma janela grava por vez, e o microfone das outras fica apagado até ela terminar. No 3D o botão sai da barra. ⇧⌘N e Arquivo > Gravar Narração continuam iguais.

### Correções
- **Barra do 3D em janela estreita:** às vezes as ferramentas do 3D iam todas para o menu », mesmo com espaço na barra. Agora as que cabem ficam à vista.

### Novo desde a 0.9.0
- **Isolar Vasos:** numa TOF de crânio ou numa angio-TC de qualquer região, o botão Isolar Vasos, na barra do 3D (⌥⌘V), mostra só as artérias. No primeiro clique, o Seth oferece baixar um pacote de 84 MB, e depois funciona sem internet. Precisa de um Mac com Apple Silicon.
- **Modos do 3D:** Ossos, Angio, Angio Cerebral, Angio MIP, Músculos, Pele e Pulmão. O botão com a paleta (⌥⇧⌘0) mostra o próprio exame em cada modo.
- **Mover e Tesoura no 3D:** a ferramenta Mover (Z), ou ⌘ + arrastar, move o volume. Na Tesoura, X alterna entre remover dentro e remover fora.
- **TC sem a mesa:** o 3D esconde a mesa, o apoio de cabeça, a roupa e os fios do monitor. O modo Pele mostra tudo.

### Limites conhecidos
- **Narração:** a visualização 3D e a comparação lado a lado não são gravadas.
- **Isolar Vasos e Angio Cerebral:** ramos muito finos podem sumir, e uma artéria encostada no osso ou ao lado de uma veia muito densa pode aparecer cortada. Confira nos cortes.

## 0.9.0 (01/01/2027)

### Novidades
- **Isolar Vasos:** numa TOF de crânio ou numa angio-TC de qualquer região, o botão Isolar Vasos, na barra do 3D (⌥⌘V), mostra só as artérias. Pele, osso, órgãos e veias somem. O Seth reconhece cada estrutura pela anatomia, então o osso sai mesmo onde tem a mesma densidade do contraste. O mesmo botão mostra tudo de novo. Precisa de um Mac com Apple Silicon.
- **Pacote Vasos:** no primeiro clique em Isolar Vasos, o Seth oferece baixar um pacote de 84 MB. Depois disso o recurso funciona sem internet, e essas séries já abrem no 3D só com as artérias. Ajustes > Beta também liga e desliga o recurso. Desligar apaga o pacote.
- **Modos do 3D:** Ossos, Angio, Músculos, Pele e Pulmão têm cor, brilho e sombra próprios, e Angio MIP faz a projeção de intensidade máxima. Na RM, os modos são Ressonância, Angio RM e Angio MIP. O botão com a paleta (⌥⇧⌘0) abre um painel com o próprio exame em cada modo, e ⌥⇧⌘ com 1 a 8 troca direto.
- **Angio Cerebral:** um modo do 3D que mostra os vasos de dentro do crânio, sem osso nem couro cabeludo, na TC e na RM. Funciona sem o Pacote Vasos, também em Mac com Intel.
- **Mover no 3D:** a ferramenta Mover (Z) arrasta o volume, e ⌘ + arrastar move com qualquer ferramenta. O zoom mantém no lugar o ponto sob o ponteiro.
- **Tesoura:** um controle no canto da imagem escolhe Remover Dentro, Remover Fora ou Restaurar Dentro. X alterna entre dentro e fora, mesmo no meio do traço, e a parte que vai sair fica escura enquanto você desenha.
- **TC sem a mesa:** o 3D esconde a mesa, o apoio de cabeça, a roupa e os fios do monitor. O modo Pele mostra tudo.
- **Outra série no 3D:** um clique em outra série na faixa segue no 3D com ela. Antes, o 3D continuava na série antiga.
- **Botão do MPR:** o ícone mostra três planos cruzados.

### Limites conhecidos
- **Isolar Vasos:** ramos muito finos na superfície do cérebro podem sumir, mais ainda com contraste fraco. A raiz da aorta aparece irregular junto do coração, e em algumas TOFs sobra um pedaço de artéria do couro cabeludo. Onde o contraste muito denso de uma veia escurece a artéria ao lado, como na saída do arco da aorta, a artéria aparece interrompida. Confira nos cortes.
- **Angio Cerebral:** um vaso ou aneurisma pequeno encostado na base do crânio pode aparecer cortado, e com contraste muito forte sobra osso na base. Confira nos cortes.

## 0.8.6 (27/12/2026)

### Novidades
- **Gravar Narração:** ⇧⌘N, ou Arquivo > Gravar Narração, grava a sua voz enquanto você usa o exame. O vídeo mostra a imagem ativa com zoom, janela, medidas, MPR e uma seta no lugar do ponteiro. Ao parar, ouça, corte o começo e o fim e exporte um MP4 para mandar na conversa.
- **O que fica fora da narração:** nome, ID e descrições do exame não aparecem no texto sobre a imagem nem no nome do arquivo. O Seth não tira um nome dito em voz alta, nem um que está dentro da própria imagem. O áudio fica no Mac até você enviar o vídeo.

### Correções
- **Exportar Vídeo:** a janela não pisca mais quando as imagens passam na prévia.
- **Cine de RM incompleto:** o MPR e a comparação vinculada recusam mais séries em que faltam imagens e o batimento muda de um corte para outro, em vez de juntar duas fases.
- **RM Enhanced:** quando o arquivo numera os percentuais do ciclo cardíaco, dois números diferentes contam como duas fases.

### Limites conhecidos
- **Cine de RM incompleto:** em casos raros, sobretudo sem os percentuais do ciclo cardíaco, o MPR e a comparação vinculada ainda juntam duas fases. Alguns cines completos com atrasos que oscilam vários ms são recusados no MPR.
- **Narração:** a visualização 3D e a comparação lado a lado não são gravadas.

## 0.8.5 (27/12/2026)

### Novidades
- **RM Enhanced:** o Seth separa as fases, os ecos e as imagens de magnitude e fase pelo que o arquivo informa em cada quadro, inclusive o percentual do ciclo cardíaco e do respiratório. O MPR monta uma fase por vez. Quando as informações do arquivo se contradizem, ele não abre, e o Seth diz o motivo. Cada quadro usa a própria escala de valores.
- **Imagens de pixel não quadrado** aparecem na proporção do paciente, também na prévia do Finder. As medidas em mm já usavam a escala de cada direção, e agora a forma na tela corresponde a elas.
- **Séries grandes:** uma série com milhares de imagens abre mais rápido, e um cine em H.264 roda para trás sem demora entre os quadros.

### Correções
- **Calibrar Escala:** a lista de achados e o texto copiado usam a escala calibrada enquanto a janela está aberta. O exame guarda a medida na escala do arquivo.
- **Medidas guardadas até a 0.8.4 com escala feita à mão:** na primeira abertura do exame, o Seth mede de novo com a escala do arquivo e mostra o valor antigo na lista como leitura anterior. O texto copiado leva só o valor atual. Confira essas medidas antes de usar um valor copiado de uma versão antiga.
- **Ferro e gordura no fígado:** o círculo é medido em mm também em imagens de pixel não quadrado.
- **MPR:** a série escolhida enquanto o MPR é montado continua na tela.
- **Trigger Time inválido:** um arquivo cujo tempo de disparo não é um número deixa de esconder que a série tem duas fases.

### Limite conhecido
- **Cine de RM incompleto:** quando faltam imagens e a duração do batimento muda de um corte para outro, em casos raros o MPR e a comparação vinculada ainda juntam duas fases. Isso já acontecia na 0.8.4, e a 0.8.5 recusa muitas das séries em que acontecia. Em um cine curto, de cinco a oito fases, com atrasos que oscilam alguns ms, o MPR pode recusar uma série completa.

## 0.8.4 (25/12/2026)

### Novidades
- **Exportar Vídeo:** Arquivo > Exportar Vídeo… (⌘E) grava séries do exame como vídeo MP4, para mandar pelo WhatsApp ou guardar. O comando também está no botão direito, na lista de exames e na imagem.
  - Marque as séries e corte o trecho de cada uma arrastando as pontas da faixa de miniaturas. A barra de espaço toca a prévia.
  - Escolha o sentido, da cabeça aos pés ou dos pés à cabeça, e use o mesmo em todas as séries.
  - O texto sobre as imagens e o nome do arquivo saem sem o nome e o ID do paciente. Uma descrição de exame ou de série que repete o nome ou o ID também fica de fora. Se o nome ou o ID foi digitado de outro jeito na descrição, o Seth pode não reconhecer: confira a prévia e o nome do arquivo. Também dá para mostrar tudo ou nada. Um nome gravado dentro da própria imagem, comum em ultrassom, continua lá, e o Seth avisa na janela de exportação e com o vídeo pronto quando o arquivo indica esse risco.
  - Escolha 5, 10, 15 ou 20 imagens por segundo, um vídeo com todas as séries ou um por série, e a qualidade: HD, indicada para o WhatsApp, ou Ultra HD (4K). Um cine fica na velocidade gravada no exame.
  - Com o vídeo pronto, arraste para a conversa, copie, compartilhe ou salve numa pasta.
  - Medidas, MPR, 3D e subtração não entram no vídeo.

### Correções
- **Séries com duas fases misturadas:** MPR, 3D, Lesão e escore de cálcio deixam de abrir em mais três tipos de série, e o Seth diz o motivo. São as séries em que a ordem das fases troca de um corte para outro, as que alternam duas aquisições com cortes que se sobrepõem ou sem espessura informada nos arquivos, e as que têm fases curtas intercaladas. Antes elas abriam com imagens de fases diferentes no mesmo volume. As imagens continuam abrindo normalmente.
- **Dixon e difusão:** água e gordura, magnitude e fase, e direções de difusão gravadas na mesma série são separadas no MPR, no 3D, na Lesão e no escore de cálcio, pelo que cada arquivo informa.
- **Arquivo trocado de lugar:** quando um disco volta com outra imagem no mesmo caminho, o Seth deixa de mostrá-la e de usá-la no MPR no lugar da original.
- **Abrir por Modalidade:** o nome da divisão aparece inteiro na lista, como em "3 Lado a Lado".

## 0.8.3 (25/12/2026)

### Novidades
- **Como os exames abrem:** em Ajustes > Geral, Abrir dividido em 2 quadros mostra lado a lado as duas séries com mais imagens, sem contar os localizadores, e Expandir a janela para ocupar o monitor usa toda a área livre da tela. As duas opções vêm desligadas e podem ser usadas juntas. Um exame com uma só série para ler abre em um quadro.
- **Divisão por modalidade:** Configurar por Modalidade… (⌥⇧⌘M) define a divisão de cada modalidade, como 3 lado a lado em CT e 1 quadro em CR. Ela vale no lugar da opção geral. Um exame que você já leu abre como ficou, e uma série, um achado ou um exame anterior escolhido na lista abre direto; Abrir do Início (⌥⌘R) aplica a divisão escolhida.
- **RM Enhanced (vários cortes em um só arquivo):** as distâncias saem em mm e as áreas em mm² ou cm², as linhas de referência aparecem, os cortes rolam na ordem da anatomia, e MPR, 3D, Lesão e o alinhamento com o exame anterior funcionam. Antes, o Seth não lia o espaçamento e a posição de cada corte nesse formato, e as medidas saíam em pixels. As distâncias, áreas e ângulos que você já tinha medido são recalculados com a escala do arquivo quando o exame abre. Nas séries em que você calibrou a escala à mão, os valores ficam como estavam na lista de achados. Ferro e gordura no fígado ainda não lê esse formato.

### Correções
- **Medidas que sumiam ao sair do Seth:** quem fechava um exame, abria de novo, media e saía do app podia perder a medida e o ponto onde parou. A janela fechada guardava uma cópia antiga do exame e gravava essa cópia na saída.
- **Séries com várias fases ou ecos:** MPR, 3D, Lesão e escore de cálcio usam a fase que está na tela. Antes usavam sempre a primeira. O escore pinta e soma só a fase em que você começou. A fase vem do que cada arquivo informa, inclusive o número da aquisição, também quando uma cobre menos cortes que a outra ou quando a ordem muda de um corte para outro. Quando nada no arquivo identifica a fase, vale a ordem das imagens em cada posição. Se as informações se contradizem ou não bastam, como quando imagens diferentes ocupam a mesma posição sem nada que as identifique, ou se algum arquivo não pôde ser lido para conferir, o Seth não reformata a série e diz o motivo. Alinhar Anteriores Automaticamente, em Ajustes > Beta, não vale para séries com mais de uma imagem na mesma posição, que continuam alinhadas pela posição.
- **Séries com corte faltando, distâncias irregulares ou gantry inclinado:** MPR, 3D, Lesão e escore de cálcio não abrem nessas séries, e o Seth diz o motivo. Isso inclui uma série que junta duas espessuras, mesmo próximas, como 2,5 e 3 mm, uma em que os cortes mudam de lugar para o lado, e uma em que algum arquivo não pôde ser lido. Antes elas abriam com os cortes encostados: uma régua sobre a falha saía menor, e uma lesão ou calcificação podia se juntar a outra. Na TC com gantry inclinado, em que cada corte fica deslocado para o lado em relação ao anterior, um clique da ferramenta Lesão no fundo podia medir uma lesão vizinha. As imagens continuam abrindo normalmente, com medidas no próprio corte.
- **Imagens vistas:** quando uma série recebe novas imagens ou muda de ordem, as marcas continuam nas imagens que você viu, também com o exame aberto em duas janelas.
- **Escala do MPR e do 3D:** o Seth não reformata uma série sem o tamanho do pixel, ou com tamanhos diferentes entre as imagens, e diz o motivo. Antes supunha 1 mm por pixel ou usava o tamanho da primeira imagem.
- **Rolagem sincronizada:** duas séries do mesmo plano gravadas em sentidos opostos rolam juntas no mesmo ponto do paciente.
- **Reabrir um exame dividido:** se uma das séries não existe mais, as outras abrem na imagem em que você parou.
- **Subtração:** numa série com vários arquivos de vários quadros, cada arquivo usa a própria máscara e a própria janela. Um arquivo danificado não impede a subtração dos outros.
- **Copiar e colar medidas:** uma medida colada em outro exame ou em uma imagem calibrada à mão mantém o tamanho em mm.
- **Arquivos danificados:** uma posição de corte inválida não fecha mais o app.

## 0.8.2 (23/12/2026)

### Correções
- **Pareamento com o iPhone:** o código de seis dígitos não passa mais pela rede. O Mac e o iPhone provam um ao outro que o conhecem, e quem interceptar a conexão não consegue parear. Um código errado faz o Mac mostrar outro, e depois de cinco tentativas o pareamento fecha. Na 0.8.0 e na 0.8.1, alguém que interceptasse a rede durante o pareamento poderia capturar o código.
- **Conexão com o iPhone:** cada conexão usa chaves próprias, descartadas quando ela termina. Quem gravar o tráfego e depois obtiver o segredo do pareamento não consegue abrir a gravação.
- **iPhones já pareados:** continuam valendo depois que os dois apps são atualizados. O recurso depende do Seth 2.0 para iPhone, que ainda não está na App Store. O protocolo está descrito em [getseth.app/docs/seth-link](https://getseth.app/docs/seth-link/).

## 0.8.1 (22/12/2026)

### Novidades
- **Janela por série:** cada série guarda a janela que você ajustou. Ao trocar de série e voltar, ou ao fechar o exame e reabrir, ela aparece como ficou. Redefinir Visualização (⌘R) volta a série para a janela do arquivo, e Abrir do Início (⌥⌘R) faz isso com todas as séries do exame.

### Correções
- **Mesmo exame em duas janelas do Seth:** uma medida feita em uma aparece na hora na outra, e o mesmo vale para lesões, rótulos da coluna, checklist e imagens vistas. Antes, a última janela a salvar podia apagar as medidas feitas na outra.

## 0.8.0 (12/12/2026)

### Novidades
- **Biblioteca no iPhone:** Ajustes > iPhone ganhou a opção Compartilhar a biblioteca com o Seth do iPhone, que vem desligada. Com ela ligada, o Seth do iPhone lista os exames deste Mac e baixa os que você escolher. Funciona na mesma rede e, pelo endereço do Mac, por uma VPN como o Tailscale. O recurso depende do Seth 2.0 para iPhone, que ainda não está na App Store.
- **Pareamento por código:** Parear um iPhone… mostra um código de seis dígitos por dois minutos. Só o iPhone que digitar o código passa a ver a biblioteca, e tudo o que trafega entre os dois vai cifrado. A mesma aba lista os iPhones pareados e remove o acesso de cada um.

### Correções
- **Sincronizar Rolagem:** ao ligar, os exames ficam travados nos cortes que estão na tela, e a marca do menu Comparar acompanha o estado. Planos reformatados rolam junto, e um exame anterior registrado mantém o corte escolhido quando outra série lidera.
- **Exames Philips com vírgula decimal:** abrem com o brilho certo.

## 0.7.3 (24/11/2026)

### Correções
- **RM de corpo inteiro:** quando o aparelho grava várias regiões (cabeça, tórax, abdome, pelve, coxas) numa mesma série, as imagens agora rolam uma região de cada vez, da cabeça aos pés. Antes, a série alternava um corte de cada região.

## 0.7.2 (18/11/2026)

### Correções
- **Abrir um exame no macOS 26:** no macOS 26, clicar num exame da lista com o painel de séries aberto fechava o Seth na hora. Agora o painel lê as séries normalmente.

### Beta
- A Janela Combinada saiu do Seth, junto com a tecla 5 e a chave em Ajustes > Beta.

## 0.7.1 (16/11/2026)

### Novidades
- **Janela pelo tecido:** segure ⌃ e mova o ponteiro sobre uma TC. A janela muda para o tecido que está sob o ponteiro: pulmão, partes moles, osso ou, numa TC de crânio, cérebro. Ao soltar a tecla, a janela fica. O nome do tecido aparece por um instante abaixo dos valores da janela.
- **Exportar Anonimizado (⇧⌘E):** Arquivo > Exportar Anonimizado…, na lista de exames ou no visualizador, grava cópias DICOM dos exames escolhidos com outro nome e outro ID. As datas podem ser deslocadas, mantidas ou removidas, os identificadores do exame são trocados e as tags privadas saem. Os arquivos originais não mudam. O Seth avisa quantas séries podem ter texto do paciente dentro das imagens, como em ultrassom e capturas de tela; esse texto ele não apaga.

## 0.7.0 (16/11/2026)

### Novidades
- **O exame reabre onde você parou:** ao fechar a janela ou sair do Seth, o exame guarda o layout, as séries de cada quadro, a imagem, a janela, o zoom e a rotação. Ao abrir de novo, volta igual. Visualizar > Abrir do Início (⌥⌘R) mostra o exame no arranjo padrão.
- **Medidas guardadas com o exame:** as medidas ficam nas imagens em que foram feitas e voltam quando o exame é aberto de novo. Elas ficam num arquivo do Seth, ao lado da biblioteca; os arquivos DICOM não mudam. Apagar o exame apaga as medidas dele.
- **Achados (⌥⌘F):** o botão Achados da barra lista todas as medidas do exame, com o valor, a série e a imagem de cada uma. Digite para dar um nome ao achado e clique para ir à imagem, com a janela e o zoom de quando ele foi medido. ⌥→ e ⌥← vão ao próximo achado e ao anterior.
- **Copiar Achados (⇧⌥⌘C):** copia uma linha por achado, como "Nódulo: 12,3 mm (Série 4, imagem 52)". Colada num editor de texto rico, cada linha leva um link que reabre o Seth naquela imagem, com a medida selecionada.
- **Achados na lista de exames:** o painel de séries ganhou o seletor Séries | Achados. Em Achados, um clique mostra a imagem do achado no topo do painel e um duplo clique abre o visualizador nela.
- **Imagens vistas:** uma faixa fina na borda direita de cada quadro marca as imagens da série que já ficaram na tela, separadas por janela (pulmão, partes moles, osso, cérebro). Clique ou arraste na faixa para ir a uma imagem. Visualizar > Cobertura mostra a porcentagem vista em cada janela, e Ir para a Próxima Imagem Não Vista (⌃⌥U) leva até ela. ⌃⌥C liga e desliga a faixa.
- **Paleta de Comandos (⇧⌘P):** digite ou dite o que quer, em português ou inglês, como "quatro quadros", "janela de osso", "mip 10 mm" ou "anterior ao lado", e o visualizador executa. Com a coluna rotulada, "L4" ou "L4-L5" leva todos os quadros ao nível.
- **Macros:** Visualizar > Macros > Iniciar Gravação (⌃⌥M) grava os comandos que você usar em seguida. Ao parar, dê um nome à macro. Ela roda pelo menu, pela paleta ou por uma tecla escolhida em Ajustes > Atalhos.
- **Botões 4 e 5 do mouse:** Ajustes > Atalhos > Mouse dá a cada botão qualquer comando do visualizador ou uma macro.
- **Checklist de leitura (⌃⌥K):** Visualizar > Mostrar Checklist abre a lista de itens para o tipo do exame, como TC de tórax ou RM de crânio. As marcas ficam guardadas com o exame. Ajustes > Leitura edita os itens de cada lista.
- **Aneurisma (I):** marque o colo, a ponta do domo, a maior largura do saco e o diâmetro do vaso. O Seth mostra colo, altura, largura, aspect ratio e size ratio. Fica no botão da Régua.
- **Setas trocam de série:** ← e → passam para a série anterior e a seguinte. ↑ e ↓ continuam percorrendo as imagens, e ⌥↑ e ⌥↓ continuam trocando de série.
- **Rótulos da coluna guardados:** os rótulos das vértebras ficam guardados com o exame.

### Desempenho
- Depois de dois segundos parado numa série, o Seth já decodifica as primeiras imagens da série seguinte e da série correspondente do exame anterior aberto. Trocar para elas mostra a imagem sem espera.

## 0.6.1 (15/11/2026)

### Novidades
- **Elipse (D):** a ferramenta Densidade passa a se chamar Elipse, com ícone de círculo. O rótulo mostra a área com a largura e a altura, depois média, desvio padrão, mínimo e máximo. Um clique ainda lê o valor de um pixel.
- **Centro da elipse:** uma cruz marca o centro, para traçar uma linha pelo meio.
- **Elipse a partir do centro:** com ⌥, o ponto clicado vira o centro e a elipse cresce até o cursor. Com ⇧ e ⌥, um círculo centrado no clique.
- **Perímetro:** Área, Polígono e Retângulo mostram o perímetro ao lado da área.

## 0.6.0 (15/11/2026)

### Novidades
- **Ângulo de Cobb (Y):** desenhe duas retas, como dois platôs vertebrais, e o Seth mostra o ângulo entre elas, mesmo quando não se cruzam. Fica no botão do Ângulo.
- **Estenose (N):** meça o diâmetro do vaso normal e depois o diâmetro no ponto mais estreito; o Seth mostra a estenose em porcentagem, com uma casa decimal, e os dois diâmetros. Fica no botão da Régua.
- **Copiar e colar medidas:** ⌘C guarda a medida selecionada junto com a imagem, e ⌘V cola a medida na imagem ativa, em outro nível, série ou exame. No mesmo plano ela cai no mesmo lugar do paciente; em outro plano, no centro, com o mesmo tamanho em mm.
- **Linhas de referência:** com dois ou mais quadros, cada um mostra em tracejado onde a imagem ativa o corta, como o axial atual sobre o sagital. Visualizar > Sincronizar > Linhas de Referência (⌃⌥L) liga e desliga.
- **Tags sobre a imagem:** Ajustes > Dados da Imagem escolhe tags DICOM para mostrar abaixo da data, como a idade ou o Image Comments onde algumas clínicas põem a lateralidade. Também dá para adicionar pelo inspetor de tags (⌘I), com o botão direito numa linha.
- **Círculo exato:** com ⇧, a Densidade desenha um círculo e o Retângulo, um quadrado.
- **Apagar Todas as Medidas (⌘⌫):** apaga as medidas de todas as imagens da série do quadro ativo.
- **Fechar Quadro (⌘W):** agora aparece no menu Visualizar e no botão direito.
- **Dicas das ferramentas:** cada botão da barra diz o nome, a tecla e como usar a ferramenta.
- **Rótulos da coluna:** levam um asterisco, e a imagem avisa que a contagem foi feita à mão e deve ser conferida.

## 0.5.1 (15/11/2026)

### Novidades
- **Painel de séries:** arrastar sobre a série do topo ajusta janela e nível, como no visualizador. Para a direita alarga a janela, para a esquerda estreita, para cima sobe o nível. A janela vale para todas as imagens da série enquanto ela fica no topo. Open e o duplo clique abrem o visualizador com essa janela. Passar o ponteiro sem clicar continua percorrendo as imagens.

## 0.5.0 (15/11/2026)

### Novidades
- **Painel de séries:** ao selecionar um exame, a primeira série aparece grande no topo do painel. Clique numa miniatura para levar a série ao topo; a miniatura escolhida fica com a borda na cor de destaque. Duplo clique abre a série no visualizador. Só as miniaturas rolam, e elas têm tamanho fixo: arrastar a borda do painel muda apenas a série do topo, e as miniaturas ficam centradas até caber mais uma coluna. As setas ← → passam as imagens da série do topo, com o foco na lista ou depois de clicar na imagem. O controle de tamanho das miniaturas saiu.
- **Álbuns:** criar um álbum mantém a lista onde estava, para arrastar exames para ele em seguida.

### Desempenho
- Trocar de exame ficou mais rápido. O painel lê as séries sem travar a janela: num exame de 4.364 imagens, a janela travava quase meio segundo a cada seleção.
- A lista de exames passou a ser uma tabela nativa do macOS. Trocar de exame e redimensionar a janela gastam menos tempo.
- As miniaturas e as séries lidas pelo painel ficam dentro de um limite de memória.

### Observação
- A lista guarda as colunas que você tinha escolhido. A ordem e a largura das colunas voltam ao padrão uma vez.

## 0.4.2 (15/11/2026)

### Novidades
- **Termos de uso:** na primeira abertura, o Seth mostra os termos de uso e pede que você concorde. O Seth serve para estudo, ensino e pesquisa, não tem registro na ANVISA nem na FDA como dispositivo médico e não se destina a diagnóstico primário. O texto fica em Ajuda > Termos de Uso e em Sobre o Seth, com link para a licença.

## 0.4.1 (15/11/2026)

### Ajustes
- As dicas do escore de cálcio e do fígado dizem que ⌥⌘C e ⌃⌘C copiam o resultado como texto.

## 0.4.0 (14/11/2026)

### Novidades
- **Painel de séries:** selecione um exame na lista e as séries aparecem ao lado, em miniatura. Passe o ponteiro sobre uma miniatura para percorrer as imagens. Espaço ou Ampliar mostram a série grande no topo do painel, e ← → avançam as imagens. Duplo clique abre a série no visualizador. O exame anterior do paciente aparece logo abaixo, com Comparar, que abre os dois lado a lado. O painel aparece quando há exame selecionado e some quando não há. A largura muda arrastando a borda, e o tamanho das miniaturas, no controle de baixo. Visualizar > Mostrar Painel de Séries (⌥⌘I) liga e desliga.
- **Vincular pacientes:** quando o mesmo paciente tem exames com nome escrito de outro jeito ou ID diferente, o painel sugere "Mesmo paciente?" e mostra o motivo: nomes em outra ordem, uma letra diferente, um sobrenome a menos, mesma data de nascimento. **Ver e vincular…** compara os dois cadastros lado a lado antes de confirmar. **Não é a mesma pessoa** encerra a sugestão. Arquivo > Vincular a Outro Paciente… (⌃⌘L) liga qualquer exame, com aviso quando nascimento ou sexo diferem. Depois de vinculados, os exames contam como anteriores no painel e no visualizador, a lista mostra uma corrente ao lado do nome, e a busca por um dos nomes ou IDs traz todos os exames do paciente. Desvincular Paciente (⌃⇧⌘L) e ⌘Z desfazem. Para juntar vários exames de uma vez, selecione-os na lista com ⌘-clique ou ⇧-clique e escolha Vincular como Mesmo Paciente… no menu de contexto ou em Arquivo (⌃⌘L). No visualizador, cada exame mostra o nome e o ID do próprio cadastro. O vínculo fica guardado só no Seth: os arquivos DICOM e o PACS não mudam.
- **Busca na barra lateral:** o campo de busca fica no alto da barra lateral, à esquerda, e Editar > Buscar Exames (⌘F) leva até ele.

### Desempenho
- Redimensionar a janela com o painel aberto ficou mais leve.
- As miniaturas abrem a imagem que está sob o ponteiro e leem só a que vai aparecer.

## 0.3.11 (14/11/2026)

### Novidades
- **Menu no botão direito:** clicar com o botão direito na imagem, sem arrastar, abre as ferramentas, as janelas, a projeção, o plano, girar e espelhar, o layout, a sincronização, a série anterior e a próxima, o MPR e o 3D. Arrastar com o botão direito continua dando zoom.
- **Atalhos editáveis:** em Ajustes > Atalhos, clique num atalho e aperte as teclas novas. Vale para 35 comandos do visualizador, na barra de menus, no menu do botão direito e no teclado. Um atalho já usado é recusado com o motivo, e Restaurar Padrões volta tudo.
- **Projeção e sincronização pelo teclado:** Fino, MIP, MinIP e Média em ⌃⌥1 a ⌃⌥4. Sincronizar rolagem, zoom e janela em ⌃⌥S, ⌃⌥Z e ⌃⌥W. Série anterior e próxima em ⌥↑ e ⌥↓.
- **Medidas novas:** Curva (U) mede uma linha de vários pontos. Relação (T) dá a razão entre duas linhas, como no índice cardiotorácico. Polígono (P) e Retângulo (Q) dão área, média, desvio padrão, mínimo e máximo, e a Área à mão livre passa a mostrar os mesmos valores. Curva e polígono terminam com clique duplo ou Return.
- **Calibrar Escala:** com uma régua selecionada, ⌥⌘L pede o tamanho real em mm, e as medidas da série passam a usá-lo. ⇧⌥⌘L remove a calibração.
- **Rótulos da coluna:** a ferramenta Rótulos da Coluna (J) nomeia a vértebra clicada e passa para a próxima, para os pés ou para a cabeça. O rótulo aparece em todas as séries do estudo e no MPR, nas imagens que passam por ele. ⌥⌘J desfaz e ⇧⌥⌘J limpa.

## 0.3.10 (13/11/2026)

### Novidades
- **Ferro e gordura no fígado:** a ferramenta Ferro e Gordura Hepáticos (F) mede uma RM gradiente-eco multieco, como o MRQuantif. Clique no fígado, no baço, no músculo paravertebral e no ar (ruído) para pôr círculos. O painel dá a fração de gordura (PDFF), o R2*, o T2* e a concentração de ferro por R2* e pela razão de sinal com o músculo (SIR), com o ajuste de cada círculo e a curva do sinal por eco.
- **Mapas de gordura e R2*:** pixel a pixel, sobre a imagem (⌃⌘P e ⌃⌘R).
- **Calibração do ferro:** Gandon 2025 por padrão, a fórmula dos laudos do MRQuantif, com Garbowski, Wood, Hankins, Henninger, Hernando e d'Assignies à escolha (⌃⌥⌘1 a ⌃⌥⌘6).
- **Grau de esteatose:** pela diretriz SAR (6, 17 e 22 %), pelos cortes do MRQuantif (4, 10 e 20 %) ou pelos dois, com a fonte no texto copiado (⇧⌃⌘1 a ⇧⌃⌘3).
- **Laudo:** ⌃⌘C copia a técnica, gordura, R2*, T2*, ferro e graus em texto.

## 0.3.9 (13/11/2026)

### Novidades
- **Servidores DICOM e DICOMweb:** em Ajustes > Rede, cadastre o PACS da clínica pelo AE Title, endereço e porta, ou um serviço DICOMweb pela URL. Cada servidor aparece na barra lateral, com busca por nome, ID, número de acesso, data e modalidade. ⌘D baixa o exame para a Biblioteca. O Seth também recebe os exames que os servidores da lista enviam para este Mac.
- **Remoção de osso no 3D:** a Tesoura (⌥⌘X) contorna o que sai, e o corte atravessa toda a profundidade. Remover Peça (⌥⌘P) tira com um clique o osso ligado ao ponto e mantém os vasos encostados nele. ⌘Z desfaz, Mostrar Removido tinge o que saiu, e o MIP do MPR deixa o osso removido de fora.
- **Ícone novo:** dois traços em curva no lugar do S de barras.

### Correções
- **Data do exame:** no Brasil, as datas apareciam um dia antes por causa do fuso.
- **Barra do 3D:** mostra só Janela e Girar 3D, as ferramentas que agem no volume.
- **Esc:** cada Esc fecha uma camada, na ordem: a medida em desenho, a ferramenta de remoção, o 3D, o quadro ampliado, o MPR e a tela cheia. O último volta para Janela.

## 0.3.8 (13/11/2026)

### Novidades
- **Ultrassom colorido em JPEG-LS:** os exames que mostravam "Can't Show These Images" abrem, com as imagens iguais às do original. Vale para o ultrassom obstétrico da GE Voluson e para qualquer arquivo que intercale as amostras de cor.
- **Cine gravado como vídeo:** ecocardiograma, endoscopia e cine de angiografia em MPEG-2, H.264 ou HEVC abrem no visualizador e rodam em loop, quadro a quadro, como qualquer outra série.
- **Cores de tabela e croma compartilhado:** imagens em PALETTE COLOR, comuns em Doppler antigo e medicina nuclear, e em YBR_FULL_422 aparecem com as cores certas.

## 0.3.7 (11/11/2026)

### Novidades
- **Escolher as colunas da lista:** clique com o botão direito nos títulos da lista de exames e marque o que quer ver. Há dez colunas novas: Instituição, Médico Solicitante, Número de Acesso, Idade, Sexo, Nascimento, Região, Equipamento, Hora do Exame e Séries. A escolha, a ordem e as larguras ficam guardadas.
- **Data de Adição:** a lista mostra quando cada exame entrou no Seth, com data e hora, e ordena por ela.
- **Angiografia na barra lateral:** os exames XA ganham página própria e saem de Raio-X. A página Outros sai da barra lateral.

## 0.3.6 (11/11/2026)

### Novidades
- **Giroscópio no MPR:** num plano do MPR, segure o botão parado por um instante, até o cursor virar o giroscópio, e arraste para inclinar os três planos juntos em torno do ponto pressionado. Vale também segurando sobre o cruzamento. A imagem não roda no próprio plano, e ⌘R endireita tudo.
- **Cubo de orientação:** cada plano do MPR mostra no canto um cubo com as faces do paciente (R, L, A, P, H, F). Arrastar o cubo gira os planos e clicar nele endireita.
- **MIP fino durante o giro:** com MIP, MinIP ou média ligados, os planos que estão girando mostram corte fino enquanto o botão está apertado e voltam ao slab ao soltar.
- **Espessura no vaso retificado:** na linha central do vaso, o controle de slab da barra (MIP, MinIP, média e mm) vale também para o vaso retificado.
- **Ferramenta Densidade (D):** um clique lê o HU do pixel. Arrastar desenha uma elipse com média, desvio padrão, mínimo, máximo e área.
- **Séries no MPR:** a faixa de séries fica escondida durante o MPR. Escolher outra série sai do MPR e mostra a série.

## 0.3.5 (10/11/2026)

### Novidades
- **Escore de cálcio coronariano:** na TC sem contraste, a ferramenta de escore de cálcio pinta de rosa tudo a partir de 130 HU. Escolha a artéria (TCE, DA, CX ou CD, ou ⌥⌘1 a ⌥⌘4) e clique na calcificação: ela ganha a cor da artéria em todos os cortes que alcança. O painel mostra Agatston e volume por artéria e o total, e ⌥⌘C copia o resultado para o laudo.
- **Contorno para separar ramos:** arrastar em volta de um trecho marca só o cálcio de dentro, naquele corte. Os cliques seguintes param no contorno, então contorne o TCE primeiro e depois clique na DA e na CX.
- **Guia passo a passo:** abre no primeiro uso e depois pelo "?" do painel ou por ⌥⌘/.

## 0.3.4 (09/11/2026)

### Novidades
- **Linha central do vaso na angio-TC:** com a ferramenta Linha Central do Vaso (tecla E), dois cliques dentro do vaso no MPR traçam a linha pelo centro do contraste. A tela mostra o vaso retificado, que gira com o scroll, e o corte perpendicular, que anda pelo vaso com o scroll e mede diâmetro mínimo e máximo, área e distância desde o início. A régua no vaso retificado mede comprimento ao longo do vaso.
- **Pontos de passagem:** cliques entre o início e o fim guiam a linha em trechos difíceis. ⌥⌘⌫ remove o último ponto e ⌥⌘E limpa a linha.

## 0.3.3 (07/11/2026)

### Novidades
- **JPEG-LS:** exames comprimidos em JPEG-LS abrem, como angiografias (XA) e relatórios de dose de aparelhos Philips.

### Correções
- **Série que não abre:** quando uma imagem não pode ser lida, a miniatura mostra um aviso e o visualizador diz o motivo, em vez de ficar carregando.
- **Quadros em vários fragmentos:** imagens comprimidas divididas em vários pedaços, sem tabela de posições, são remontadas corretamente.

## 0.3.2 (07/11/2026)

### Novidades
- **Mac com Intel:** o Seth agora roda também em Macs com Intel no macOS 26 Tahoe.
- **Abrir uma imagem solta:** ao abrir um .dcm pelo Finder, o Seth procura o resto do exame na pasta e oferece importar o exame inteiro.

### Correções
- **Delete na lista** apaga o exame selecionado, depois de confirmar.

## 0.3.1 (07/11/2026)

### Novidades
- **Barra de espaço no Finder:** num arquivo .dcm, o Quick Look mostra o exame grande, como uma foto, com paciente, data e descrição.
- **Abrir com o Seth:** em Ajustes > Geral > Finder, o Seth pode virar o app que abre os arquivos DICOM, no duplo clique e no botão do Quick Look.

### Desempenho
- O app ficou menor: 6,8 MB, antes 11 MB.

## 0.3.0 (07/11/2026)

O Kidicom agora se chama **Seth**, com ícone novo. Seus exames e ajustes passam sozinhos para o Seth na primeira abertura.

### Novidades
- **Atualizações automáticas:** o Seth avisa quando sai versão nova e se atualiza com um clique. Também em Seth > Procurar Atualizações…
- **Subtração digital em angiografias:** X liga e desliga, ⇧X usa o quadro na tela como máscara.
- **Tela cheia:** duplo clique numa imagem sozinha; a faixa de séries, a barra de ferramentas e os menus aparecem ao encostar o ponteiro na borda.
- **Giro com dois dedos** no trackpad, no 2D, no MPR e no 3D.
- **Atalhos:** A, C e S mostram axial, coronal e sagital; 0 a 4 aplicam as janelas; o ângulo passa para G; Tab esconde o nome do paciente.
- **Faixa de séries recolhível** (⇧⌘S) e comandos de leitura no menu Visualizar.

### Correções e desempenho
- Scroll no MPR rápido e sem pular cortes.
- Janela/nível, cine, 3D e importação muito mais leves.
- Cada medida aparece só na imagem em que foi feita.
- Na comparação, cada exame mostra a própria descrição.

### Segurança dos dados
- Antes de cada atualização, uma cópia da biblioteca é guardada. Se algo der errado, o Seth oferece restaurar.

