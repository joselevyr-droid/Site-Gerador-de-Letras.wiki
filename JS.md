
# JavaScript do GeLetra

## 1. Visão geral

O JavaScript é responsável por fazer os componentes do GeLetra funcionarem e se comunicarem. Ele conecta o editor de trechos ao console, controla a execução da letra, administra a gravação do vídeo e permite personalizar a aparência do resultado.

Enquanto o HTML define os elementos da página e o CSS determina sua aparência, o JavaScript controla o comportamento desses elementos.

As principais responsabilidades do código são:

- Criar, editar e excluir trechos da letra.
- Controlar os campos numéricos de cada trecho.
- Atualizar a barra de rolagem personalizada.
- Executar os comandos da letra no console.
- Controlar o tempo de exibição dos caracteres.
- Gravar o conteúdo do console em vídeo.
- Converter a gravação para MP4 e iniciar o download.
- Interromper uma execução ou cancelar uma exportação.
- Personalizar as cores, o tamanho e a fonte do console.
- Salvar preferências visuais no navegador.
- Carregar fontes personalizadas a partir de arquivos ZIP.

---

## 2. Conexão com os elementos do HTML

O código utiliza métodos como `document.getElementById()` e `document.querySelector()` para localizar os elementos criados no HTML.

Essas referências permitem que o JavaScript altere conteúdos, leia valores, controle botões, abra configurações e modifique a aparência da página.

Entre os principais elementos utilizados estão:

- `addButton`: adiciona um novo trecho.
- `removeAllButton`: exclui todos os trechos.
- `popupArea`: contém a área rolável do editor.
- `lyricList`: recebe os trechos criados dinamicamente.
- `customScrollbar` e `customScrollbarThumb`: controlam a barra de rolagem personalizada.
- `console`: contém as mensagens exibidas durante a execução.
- `playButton`: inicia a execução da letra.
- `downloadButton`: inicia ou interrompe a gravação e a exportação.
- `settingsOverlay`: representa a janela de configurações.
- `editSettingsButton`: abre as opções de personalização.

Essa conexão é a base para a comunicação entre a interface visual e as funções do site.

---

## 3. Editor de trechos da letra

### 3.1. Adicionar trechos

O botão `addButton` é utilizado para criar novos blocos no editor.

Cada bloco representa um trecho independente da letra e contém:

- Uma área de texto para escrever o conteúdo.
- Um botão para excluir somente aquele trecho.
- Quatro campos numéricos utilizados para configurar os valores associados ao trecho.

Os novos elementos são criados pelo JavaScript e inseridos em `lyricList`, sem precisar recarregar a página.

### 3.2. Editar o conteúdo

A área de texto de cada bloco permite modificar a letra diretamente na interface.

O JavaScript utiliza o conteúdo desses campos como entrada para montar os dados que serão utilizados durante a execução.

Assim, o que está escrito no editor serve de base para o texto apresentado no console e, consequentemente, para o vídeo exportado.

### 3.3. Excluir um trecho

Cada bloco possui seu próprio botão de exclusão.

A ação remove o trecho correspondente, sem exigir que os outros blocos sejam apagados.

### 3.4. Excluir todos os trechos

O botão `removeAllButton` permite limpar o editor de uma só vez.

Essa ação é diferente da exclusão individual, pois tem como objetivo remover todos os blocos existentes.

### 3.5. Campos numéricos

Cada trecho possui quatro campos numéricos associados a ele.

O JavaScript lê esses valores e os utiliza conforme a lógica de execução implementada no site.

Esses campos fazem parte da configuração de cada trecho, portanto seus valores são considerados individualmente, em vez de serem tratados como uma única configuração global.

---

## 4. Barra de rolagem personalizada

O editor possui uma barra de rolagem própria, controlada pelo JavaScript.

O código utiliza os elementos `popupArea`, `customScrollbar` e `customScrollbarThumb` para relacionar a posição da barra ao conteúdo do editor.

Essa lógica permite que o indicador visual acompanhe a rolagem e que o usuário arraste o indicador para navegar pelos trechos.

