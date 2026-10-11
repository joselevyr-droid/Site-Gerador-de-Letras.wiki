
# CSS do GeLetra

## 1. Visão geral

O CSS do GeLetra controla a aparência e a organização visual da interface. Está dividido em conjuntos que correspondem às áreas funcionais do site:

- Estrutura geral e divisão dos painéis.
- Editor de trechos e seus controles.
- Console e cabeçalho de execução.
- Janela de configurações.
- Seletores de cores.
- Controles de fontes.
- Adaptação para telas menores.
- Estados visuais de interação, como foco, hover e clique.

As regras de aparência são aplicadas aos elementos definidos no HTML. Já as alterações que dependem das escolhas do usuário, como a troca de cor ou fonte do console, são coordenadas pelo JavaScript.

## 2. Estrutura geral da página

### `*`

Define `box-sizing: border-box` para que o cálculo das dimensões dos elementos inclua o preenchimento interno e as bordas. Isso ajuda a manter as medidas dos painéis e controles previsíveis.

### `body`

Define a base visual da página:

- Fundo escuro e texto branco.
- Fonte padrão Arial.
- Ocupação inicial de toda a largura e altura da janela.
- Organização dos painéis lado a lado com Flexbox.
- Ocultação da rolagem geral no layout de telas largas.

Essa estrutura é a base sobre a qual os painéis esquerdo e direito são posicionados.

## 3. Painel esquerdo e editor de trechos

### `.left-panel`

Define a área do editor de trechos.

Ocupa 35% da largura da página no layout de telas largas, possui fundo quase preto e uma borda à direita que separa visualmente o editor do console.

O painel limita o conteúdo ao seu espaço disponível. A rolagem dos trechos fica a cargo da área interna, em vez de movimentar o painel inteiro.

### `.popup-wrapper`

Envolve os controles e a lista de trechos. Ocupa o espaço disponível dentro do painel e impede que o conteúdo ultrapasse os seus limites.

### `.popup-area`

Define a região rolável da lista.

A área começa abaixo dos botões superiores, ocupa o restante do espaço e permite rolagem vertical, sem rolagem horizontal. A barra nativa é ocultada porque o site utiliza uma barra personalizada.

A regra `overscroll-behavior: contain` impede que a rolagem dessa região seja propagada normalmente para áreas externas.

### `.custom-scrollbar`

Define a trilha visual da barra de rolagem personalizada, posicionada à direita da lista.

Sua visibilidade e posição são ajustadas pelo JavaScript, de acordo com a quantidade de conteúdo e a posição atual da rolagem.

### `.custom-scrollbar-thumb`

Define o indicador que o usuário arrasta para navegar pela lista.

O CSS controla sua dimensão inicial, cor, formato arredondado e cursor. Os estados `:hover` e `:active` alteram sua aparência quando o usuário interage com ele.

A movimentação real do indicador e a atualização de `popupArea.scrollTop` são responsabilidade do JavaScript.

## 4. Botões de controle do editor

### `.add-button`

Estiliza o botão `+`, responsável por adicionar trechos.

Define suas dimensões, posição no topo do editor, fundo escuro, borda e alinhamento do símbolo. O estado `:hover` destaca o botão, enquanto `:active` aplica uma pequena redução visual durante o clique.

### `.remove-all-button`

Estiliza o botão `−`, responsável por remover todos os trechos.

Utiliza tons avermelhados para diferenciá-lo do botão de adição. Seus estados de interação alteram o fundo, a borda e a escala visual.

Essas regras não executam a exclusão. Elas apenas definem a apresentação do controle acionado pelo JavaScript.

## 5. Blocos de trechos

### `.lyric-item`

Controla a aparência de cada bloco criado no editor.

Define:

- Largura total da lista e altura mínima.
- Espaçamento entre blocos.
- Área interna reservada para o texto e os campos numéricos.
- Fundo escuro, borda e cantos arredondados.
- Sombra discreta.

O estado `:focus-within` altera o fundo e a borda quando algum campo dentro do bloco recebe foco. Isso permite identificar visualmente qual trecho está sendo editado.

### `.lyric-text`

Estiliza a área em que o texto do trecho é digitado.

O campo utiliza fundo transparente, texto claro, fonte Arial e espaçamento de linha de 1,5. As barras de rolagem internas são ocultadas, e o redimensionamento manual é desativado.

A altura é ajustada pelo JavaScript conforme o texto cresce. Assim, o campo pode acompanhar o conteúdo sem depender de uma rolagem interna visível.

### `.lyric-text::placeholder`

