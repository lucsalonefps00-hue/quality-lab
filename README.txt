QUALITY LAB VIDEO OPTIMIZER — V1.1

Arquivos:
- index.html
- assets/quality-lab-logo.png

Publicação:
1. Envie o conteúdo desta pasta para a raiz do repositório GitHub quality-lab.
2. No Cloudflare Pages, mantenha Framework preset = None.
3. Build command: vazio.
4. Build output directory: /
5. Faça um novo deploy.

Correção principal:
- O carregamento do FFmpeg agora cria URLs Blob locais para core, WASM e class worker (classWorkerURL), evitando criar o Worker diretamente a partir do endereço CDN.
- A logo fornecida foi adicionada em assets/quality-lab-logo.png.

Limitações:
- O FFmpeg e os componentes ainda são baixados do CDN na primeira utilização; não são enviados vídeos para o servidor da Quality Lab.
- A conversão exige memória e CPU do aparelho. Comece com vídeos curtos e pequenos.
- A resolução original é mantida; não há upscaling.
- O TikTok pode recomprimir o arquivo após o upload.
- Testar no Quetta/Android é necessário; esta correção não garante compatibilidade em todos os aparelhos.