A barra personalizada também precisa acompanhar mudanças no conteúdo e no tamanho da área visível. Por isso, sua lógica trabalha em conjunto com a área rolável real do editor.

O CSS define a aparência da barra, enquanto o JavaScript controla seu comportamento.

---

## 5. Console personalizado

### 5.1. Função do console

O console do GeLetra não depende diretamente do console de desenvolvimento do navegador para apresentar as mensagens da letra.

O código cria um sistema próprio de saída de texto dentro do elemento `#console`.

Esse sistema permite exibir as mensagens na interface e também utilizar o conteúdo visual como origem da gravação do vídeo.

### 5.2. Função `addConsoleLine()`

A função `addConsoleLine()` cria um elemento para cada linha exibida no console.

Ela recebe o texto e um tipo de mensagem, cria uma `div`, aplica as classes CSS correspondentes e insere a linha na área de saída.

Depois, ajusta a rolagem do console para acompanhar o conteúdo adicionado.

### 5.3. Função `formatConsoleValue()`

A função `formatConsoleValue()` transforma os valores recebidos em texto que possa ser exibido na interface.

Ela trata diferentes tipos de dados, incluindo:

- Textos.
- Valores `undefined`.
- Valores `null`.
- Objetos que podem ser convertidos para JSON.
- Outros valores que podem ser transformados em texto.

Isso permite que as mensagens sejam apresentadas de maneira consistente.

### 5.4. Objeto `customConsole`

O objeto `customConsole` reúne os métodos utilizados pelo código da letra para interagir com o console personalizado.

Os principais métodos são:

- `customConsole.log()`: exibe uma mensagem comum.
- `customConsole.info()`: exibe uma mensagem informativa.
- `customConsole.warn()`: exibe um aviso.
- `customConsole.error()`: exibe uma mensagem de erro.
- `customConsole.clear()`: limpa o conteúdo visível do console.

As mensagens são encaminhadas para a função responsável por criar as linhas, permitindo que cada tipo receba a classe visual apropriada.

Esse objeto é especialmente importante porque o código da letra utiliza os métodos de `console` para atualizar a saída durante sua execução.

---

## 6. Executor do código da letra

### 6.1. Função `executarCodigo()`

A função `executarCodigo()` recebe o código que será executado, o identificador da execução atual e uma indicação de que a operação está sendo gravada.

Ela prepara e executa o código dentro de uma função assíncrona, fornecendo o console personalizado e uma função que verifica se aquela execução ainda é válida.

Isso permite que o código da letra utilize o console do GeLetra em vez de depender da saída padrão do navegador.

### 6.2. Tratamento de erros

Se ocorrer um erro durante a execução, a função tenta exibir os detalhes no console personalizado.

O código também verifica se a execução ainda corresponde à execução atual antes de atualizar a interface. Isso evita que uma execução antiga continue alterando o console depois que outra operação já foi iniciada.

### 6.3. Limpeza após a execução

Quando uma execução comum termina, o console é limpo e a mensagem inicial do GeLetra é apresentada novamente.

Durante uma gravação, entretanto, o console não deve ser limpo nesse mesmo momento, pois o último texto precisa continuar visível para ser capturado no quadro final do vídeo.

Essa diferença é controlada pelo parâmetro `gravar`.

---

## 7. Código da letra: `codigoJSS`

O código da letra é armazenado na variável `codigoJSS`.

Ele contém a lógica utilizada para processar e apresentar o texto escrito pelo usuário.

### 7.1. Array `lyric`

O array `lyric` é utilizado para armazenar os dados da letra durante o processamento.

A estrutura é preparada para que os trechos possam ser percorridos e processados individualmente.

### 7.2. Variável `memoria`

A variável `memoria` guarda o texto acumulado utilizado pela lógica de execução.

Ela permite que o conteúdo exibido seja construído progressivamente, em vez de tratar cada caractere como se não tivesse relação com os anteriores.

### 7.3. Função `sepletra()`