Define a cor do texto de orientação exibido antes da digitação.

### `.delete-button`

Estiliza o botão `×` de cada bloco.

Ele fica posicionado no canto superior direito do trecho, com fundo transparente e cor neutra. Ao passar o ponteiro, o fundo fica mais claro e o símbolo assume uma tonalidade avermelhada.

A exclusão do bloco é realizada pelo JavaScript.

## 6. Campos numéricos de cada trecho

### `.number-fields`

Organiza os quatro campos numéricos dentro de cada bloco.

O conjunto fica posicionado no lado direito e centralizado verticalmente. A grade distribui os quatro campos em colunas, com espaçamento uniforme.

### `.number-field`

Controla o tamanho e a aparência individual dos campos.

Define fundo escuro, texto claro, borda discreta e alinhamento central. O estado `:focus` destaca o campo ativo.

As regras `appearance` e `::-webkit-inner-spin-button` removem a apresentação nativa das setas de incremento dos campos numéricos. No HTML atual, esses campos são criados como entradas de texto, portanto essas regras servem como controle adicional da aparência.

A validação e a limitação dos valores digitados são realizadas pelo JavaScript.

## 7. Painel direito e contêiner do console

### `.right-panel`

Define a área que contém o console.

Ocupa 65% da largura no layout de telas largas, utiliza fundo escuro e centraliza o contêiner do console horizontal e verticalmente.

O preenchimento interno cria espaço entre o console e as bordas do painel.

### `.console-container`

Define o quadro que envolve o cabeçalho e o console.

Sua largura é limitada a 700 pixels ou a 90% do espaço disponível, conforme o menor valor. A proporção quadrada é mantida por `aspect-ratio: 1 / 1`.

O fundo branco, os cantos arredondados e a sombra fazem o contêiner se destacar do painel escuro. A organização em coluna mantém o cabeçalho acima da área de saída.

### `.console-header`

Organiza o título e os botões do cabeçalho.

Define a altura, o alinhamento vertical e a distribuição dos elementos nas extremidades. O texto utiliza uma cor escura para contrastar com o fundo branco do contêiner.

### `.console-title`

Agrupa visualmente o indicador de status e o título do console. Também recebe `cursor: pointer` nas regras de configurações, indicando que a área pode ser acionada para abrir a janela de personalização.

### `.status`

Define o pequeno indicador circular verde ao lado do título, incluindo o brilho ao redor.

## 8. Botões do console

### `.buttons`

Agrupa os botões do cabeçalho e define o espaçamento entre eles.

### `button`

Estabelece a aparência padrão dos botões da página, incluindo preenchimento, borda, cantos arredondados, cursor e transição visual.

Os seletores mais específicos substituem essas configurações gerais quando necessário.

### `#downloadButton`

Define o fundo cinza-claro e o texto escuro do botão de download. O estado `:hover` escurece ligeiramente o fundo.

Durante a gravação, o JavaScript adiciona a classe `gravando` e altera o texto do botão. As regras adicionais dessa classe são inseridas dinamicamente pelo próprio JavaScript, não fazem parte do bloco CSS estático inicial.

### `#playButton`

Define as dimensões e o alinhamento do botão de execução, com fundo escuro e símbolo branco.

O estado `:hover` clareia o fundo e o estado `:active` reduz ligeiramente a escala durante o clique.

## 9. Área do console

### `#console`

É o conjunto de regras que define a aparência da área em que as mensagens são apresentadas.

Controla:

- Fundo inicial quase preto.
- Texto claro.
- Fonte monoespaçada.
- Tamanho inicial de 14 pixels.
- Espaçamento entre linhas.
- Quebra de textos longos.
- Rolagem vertical.
- Alinhamento central das mensagens.
- Distribuição das linhas em coluna.

A área ocupa o espaço restante dentro de `.console-container`, abaixo do cabeçalho.

As propriedades iniciais de cor, fonte e tamanho funcionam como valores padrão. O JavaScript pode alterar o estilo aplicado ao console quando o usuário modifica as configurações.

### `.console-line`

Controla o espaçamento inferior de cada linha criada no console.

### `.console-log`, `.console-info`, `.console-warn`, `.console-error` e `.console-success`

Definem cores para diferentes categorias de mensagens:

- `.console-log`: utiliza a variável `--console-text-color`, com branco como valor alternativo.
- `.console-info`: azul.
- `.console-warn`: amarelo.
- `.console-error`: vermelho.
- `.console-success`: verde-água.

O JavaScript atribui essas classes às linhas conforme o tipo da mensagem. Assim, o CSS permite diferenciar visualmente os tipos de saída.

