# Visualizador e conversor WinCardio .FWC / .WXML

Ferramenta local, em um único arquivo HTML, para visualizar traçados de ECG
do WinCardio (Micromed) v5/v6 sem o programa instalado e converter o arquivo
nativo `.FWC` para o padrão `.WXML` (versão 1.2) exportado pelo WinCardio.

## Como usar

1. Abra o `index.html` no Chrome ou Edge.
2. Arraste um exame `.FWC` (ou `.WXML`) para a página.
3. As 12 derivações são desenhadas; exames com mais de um registro têm seletor.
4. Com um `.FWC` aberto, o botão **Converter FWC → WXML** baixa o `.WXML`
   gerado, com metadados e amostras no padrão do WinCardio.

Nada é enviado para a internet: o exame é aberto só no computador de quem usa.

## Formato lido

- `.FWC`: por registro, cabeçalho variável, um `int32` little-endian com o
  total de amostras e em seguida as amostras `int16` little-endian,
  derivação por derivação (DI, DII, DIII, aVR, aVL, aVF, V1–V6),
  2.200 amostras por derivação a 300 Hz.
- `.WXML`: os mesmos valores interpolados para 4.400 amostras a 600 Hz
  (amostra ímpar = trunc(média dos vizinhos)), sensibilidade de 5 µV, ganho 10.
- Metadados extraídos do `.FWC`: nome, sexo, número/data/hora do exame e,
  por registro, data, hora, velocidade, frequência cardíaca e nota em RTF.
  Campos ausentes no `.FWC` vão vazios no `.WXML`, e o atributo `Security`
  do original não é gerado.

## Limites

Conferência técnica do traçado, com escala de amplitude automática.
Não substitui o WinCardio nem serve, sozinho, para laudo. Arquivos de exame
contêm dados de paciente: nunca versione `.FWC`/`.WXML` reais neste repositório
(o `.gitignore` já bloqueia essas extensões).