A função `sepletra()` percorre os elementos do array `lyric` e separa o conteúdo de cada elemento em partes delimitadas por espaços.

Essa preparação permite que o restante da lógica trabalhe com as partes do texto de acordo com a estrutura esperada pelo código da letra.

### 7.4. Função `timer()`

A função `timer()` cria uma espera assíncrona baseada no tempo transcorrido.

Ela utiliza `performance.now()` para medir o intervalo e verifica periodicamente se o tempo solicitado já passou.

Durante essa espera, também verifica se a execução continua válida por meio da função `estaExecutando()`.

Se a execução tiver sido interrompida, a espera termina antecipadamente.

Esse mecanismo permite controlar o ritmo de apresentação da letra sem depender exclusivamente de uma espera fixa que ignore o estado da execução.

### 7.5. Função `falante()`

A função `falante()` é responsável por percorrer partes do texto e apresentá-las progressivamente no console.

Ela utiliza os dados de `lyric`, a variável `memoria`, os parâmetros recebidos e a função `timer()` para controlar a sequência de exibição.

Durante o processamento, a função:

1. Recupera o conteúdo acumulado anteriormente.
2. Percorre as partes e os caracteres do texto.
3. Atualiza o console com o conteúdo correspondente.
4. Acrescenta os caracteres à memória do texto.
5. Aguarda o intervalo configurado antes de prosseguir.

A combinação entre essa função e o temporizador determina o ritmo com que a letra aparece na tela.

---

## 8. Controle das execuções e cancelamentos

O código utiliza variáveis de controle para distinguir execuções e impedir que operações antigas continuem atuando sobre a interface.

### 8.1. `execucaoAtual`

Essa variável funciona como um identificador da execução válida.

Quando uma nova operação invalida a anterior, o identificador é alterado. As funções que verificam esse valor podem reconhecer que já não devem continuar atualizando o console ou finalizar uma exportação antiga.

### 8.2. `cancelamentoGravacao`

Essa variável registra se uma gravação ou exportação está sendo cancelada.

Ela é consultada durante as etapas do processo para evitar que uma operação cancelada continue normalmente até o download.

### 8.3. `exportacaoAtiva`

Essa variável indica que o processo de exportação está ativo.

Ela é utilizada no controle dos botões e na lógica de cancelamento, ajudando a impedir que uma nova execução seja iniciada enquanto a exportação anterior ainda está em andamento.

### 8.4. `conversaoEmAndamento`

Essa variável controla se já existe uma conversão de vídeo em execução.

Ela ajuda a impedir que duas conversões ocorram simultaneamente por meio da mesma instância do FFmpeg.

Essas variáveis trabalham em conjunto para organizar o ciclo de vida de uma operação: início, execução, cancelamento e finalização.

---

## 9. Gravação do console em vídeo

### 9.1. Captura visual

O GeLetra utiliza um `canvas` para desenhar o conteúdo visual do console.

Em vez de depender apenas de uma gravação direta dos elementos HTML, o código reproduz no canvas o conteúdo que deve aparecer no vídeo.

Essa etapa permite controlar como o console é representado nos quadros capturados.

### 9.2. Desenho dos quadros

A função `desenharConsoleNoCanvas()` participa da atualização visual do canvas.

O processo utiliza o contexto de desenho para representar o conteúdo do console, levando em consideração as configurações visuais aplicadas.

A atualização dos quadros é coordenada por `requestAnimationFrame()`, mecanismo utilizado para programar atualizações visuais.

### 9.3. Captura com `captureStream()`

O código utiliza `canvasGravacao.captureStream(30)` para obter um fluxo de vídeo do canvas.

O valor `30` solicita uma captura de até 30 quadros por segundo.

Esse fluxo é utilizado como entrada para o `MediaRecorder`.

### 9.4. Seleção do formato

Antes de iniciar a gravação, o código verifica quais formatos são aceitos pelo navegador por meio de `MediaRecorder.isTypeSupported()`.

Ele considera os formatos definidos na lista de compatibilidade e seleciona um formato suportado.