## 10. Layout responsivo

### `@media (max-width: 800px), (orientation: portrait)`

Esse bloco adapta a interface quando a tela possui até 800 pixels de largura ou está em orientação retrato.

As alterações principais são:

- A página passa a organizar os painéis em coluna.
- O painel direito aparece primeiro, com altura de 60vh.
- O painel esquerdo aparece depois, com altura de 40vh.
- Os dois painéis passam a ocupar toda a largura disponível.
- O console utiliza a largura do painel, sem o limite anterior de 700 pixels.
- Os botões do cabeçalho podem quebrar para uma nova linha.
- A área dos trechos preserva a rolagem interna.
- A janela de configurações limita sua largura à tela e pode ter rolagem vertical.

Essa reorganização mantém o console visível acima do editor em telas menores ou verticais.

## 11. Janela de configurações

### `.settings-overlay`

Define a camada que cobre a página quando as configurações são abertas.

Ocupa toda a janela, aplica um fundo preto semitransparente e centraliza o conteúdo do popup. O valor inicial de `display` é `none`, portanto a janela permanece oculta até que o JavaScript altere sua apresentação.

O `z-index` elevado mantém essa camada acima dos demais elementos da interface.

### `.settings-popup`

Controla o painel branco que contém as opções.

Limita a largura a 360 pixels ou a 90% da largura da janela, aplica preenchimento interno, cantos arredondados e sombra. A regra responsiva reduz ainda mais a largura máxima em telas pequenas e permite rolagem vertical.

### `.settings-close`

Posiciona o botão de fechamento no canto superior direito. O estado `:hover` destaca o controle.

### `.settings-screen`

Define a largura das telas internas de configuração, mantendo seu conteúdo alinhado com o painel.

### `.settings-option`

Estiliza as opções da tela principal de configurações, distribuindo o texto e os controles de visualização nas extremidades.

### `.color-preview`

Define os pequenos quadrados de pré-visualização das cores. O JavaScript atualiza a cor apresentada conforme a configuração escolhida.

### `.font-option`

Estiliza a opção de fonte, incluindo uma borda superior e um destaque ao passar o ponteiro.

### `.back-button`

Define a aparência dos botões que retornam à tela anterior, com fundo cinza-claro e alteração visual no estado `:hover`.

### `.settings-screen h3`

Controla o espaçamento e o tamanho dos títulos das telas internas.

## 12. Seletor de cores

As regras dessa seção são utilizadas tanto na seleção da cor de fundo quanto na seleção da cor do texto. O HTML mantém os dois conjuntos de controles separados, enquanto o CSS reutiliza a mesma estrutura visual.

### `.rgb-picker`

Define a largura disponível para o conjunto do seletor de cores.

### `.color-gradient`

Cria a área retangular usada para selecionar a saturação e a luminosidade da cor.

Os dois gradientes sobrepostos formam uma transição entre branco e a tonalidade selecionada, com uma camada escura para controlar a luminosidade. O JavaScript atualiza a tonalidade conforme o usuário interage com o seletor.

### `.color-gradient-cursor`

Define o marcador circular que indica a posição escolhida dentro do gradiente. O ponteiro não intercepta os cliques, permitindo que a interação seja recebida pela área abaixo dele.

### `.hue-slider`

Cria a barra horizontal de tonalidades, percorrendo as principais cores do espectro.

### `.hue-slider-cursor`

Estiliza o marcador da tonalidade selecionada, mantendo-o centralizado verticalmente sobre a barra.

A posição do marcador é atualizada pelo JavaScript.

### `.rgb-values`

Organiza os campos RGB em três colunas, uma para cada componente de cor.

### `.rgb-values label`

Organiza cada rótulo e seu campo verticalmente e define a aparência dos rótulos.

### `.rgb-values input`

Estiliza os campos de entrada RGB, com fundo branco, texto escuro, borda e altura uniforme. O estado `:focus` destaca o campo ativo.

### `.selected-color`

Define a área que apresenta a cor selecionada, utilizando uma fonte monoespaçada e alinhamento central.

### `.hex-color-row`

Organiza o rótulo e o campo hexadecimal em uma única linha.

### `.hex-color-input`

Define a aparência do campo hexadecimal, incluindo fundo branco, texto escuro, fonte monoespaçada e conversão visual das letras para maiúsculas. O estado `:focus` destaca sua borda.

### `.recent-colors-title`

Controla o espaçamento e a aparência do título da seção de cores recentes.

### `.recent-colors`

Organiza as amostras de cores recentes em uma linha.

