QUALITY LAB VIDEO OPTIMIZER — V1

Conteúdo:
- index.html: primeira versão do site, com interface responsiva e processamento local via FFmpeg.wasm.

Como testar:
1. Extraia o ZIP.
2. Publique a pasta no Netlify (arraste a pasta ou o ZIP no painel de deploy manual).
3. Abra o endereço HTTPS gerado.
4. Selecione um vídeo MP4 e toque em “Otimizar meu vídeo”.

Observações:
- Na primeira utilização, o navegador baixa FFmpeg.wasm e seus arquivos de mecanismo por CDN; depois o navegador pode mantê-los em cache.
- O vídeo selecionado não é enviado para um servidor da Quality Lab. O processamento acontece no navegador.
- A resolução original é preservada; esta versão não faz upscaling.
- A compatibilidade e o desempenho variam conforme navegador, memória disponível, tamanho do vídeo e suporte aos codecs.
- Esta versão é um protótipo inicial. Teste primeiro com vídeos curtos e mantenha a página aberta durante o processamento.
- Não há integração automática com TikTok Studio nesta V1. A saída é baixada e publicada manualmente.