Se nenhum formato for compatível, o processo apresenta um erro em vez de iniciar uma gravação inválida.

### 9.5. `MediaRecorder`

O objeto `mediaRecorder` controla a captura do fluxo de vídeo.

Durante a gravação, os dados produzidos são recebidos por meio do evento `dataavailable` e armazenados em `partesGravacao`.

Essas partes são reunidas posteriormente para formar o arquivo de vídeo.

### 9.6. Sincronização do último quadro

Antes de encerrar a captura, o código aguarda atualizações visuais adicionais e um pequeno intervalo para dar tempo de registrar o último quadro e os dados finais.

Essa etapa é importante porque a execução da letra, o desenho do canvas e a entrega dos dados pelo gravador não acontecem necessariamente no mesmo instante.

---

## 10. Finalização da gravação e limpeza de recursos

A função `pararGravacaoConsole()` encerra a gravação e organiza os recursos utilizados durante a captura.

Ela pode ser chamada com um parâmetro que indica se o conteúdo gravado deve ser descartado.

Quando a gravação deve ser preservada, as partes coletadas são reunidas em um `Blob`. Quando o conteúdo deve ser descartado, essas partes não são utilizadas para criar o arquivo final.

A função também:

- Interrompe a atualização dos quadros.
- Encerra as faixas do fluxo de gravação.
- Libera as referências ao canvas e ao contexto de desenho.
- Limpa `partesGravacao`.
- Trata erros ocorridos durante a finalização.
- Evita finalizar a mesma operação mais de uma vez.

A limpeza é importante para impedir que partes de uma gravação anterior sejam reaproveitadas indevidamente em uma nova exportação.

---

## 11. Conversão de WEBM para MP4

### 11.1. Função `converterParaMP4()`

Quando o navegador produz uma gravação em WEBM, o GeLetra utiliza o FFmpeg compilado para WebAssembly para convertê-la em MP4.

A função `converterParaMP4()` recebe o arquivo WEBM e o identificador da execução.

### 11.2. Carregamento do FFmpeg

O código utiliza as variáveis `ffmpeg` e `ffmpegCarregado` para manter a instância e controlar seu carregamento.

Se a biblioteca ainda não tiver sido carregada, uma instância é criada e os arquivos necessários do FFmpeg são carregados.

Depois do carregamento, a mesma instância pode ser reutilizada em conversões posteriores.

### 11.3. Arquivos temporários

Durante a conversão, são utilizados os nomes `entrada.webm` e `saida.mp4` no sistema de arquivos virtual do FFmpeg.

O processo segue estas etapas:

1. Remove arquivos temporários antigos, quando existirem.
2. Escreve a gravação WEBM como arquivo de entrada.
3. Executa o comando de conversão.
4. Lê o arquivo MP4 gerado.
5. Constrói um `Blob` com o tipo `video/mp4`.
6. Remove os arquivos temporários ao finalizar.

O código também verifica se a execução foi cancelada entre as etapas principais, evitando prosseguir normalmente com uma conversão que já perdeu sua validade.

### 11.4. Parâmetros de conversão

O comando utilizado define a entrada WEBM e a saída MP4, utilizando o codificador de vídeo `libx264`, o formato de pixels `yuv420p` e a opção `+faststart`.

Esses parâmetros fazem parte do processo de preparação do vídeo final.

### 11.5. Prevenção de conversões simultâneas

A variável `conversaoEmAndamento` impede que uma segunda conversão seja iniciada enquanto outra ainda está utilizando o processo.

O código libera esse estado ao terminar, inclusive quando ocorre um erro.

---

## 12. Download do vídeo

### 12.1. Função `baixarMP4()`

A função `baixarMP4()` recebe o `Blob` final do vídeo.

Ela cria uma URL temporária com `URL.createObjectURL()`, prepara um elemento de link e define o nome do arquivo como `GeLetra.mp4`.

Em seguida, o link é inserido temporariamente no documento e acionado para iniciar o download.

