# FFX Encoder 3

Aplicativo para Windows voltado à organização, conversão e padronização de
arquivos de vídeo e áudio com FFmpeg integrado.

## Download

Baixe o instalador na página de [Releases](https://github.com/tecmabeinformatica/ffx-encoder-releases/releases/latest).

Versão atual: **3.0.12**

Arquivo: `FFX.Encoder.3.0.12.Instalador.exe`

## Novidades da versão 3.0.12

### Unir vídeos

- Selecione dois ou mais vídeos e clique no **ícone de corrente**, ao lado da tesoura. O botão **Unir** fica desativado sem uma seleção válida e mostra uma dica sobre como selecionar os arquivos.
- A lista começa na ordem da tela inicial. Use **Subir** e **Descer** para ajustar a sequência, adicione vídeos pelo botão ou arraste arquivos para a tela. Confira a duração total estimada antes de exportar.
- O painel **Compatibilidade** mostra separadamente o que será copiado ou convertido. Se as faixas forem compatíveis, o FFX une os vídeos sem recodificar. Se apenas o áudio precisar de conversão, o vídeo é copiado.
- Quando necessário, o FFX converte o vídeo para H.264 de 8 bits pela CPU, usando a resolução e a taxa de quadros do primeiro vídeo como referência. O áudio pode ser convertido para AAC e as legendas de texto para SRT, com possível perda de estilos.
- As faixas são alinhadas por idioma e os tempos das legendas acompanham a sequência dos vídeos. Quando os idiomas se repetem ou não estão identificados, confira a ordem das faixas. A união é bloqueada se faltarem faixas correspondentes, houver canais incompatíveis ou for necessário recodificar vídeo HDR.
- Acompanhe o progresso e use **Abrir pasta** ao terminar. O arquivo MKV fica na pasta **Unidos**. A operação preserva os originais, requer espaço para os arquivos temporários e não inclui capas, capítulos nem anexos.

### Seleção múltipla na tela inicial

- Use **Ctrl + clique** para selecionar arquivos separados ou **Shift + clique** para selecionar um intervalo. As operações em lote passam a considerar os arquivos selecionados.
- Sem seleção, as operações em lote continuam usando a pasta inteira. **Unir** exige seleção explícita e **Cortar** continua disponível para um único vídeo.

## Novidades da versão 3.0.11

- Corrigido um erro no **Modo Inteligente** que usava travessões (`—`) em vez de hífens (`-`) para separar o nome da série, o código do episódio e o título. Exemplo de saída corrigida: `A Nossa Turma - S01E01 - A Fortuna de Zipper.mkv`.
- A correção também vale quando o TMDb não informa o título do episódio. A pontuação original dos títulos é preservada. Arquivos já processados não são renomeados automaticamente.

## Novidades da versão 3.0.10

### Dividir vídeos em duas ou mais partes

Abra um único vídeo ou selecione um na lista e clique na **tesoura** ao lado de **Arquivos**. O editor abre na mesma janela, sem alterar a organização dos cartões da tela inicial.

- Arraste a agulha, use as setas do teclado ou clique nos botões de quadro anterior e seguinte. Amplie a linha do tempo com **+**, **−** ou a roda do mouse para ver miniaturas dos quadros.
- Digite o tempo em `mm:ss` ou `hh:mm:ss.mmm`. **Enter** ou **Ir** leva ao quadro mais próximo sem mudar o zoom. **Esc** cancela a edição.
- Confira lado a lado o último quadro de uma parte e o primeiro da próxima. A marca branca indica a posição escolhida, a laranja mostra o ajuste do corte rápido e as verdes indicam os cortes salvos.
- Use **Dividir aqui** para um único corte. Para várias divisões, clique em **Marcar corte** em cada ponto. Quando houver marcas salvas, somente elas serão usadas.

### Escolha o modo de corte

| Modo | Como funciona |
| --- | --- |
| **Rápido** | Copia vídeo e áudio sem recodificar. Usa o quadro-chave interno mais próximo e mostra a diferença em quadros. |
| **Preciso** | Corta no quadro escolhido e recodifica as partes em H.264 pela CPU e o áudio em FLAC. Pode demorar mais e gerar arquivos maiores. |

O FFX verifica um trecho do arquivo antes de exportar e avisa quando uma opção estiver indisponível. Para vídeos HDR, esta versão oferece apenas o corte rápido. A verificação inicial não garante que todo o arquivo esteja livre de erros.

### Áudios, legendas e arquivos de saída

- Mantém várias faixas de áudio, inclusive dual áudio. Ajusta os tempos das legendas de texto internas compatíveis, salva em ASS e divide as falas que atravessam um corte.
- Legendas em imagem, como PGS, podem perder a fala que atravessa a divisão. Legendas externas e capítulos não são incluídos automaticamente.
- Acompanhe a etapa, a parte atual, o percentual quando disponível e o tempo decorrido. Ao concluir, clique em **Abrir pasta** para localizar os resultados.
- A pasta **Cortes** recebe uma subpasta com o nome do vídeo e arquivos como `Serie.parte1.mkv`, `Serie.parte2.mkv` e `Serie.parte3.mkv`. Uma nova exportação cria uma pasta numerada e preserva os resultados anteriores e o original.

## Novidades da versão 3.0.9

### Desempenho e monitor de processamento

- A Conversão e o Modo Inteligente podem usar a GPU para decodificar, redimensionar e codificar vídeo. O FFX escolhe as etapas compatíveis com a placa, o driver, o arquivo e os filtros selecionados.
- A codificação AV1 agora pode usar NVIDIA NVENC, Intel Quick Sync ou AMD AMF em placas compatíveis. Se a aceleração falhar, o app tenta manter a codificação por GPU com leitura e filtros na CPU antes de recorrer à codificação por software. O relatório registra as tentativas e os motivos.
- O monitor na própria janela mostra decodificação, redimensionamento, tone mapping e codificação quando aplicáveis, além de FPS, velocidade relativa e tempo restante estimado do arquivo atual. A 2×, por exemplo, um minuto de vídeo leva cerca de 30 segundos.

### Qualidade, bitrate e tamanho por arquivo

- Em **Conversão** e **Modo Inteligente**, o controle de taxa mantém as opções de qualidade 18, 23, 26 e 28 e acrescenta **Bitrate personalizado** em kbps e **Tamanho desejado** em MB ou GB.
- O cálculo considera a duração, as faixas de áudio selecionadas, as legendas e uma margem para o contêiner. Em uma pasta, o app calcula o bitrate de cada arquivo separadamente. Uma meta de 4,5 GB vale para cada vídeo.
- A prévia mostra o bitrate calculado e, para um arquivo, a variação estimada de tamanho. O app avisa sobre possíveis perdas de qualidade e metas insuficientes. O tamanho final é aproximado e pode variar mais em clipes curtos ou com bitrate de áudio desconhecido. 1 GB equivale a 1000 MB.

### HDR, Dolby Vision e profundidade de cor

- A análise identifica HDR por PQ ou HLG e procura metadados de HDR10+ e Dolby Vision. A profundidade de cor aparece separadamente, pois um vídeo SDR também pode ter 10 bits.
- As duas telas oferecem profundidade automática, original, 8 ou 10 bits conforme o codec. As opções de HDR aparecem quando aplicáveis. Em pastas mistas, os vídeos SDR ficam fora do tone mapping.
- É possível manter HDR compatível ou adaptar brilho e cores para SDR BT.709. Em H.264, o modo automático converte HDR para SDR de 8 bits. **Gerar amostra** permite conferir até 10 segundos do primeiro vídeo HDR antes de processar tudo.
- O tone mapping pode usar libplacebo via Vulkan, inclusive com decodificação pela CPU. Há alternativa por software para fontes compatíveis. Alguns perfis Dolby Vision exigem Vulkan para a conversão em SDR.
- A opção **Dolby Vision → HDR10** requer uma base HDR10 compatível. Para preservar metadados dinâmicos, prefira copiar o vídeo sem recodificar e use um contêiner compatível.

### Interface e ajuda

- Campos de tamanho e bitrate com o tema escuro das configurações e rolagem para acessar as opções em telas menores.
- Novas dicas em português, inglês e espanhol nos controles e menus de conversão, no monitor, no Modo Inteligente, no Remaster com IA, nas ferramentas de áudio, legendas, metadados, extração, verificação, operações em lote e configurações.

## Novidades da versão 3.0.8

- **Remaster com IA** opcional, com Real-ESRGAN via Vulkan. Usa a resolução, a proporção e as opções de áudio selecionadas em Remaster, com saída até 2160p.
- **Gerar amostra** produz um trecho de até 10 segundos com as opções escolhidas no modo IA.
- Processamento em blocos para reduzir o espaço ocupado por quadros temporários, com taxa de vídeo ajustada à resolução e ao áudio.
- Cronômetro com tempo decorrido e total, diagnóstico de erros no Remaster e aviso discreto sobre o tempo de processamento com IA.

## Novidades da versão 3.0.7

- Sons suaves de conclusão e erro, tocados uma vez ao fim do processamento. A opção **Sons de notificação** em Configurações permite desligá-los.
- A conversão aguarda a detecção da GPU antes de escolher o encoder. O relatório mostra qual encoder foi usado e, se houver fallback para CPU, o motivo informado pelo FFmpeg.

## Novidades da versão 3.0.6

- Abertura de um ou vários arquivos e suporte a arrastar e soltar, mantendo a
  abertura tradicional por pasta.
- Seleção individual dentro de uma pasta: sem seleção, as ações processam todos
  os arquivos; com um cartão selecionado, somente aquele item é processado.
- Correção do fluxo de identificação manual do Modo Inteligente e da
  renomeação final de filmes e episódios.
- Extração de MP3 em CBR 256 kbps, 48 kHz e estéreo para compatibilidade com
  editores como o DaVinci Resolve.
- Saídas WAV, FLAC e M4A com codec e contêiner explícitos, além de validação por
  FFprobe depois da extração.

## Novidades da versão 3.0.5

- Novo Modo Áudio, ativado automaticamente quando a pasta contém somente
  arquivos de áudio.
- Interface adaptada para liberar conversão, tratamento Podcast e ferramentas
  compatíveis com áudio.
- Conversão para AAC/M4A, MP3, Opus, FLAC e WAV, com opção de manter o formato
  original, escolher canais e normalizar o volume.
- Tratamento Podcast direto em arquivos de áudio, preservando metadados e com
  escolha do formato de saída.
- Pastas mistas continuam no Modo Vídeo e separam os áudios avulsos para evitar
  falhas de processamento.

## Novidades da versão 3.0.4

- Ícones vetoriais compatíveis com Windows 10 e Windows 11, sem depender da
  disponibilidade da fonte Segoe Fluent Icons.
- Conversão de vídeos HEVC HDR10 de 10 bits para H.264 com adaptação para SDR
  e formato de pixels compatível.
- Fallback automático para processamento pela CPU quando o encoder da GPU não
  consegue concluir a conversão.
- Verificação das faixas antes da troca de contêiner. Quando existem áudios,
  legendas, capas ou anexos incompatíveis com o formato de destino, o usuário
  pode cancelar ou continuar removendo somente esses itens; o vídeo e as
  demais faixas compatíveis continuam sendo processados.
- Mensagens detalhadas com o erro real retornado pelo FFmpeg.

## Novidades da versão 3.0.3

- Correção do modo inteligente para gravar os metadados obtidos do TMDb.
- Inclusão de título, descrição, sinopse e data ou ano nos arquivos processados.
- Uso dos dados específicos de cada episódio quando disponíveis.

## Novidades da versão 3.0.2

- Limpeza de metadados textuais sem recodificação, disponível também nas
  ferramentas em lote para processar séries e temporadas inteiras.
- Tratamento Podcast para reduzir ruído, melhorar a presença da voz, nivelar
  falas, comprimir a dinâmica e normalizar o volume final.
- Escolha do codec, bitrate, canais e contêiner na função Podcast.
- Opção para manter o contêiner original ou gerar arquivos MKV ou MP4; somente
  o áudio é recodificado durante esse tratamento.

## Aceleração por GPU

O FFX Encoder seleciona automaticamente o encoder disponível para o codec
escolhido, sem exigir uma configuração adicional:

- NVIDIA: NVENC.
- Intel: Quick Sync Video (QSV).
- AMD Radeon: AMF.
- CPU: utilizada automaticamente quando não existe encoder compatível para o
  codec selecionado.

A aceleração depende dos codecs oferecidos por cada placa. Por exemplo, a AMD
Radeon RX 5700 codifica H.264/AVC e H.265/HEVC por AMF, mas não possui encoder
AV1 por hardware; nesse caso, AV1 é processado pela CPU.

No Gerenciador de Tarefas, algumas Radeon mostram o uso do encoder dedicado no
gráfico **Video Codec**, em vez de **Video Encode**. A CPU também pode trabalhar
durante a decodificação, aplicação de filtros, áudio e preparação dos quadros.

## Requisitos

- Windows 10 ou Windows 11, 64 bits.
- Espaço livre para instalação e processamento dos vídeos.
- Conexão com a internet para os recursos do TMDb.

## Instalação

1. Baixe o instalador pela página de Releases.
2. Execute o arquivo baixado.
3. Escolha português, inglês ou espanhol e siga as instruções do instalador.

O instalador possui interface gráfica moderna, cria um desinstalador nativo e
oferece atalhos e integração com o menu de contexto do Windows. O aplicativo
inclui os componentes necessários para executar o FFmpeg.

Em instalações novas, o caminho padrão é `C:\Program Files\FFX Apps\FFX Encoder 3`.
Cada aplicativo FFX deve ocupar sua própria subpasta em `FFX Apps`; a
desinstalação do Encoder não remove os outros aplicativos.

Para usar capas e metadados, é necessária uma chave da API do TMDb. Ela pode
ser solicitada gratuitamente após o cadastro no site oficial do TMDb. O
aplicativo funciona sem a chave, mas alguns recursos ficam indisponíveis.

## Integridade da versão 3.0.12

SHA-256:

```text
6B26A6B578F502C8A383C06C9A2F692EF1E1AA0CE381E4E17F0BB885B0E00BBF
```

## Observação de segurança

O Windows pode exibir um aviso do SmartScreen para aplicativos novos ou sem
assinatura digital reconhecida. Confirme que o arquivo foi obtido deste
repositório e compare o SHA-256 antes de executá-lo.

## Observação importante
O FFX Encoder é uma ferramenta de organização e processamento de arquivos existentes no
computador do usuário. Use apenas com arquivos sobre os quais você tenha direito de uso. O software
não é destinado a burlar proteções, obter conteúdo ilegal ou substituir obrigações legais do usuário.
