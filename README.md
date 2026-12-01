# Compactador Marshall 3D

Simulador 3D do ensaio de compactação Marshall (DNIT-ME 043/95, ABNT NBR 15785, ASTM D6926) para misturas asfálticas e solos.

É um site estático: um único `index.html`, sem etapa de build e sem dependências locais. Three.js 0.160.0 e cannon-es 0.20.0 vêm do CDN jsDelivr, e as fontes vêm do Google Fonts.

## Estrutura

```
marshall-3d/
├── index.html    página completa (HTML, CSS e JS)
├── vercel.json   configuração do Vercel (cabeçalhos, URLs limpas)
└── README.md
```

## Publicar no Vercel

### Opção A: importar o repositório pelo site
1. Envie o repositório `edutransportes` para o GitHub.
2. Em https://vercel.com/new, importe o repositório.
3. Em **Root Directory**, clique em *Edit* e escolha `marshall-3d`.
4. Em **Framework Preset**, escolha **Other**. Deixe Build Command, Output Directory e Install Command vazios.
5. Clique em **Deploy**.

### Opção B: linha de comando (sem GitHub)
```bash
npm i -g vercel
cd marshall-3d
vercel          # primeiro deploy: faça login e aceite os padrões
vercel --prod   # publica em produção
```

## Testar localmente

Abra `index.html` direto no navegador, ou sirva a pasta:
```bash
npx serve .
```
Precisa de internet para carregar as bibliotecas e as fontes.