Depois disso, o elemento é removido e a URL temporária é revogada após um pequeno intervalo.

Esse procedimento evita manter indefinidamente referências a URLs temporárias utilizadas para baixar o arquivo.

<h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">12.2 Exportação e salvamento de vídeo no GeLetra</h1><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">1. Como funciona o sistema</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">O GeLetra utiliza um sistema de exportação que tenta disponibilizar o vídeo pelo menu nativo de compartilhamento do iOS, em vez de depender exclusivamente do download tradicional do navegador.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">O fluxo está dividido em quatro etapas:</p><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><strong>Gravação:</strong><span class="Apple-converted-space"> </span>o GeLetra grava o console e reúne os dados do vídeo.</p></li><li><p><strong>Conversão:</strong><span class="Apple-converted-space"> </span>o arquivo gravado em WebM é convertido para MP4 com FFmpeg quando necessário.</p></li><li><p><strong>Preparação do arquivo:</strong><span class="Apple-converted-space"> </span>o JavaScript cria um objeto<span class="Apple-converted-space"> </span><code inline="">File</code><span class="Apple-converted-space"> </span>com o nome<span class="Apple-converted-space"> </span><code inline="">GeLetra.mp4</code><span class="Apple-converted-space"> </span>e o tipo MIME<span class="Apple-converted-space"> </span><code inline="">video/mp4</code>.</p></li><li><p><strong>Entrega ao usuário:</strong><span class="Apple-converted-space"> </span>no iPhone, o sistema tenta abrir o compartilhamento nativo do iOS para que o usuário escolha onde salvar ou enviar o vídeo.</p></li></ol><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">2. Função responsável</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">A função que controla essa etapa é<span class="Apple-converted-space"> </span><code inline="">baixarMP4(blob)</code>.</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-javascript">async function baixarMP4(blob) {
    const nomeArquivo = "GeLetra.mp4";
</code></pre><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><code inline="">blob</code>: recebe os dados do vídeo finalizado.</p></li><li><p><code inline="">nomeArquivo</code>: define o nome pretendido para o arquivo,<span class="Apple-converted-space"> </span><code inline="">GeLetra.mp4</code>.</p></li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">3. Comportamento específico no iPhone</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">O código verifica se o dispositivo é um iPhone, iPad ou iPod e se o navegador oferece as APIs<span class="Apple-converted-space"> </span><code inline="">navigator.share</code><span class="Apple-converted-space"> </span>e<span class="Apple-converted-space"> </span><code inline="">navigator.canShare</code>.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Se as APIs estiverem disponíveis, cria o arquivo com o nome correto:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-javascript">const arquivo = new File(
    [blob],
    nomeArquivo,
    { type: "video/mp4" }
);
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Depois, verifica se o navegador aceita compartilhar esse arquivo e chama:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-javascript">await navigator.share({
    files: [arquivo],
    title: "GeLetra"
});
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Isso solicita o compartilhamento nativo do sistema. O nome do arquivo é definido como<span class="Apple-converted-space"> </span><code inline="">GeLetra.mp4</code>, mas o usuário ainda precisa escolher a opção de destino e confirmar o salvamento quando solicitado.</p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">4. Tratamento de cancelamento e erros</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">O código diferencia duas situações:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><strong>O usuário cancela o compartilhamento:</strong><span class="Apple-converted-space"> </span>se o erro for<span class="Apple-converted-space"> </span><code inline="">AbortError</code>, a função termina sem iniciar outro download.</p></li><li><p><strong>O compartilhamento falha por outro motivo:</strong><span class="Apple-converted-space"> </span>o erro é registrado no console e o código tenta usar o método de download tradicional.</p></li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">5. Método alternativo de download</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Se o compartilhamento nativo não estiver disponível ou não aceitar o arquivo, o sistema cria uma URL temporária para o vídeo e utiliza um elemento<span class="Apple-converted-space"> </span><code inline="">&lt;a&gt;</code><span class="Apple-converted-space"> </span>com o atributo<span class="Apple-converted-space"> </span><code inline="">download</code>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-javascript">const url = URL.createObjectURL(blob);
const link = document.createElement("a");