### `.recent-color`

Define o tamanho e o formato dos botões de cores recentes. O estado `:hover` aumenta ligeiramente a amostra e destaca sua borda.

O estado `:focus-visible` fornece um contorno para indicar quando uma amostra está selecionada por navegação via teclado.

### `.recent-color-empty`

Define a aparência das posições vazias na área de cores recentes.

## 13. Controles de fonte

### `.font-size-control`

Agrupa visualmente o controle de tamanho da fonte, usando fundo cinza-claro, borda e cantos arredondados.

### `.font-size-header`

Organiza o rótulo do tamanho da fonte e o valor atual em uma linha.

### `#consoleFontSizeValue`

Destaca o valor numérico do tamanho da fonte.

### `#consoleFontSize`

Faz o controle deslizante ocupar toda a largura disponível e define a cor do indicador. O JavaScript atualiza o tamanho aplicado ao console e o valor exibido ao usuário.

### `.font-list`

Organiza os botões de seleção de fonte em uma coluna. A lista tem altura máxima de 55vh e rolagem vertical quando há muitas opções.

### `.font-list button`

Define a aparência dos botões de fontes disponíveis, com preenchimento uniforme, fundo cinza-claro e texto alinhado à esquerda.

O estado `:hover` escurece o fundo.

### `.custom-fonts-section`

Separa visualmente a área de fontes personalizadas das opções anteriores, adicionando espaçamento e uma borda superior.

### `.custom-fonts-section h4`

Define o espaçamento, tamanho e cor do título dessa seção.

### `.font-upload-button`

Destaca o botão de envio de fonte com fundo escuro e texto branco. O estado `:hover` clareia o fundo.

### `.font-upload-info`

Controla a aparência do texto auxiliar relacionado ao envio de fontes.

### `#customFontList`

Organiza os itens de fontes personalizadas em uma coluna, mantendo espaçamento entre eles.

### `.custom-font-row`

Organiza o botão de seleção e o botão de exclusão de cada fonte personalizada na mesma linha.

### `.custom-font-select`

Faz o botão de seleção ocupar o espaço restante da linha. Nomes longos são cortados visualmente com reticências, evitando que ultrapassem o espaço disponível.

### `.custom-font-delete`

Define a largura do botão de exclusão, com fundo avermelhado claro e texto vermelho. O estado `:hover` escurece o fundo.

### `#customFontMessage`

Controla a apresentação das mensagens relacionadas às fontes personalizadas. A quebra de texto é permitida para que mensagens longas não ultrapassem os limites da janela.

## 14. Relação entre CSS e JavaScript

O CSS define a apresentação inicial e os estados visuais dos elementos. O JavaScript coordena as alterações dinâmicas.

| Elemento ou conjunto | Responsabilidade do CSS | Responsabilidade do JavaScript |
|---|---|---|
| `.lyric-item` | Aparência e destaque do trecho ativo | Criar e remover os blocos |
| `.lyric-text` | Tipografia e ocultação da rolagem interna | Ajustar a altura conforme o texto |
| `.number-fields` | Distribuição dos quatro campos | Criar os campos e tratar os valores |
| `.custom-scrollbar` e `.custom-scrollbar-thumb` | Aparência da barra personalizada | Calcular posição, tamanho e rolagem |
| `#console` | Fundo, alinhamento, fonte e espaçamento | Inserir mensagens e aplicar configurações |
| `.console-*` | Cores das categorias de mensagens | Atribuir a categoria a cada linha |
| `.settings-overlay` | Camada e posicionamento da janela | Abrir e fechar as configurações |
| `.color-gradient` e `.hue-slider` | Aparência dos seletores de cor | Interpretar a seleção e atualizar as cores |
| `#consoleFontSize` | Aparência do controle deslizante | Atualizar o tamanho da fonte |
| `.font-list` | Organização das opções de fonte | Carregar, selecionar e excluir fontes |

## 15. Resumo da organização

O CSS acompanha a estrutura funcional do GeLetra:

1. **Estrutura geral:** define a divisão entre editor e console.
2. **Editor de trechos:** organiza blocos, campos, botões e rolagem.
3. **Console:** controla a apresentação das mensagens e dos controles de execução.
4. **Configurações:** organiza a janela e suas telas internas.
5. **Seletores de cor e fonte:** definem a aparência dos controles de personalização.
6. **Responsividade:** reorganiza os painéis para telas menores e verticais.

O CSS não interpreta o conteúdo dos trechos nem executa a gravação. Ele fornece a apresentação visual sobre a qual o JavaScript realiza essas operações.
