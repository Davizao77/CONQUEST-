CONQUEST - PWA pronto para GitHub Pages
========================================

O QUE TEM NO ZIP (tudo solto, sem pastas):
- index.html          (o jogo, já com manifest + service worker registrados)
- manifest.webmanifest (nome, ícones, modo fullscreen)
- sw.js               (cache offline)
- icon-192.png
- icon-512.png        (gerados a partir da imagem que você enviou)

COMO SUBIR NO GITHUB PAGES:
1. Crie um repositório novo (ex: "conquest").
2. Suba TODOS os arquivos deste zip soltos na raiz do repositório (sem pasta).
3. Vá em Settings > Pages > Branch: main (ou master) > pasta "/ (root)" > Save.
4. Espere 1-2 minutos. O link vai ser algo como:
   https://SEU_USUARIO.github.io/conquest/

IMPORTANTE - HTTPS é obrigatório:
GitHub Pages já serve em HTTPS automaticamente, então o PWA (instalação
e service worker) vai funcionar sem configuração extra.

COMO INSTALAR NO CELULAR:
- Android (Chrome): abra o link, toque no menu (⋮) > "Instalar app"
  ou vai aparecer um banner automático.
- iPhone (Safari): abra o link, toque em Compartilhar > "Adicionar à Tela de Início".

NOTA SOBRE O NOME DO ARQUIVO:
Renomeei o jogo para "index.html" porque o GitHub Pages carrega esse
nome automaticamente na raiz do site. Se quiser manter outro nome,
é só ajustar "start_url" e "scope" dentro do manifest.webmanifest.

Se quiser trocar o ícone depois, basta substituir os arquivos
icon-192.png e icon-512.png pelo mesmo nome (mesmo tamanho
em pixels, 192x192 e 512x512).