link.href = url;
link.download = nomeArquivo;

document.body.appendChild(link);
link.click();
link.remove();

setTimeout(() =&gt; {
    URL.revokeObjectURL(url);
}, 10000);
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">A URL temporária é revogada após 10 segundos para liberar o recurso associado. O navegador pode aplicar suas próprias regras ao download, portanto esse caminho alternativo não garante o mesmo comportamento do compartilhamento nativo no iPhone.</p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">6. Resumo técnico</h2>
Item | Comportamento documentado
-- | --
Função principal | baixarMP4(blob)
Nome pretendido | GeLetra.mp4
Formato | MP4
MIME type | video/mp4
Método preferido no iPhone | navigator.share() com arquivo
Verificação de suporte | navigator.canShare({ files: [arquivo] })
Cancelamento pelo usuário | Não inicia outro download
Alternativa | Download com URL temporária e elemento <a>

<h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">7. Observação sobre compatibilidade</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Esta documentação descreve o código presente no<span class="Apple-converted-space"> </span><code inline="">Ger.js</code><span class="Apple-converted-space"> </span>analisado. Ela não comprova que o salvamento funciona em todas as versões do iOS ou em todos os navegadores. Isso precisa ser confirmado com testes no dispositivo.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">A mudança central é que o GeLetra tenta entregar um arquivo chamado<span class="Apple-converted-space"> </span><code inline="">GeLetra.mp4</code><span class="Apple-converted-space"> </span>ao menu de compartilhamento do iPhone, com um método alternativo para os demais casos.</p>

### 12.3. Fluxo completo da exportação

A exportação reúne várias funções em uma única sequência:

1. Inicia a execução da letra em modo de gravação.
2. Prepara o canvas e o fluxo de vídeo.
3. Registra os quadros com `MediaRecorder`.
4. Aguarda o término da execução e o registro dos dados finais.
5. Finaliza a gravação e obtém o arquivo produzido.
6. Converte para MP4 quando o arquivo não está nesse formato.
7. Verifica se a operação continua válida.
8. Inicia o download do vídeo final.
9. Libera os recursos utilizados e limpa os dados temporários.

Se a operação for cancelada ou ocorrer um erro, o código utiliza verificações e blocos de finalização para tentar encerrar a gravação e descartar os dados que não devem ser reaproveitados.

---

## 13. Botões Executar e Download

### 13.1. Botão `playButton`

O botão de execução chama `executarLetra(false)`.

O argumento indica que a execução é comum, sem iniciar a gravação do vídeo.

O botão também verifica se já existe uma exportação ativa antes de permitir a execução.

### 13.2. Botão `downloadButton`

O botão de download inicia `executarLetra(true)` quando não existe uma exportação ativa.

Durante o processo, o texto do botão muda para **Parar gravação**, e sua aparência é modificada para indicar que a operação está em andamento.

O botão de execução é desabilitado para evitar que uma execução comum seja iniciada simultaneamente.

### 13.3. Cancelamento pelo botão

Se o botão de download for acionado enquanto uma exportação estiver ativa, o código entra no fluxo de cancelamento.

Esse fluxo sinaliza o cancelamento, invalida a execução atual, atualiza o console e tenta descartar as partes da gravação.

Depois, o código restaura o texto e o estado dos botões.

### 13.4. Bloco `finally`

O manipulador do botão de download utiliza `finally` para restaurar os controles ao término da operação.

Isso inclui reabilitar os botões, remover a classe visual de gravação e devolver o texto original ao botão de download.

O código também verifica o estado da exportação antes de restaurar a mensagem inicial do console, evitando que a limpeza seja feita enquanto outra operação ainda estiver ativa.

---

## 14. Mensagem inicial do console

A mensagem inicial apresenta o nome do GeLetra e orienta o usuário a executar a letra ou criar um vídeo.

Ela é exibida ao carregar a interface e também é restaurada em pontos específicos do fluxo de execução, cancelamento e exportação.

