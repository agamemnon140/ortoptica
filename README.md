# Prancha ortóptica

Montagem das 9 posições do olhar a partir das fotos da sessão, no navegador:
<https://agamemnon140.github.io/ortoptica/>

- Importa as fotos (JPEG, PNG, WebP ou HEIC), detecta os olhos e recorta cada uma numa faixa
  alinhada, em escala uniforme.
- "Rascunho automático" estima a direção do olhar de cada foto e propõe a montagem das 9
  posições, da frontal e das duas inclinações. É uma sugestão, a conferir célula por célula.
- Ajuste manual: trocar fotos de célula, inverter E↔D, zoom, posição e rotação de cada recorte.
- Medidas de triagem na posição primária (fenda palpebral, DMR-1, assimetria vertical e uma
  estimativa horizontal) e mapa de desvios nas 9 posições. São estimativas fotográficas,
  editáveis, a confirmar no exame.
- Exporta a prancha em PNG, com cabeçalho, rótulos e fundo nas células vazias opcionais.

## Privacidade

Tudo é processado no navegador: nenhuma foto é enviada a servidores. A prancha em andamento
(fotos, montagem, ajustes e medidas) fica salva só naquele navegador, em IndexedDB, até o clique
em "Nova prancha", que apaga tudo do aparelho.

A página baixa de terceiros apenas código e modelo, e não envia imagens:

- detecção dos olhos: `@mediapipe/tasks-vision` 0.10.14, pelo jsDelivr, e o modelo
  `face_landmarker`, hospedado pelo Google;
- conversor `heic2any` 0.0.4, pelo jsDelivr, só quando o navegador não abre HEIC sozinho.

Por isso a detecção precisa de internet. Sem ela, a página avisa e segue em modo manual.

## Arquivos

- `prancha-ortoptica.html`: o app inteiro, num arquivo só, sem build.
- `index.html`: só leva o endereço raiz até o app.
- `manifest.json`, `apple-touch-icon.png`, `icon-192.png` e `icon-512.png`: instalação na tela
  de início.