A mensagem é montada por meio do objeto `customConsole`, utilizando `clear()` e `log()`.

Esse comportamento permite que o console volte ao seu estado inicial depois que uma operação termina, em vez de manter mensagens antigas de uma execução anterior.

---

## 15. Janela de configurações

O JavaScript controla a janela aberta pelo botão `editSettingsButton`.

O código mantém referências aos elementos da janela, às telas internas e aos botões utilizados para navegar pelas opções.

As configurações são organizadas em áreas distintas, incluindo:

- Cor de fundo do console.
- Cor do texto.
- Seleção de fonte.
- Tamanho da fonte.
- Carregamento de fontes personalizadas.

A janela utiliza o elemento `settingsOverlay`, enquanto as telas internas são controladas por seus respectivos elementos.

Os botões de fechar e voltar permitem retornar às opções anteriores sem precisar recarregar a página.

---

## 16. Seleção de cores

### 16.1. Cor de fundo do console

A variável `corConsole` armazena a cor de fundo selecionada.

O valor é recuperado de `localStorage` pela chave `jssConsoleCor`. Se não existir uma preferência salva, o código utiliza a cor padrão definida nele.

A cor é aplicada ao console e aos elementos de pré-visualização relacionados.

### 16.2. Cor do texto

A variável `corTextoConsole` mantém a cor atual do texto.

O código aplica essa cor por meio da propriedade CSS `--console-text-color` e atualiza a pré-visualização correspondente.

A preferência é armazenada em `localStorage` pela chave `jssConsoleTextoCor`.

### 16.3. Conversão entre RGB e HEX

O seletor utiliza funções de conversão entre representações de cor.

Os valores RGB representam os canais vermelho, verde e azul. O formato HEX representa a mesma cor em uma sequência hexadecimal, como `#FFFFFF`.

As funções de conversão permitem manter os controles numéricos, o campo HEX, a pré-visualização e a cor aplicada sincronizados.

### 16.4. Modelo HSV

O seletor também utiliza valores HSV para controlar a seleção visual de cores.

O matiz determina a família da cor, enquanto a saturação e o valor controlam outras características da cor selecionada.

As variáveis que guardam o estado HSV permitem atualizar o gradiente e a posição dos indicadores visuais conforme o usuário modifica a cor.

### 16.5. Histórico de cores

O código mantém históricos separados para as cores recentes do fundo e do texto.

Os valores são armazenados no navegador e recuperados na abertura da página, permitindo reapresentar as cores utilizadas anteriormente.

O histórico do texto utiliza a chave `jssConsoleTextoCoresRecentes`, e o do fundo possui sua própria chave de armazenamento.

---

## 17. Seleção e tamanho da fonte

O JavaScript conecta os controles de fonte às propriedades visuais do console.

O seletor permite escolher uma fonte entre as opções disponíveis, enquanto o controle de tamanho altera a dimensão do texto exibido.

Essas configurações afetam a apresentação do conteúdo no console e precisam ser consideradas também quando o conteúdo é desenhado no canvas para gravação.

O código mantém referências aos elementos utilizados para escolher a fonte, ajustar seu tamanho e exibir o valor selecionado.

As preferências que possuem persistência são armazenadas no navegador, de modo que possam ser recuperadas em acessos posteriores.

---

## 18. Carregamento de fontes personalizadas

O GeLetra possui uma área para carregar fontes personalizadas por meio de arquivos ZIP.

O HTML inclui a biblioteca JSZip, utilizada pelo JavaScript para trabalhar com arquivos compactados.

A lógica de fontes personalizadas permite processar o arquivo enviado, identificar os arquivos de fonte compatíveis e disponibilizar as fontes carregadas para uso no console.

Os elementos relacionados a esse processo incluem:

- `fontUploadButton`: botão utilizado para selecionar o arquivo.
- `customFontMessage`: área para apresentar mensagens sobre o carregamento.
- Elementos de listagem e identificação das fontes personalizadas.

Essa funcionalidade amplia as opções de personalização além das fontes originalmente disponíveis no site.

---

## 19. Armazenamento das preferências

O código utiliza `localStorage` para conservar determinadas configurações visuais no navegador.

Diferentemente das variáveis comuns, cujos valores existem apenas durante a execução atual do JavaScript, os dados salvos em `localStorage` podem continuar disponíveis após o recarregamento da página.

Entre as preferências identificadas no código estão as cores do console e o histórico de cores recentes.

Quando a página é carregada, o JavaScript recupera os valores salvos e os aplica aos controles e elementos correspondentes.

O armazenamento local é utilizado para essas preferências, não devendo ser confundido com um sistema de contas ou com armazenamento remoto em um servidor.

---

## 20. Relação entre JavaScript, HTML e CSS

| Elemento ou recurso | Responsabilidade do JavaScript | Relação com HTML e CSS |
|---|---|---|
| Editor de trechos | Criar, modificar e excluir blocos | O HTML fornece a estrutura e o CSS define a aparência |
| Campos numéricos | Ler os valores usados na execução | Os campos são definidos no HTML e estilizados pelo CSS |
| Barra de rolagem | Sincronizar a posição do indicador com a área rolável | O CSS define dimensões, cores e formato |
| Console | Criar linhas, formatar mensagens e limpar a saída | O HTML fornece o elemento `#console` e o CSS define sua apresentação |
| Executor | Processar e executar o código da letra | Utiliza o console personalizado como saída |
| Temporizador | Controlar o intervalo entre atualizações do texto | Determina o ritmo em que o conteúdo aparece |
| Canvas | Desenhar o conteúdo que será gravado | Reproduz visualmente o console para a captura |
| MediaRecorder | Capturar e reunir os dados do vídeo | Recebe o fluxo produzido pelo canvas |
| FFmpeg | Converter a gravação para MP4 quando necessário | Atua no processamento do arquivo, não na aparência da página |
| Download | Criar o link temporário e iniciar a transferência | O botão HTML aciona o fluxo de exportação |
| Configurações | Abrir telas e atualizar preferências | O CSS define a aparência da janela e dos controles |
| Seletor de cores | Converter, aplicar e salvar cores | Atualiza propriedades CSS e pré-visualizações |
| Fontes | Controlar seleção, tamanho e fontes personalizadas | As escolhas alteram a apresentação do texto |
| `localStorage` | Salvar e recuperar preferências | Permite restaurar configurações ao carregar a página |

---

## 21. Fluxo geral do funcionamento

O fluxo principal do GeLetra pode ser entendido desta maneira:

1. O usuário escreve a letra e configura os trechos no editor.
2. O JavaScript lê os dados inseridos.
3. O executor processa o código da letra.
4. O console personalizado apresenta o texto progressivamente.
5. Se a operação for apenas uma execução, o processo termina e a mensagem inicial pode ser restaurada.
6. Se for uma exportação, o canvas reproduz o conteúdo visual do console.
7. O `MediaRecorder` captura o fluxo de vídeo.
8. A gravação é finalizada e seus dados são reunidos.
9. O FFmpeg converte o arquivo para MP4 quando necessário.
10. O navegador inicia o download de `GeLetra.mp4`.
11. O código libera os recursos temporários e restaura os controles da interface.

O fluxo de cancelamento interrompe esse percurso quando solicitado e tenta impedir que dados de uma operação anterior sejam utilizados em uma exportação posterior.

---

## 22. Resumo

O JavaScript é a camada que coordena o funcionamento do GeLetra.

Ele conecta os dados escritos no editor à execução da letra, controla a exibição progressiva do texto no console, administra a gravação do conteúdo visual e conduz o processo de exportação do vídeo.

Também gerencia a janela de configurações, a seleção de cores, as fontes e a persistência de preferências no navegador.

O funcionamento do site depende da colaboração entre os três componentes principais: o HTML fornece os elementos, o CSS define sua aparência e o JavaScript transforma esses elementos em uma interface interativa capaz de executar letras e gerar vídeos.
