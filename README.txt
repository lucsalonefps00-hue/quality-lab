QUALITY LAB VIDEO OPTIMIZER — V1.2

Estrutura:
- index.html
- assets/quality-lab-logo.png

Publicação no Cloudflare Pages:
1. Substitua o index.html na raiz do repositório GitHub.
2. Mantenha assets/quality-lab-logo.png no caminho assets/quality-lab-logo.png.
3. Framework preset: None. Build command: vazio. Build output directory: /.
4. Faça commit e aguarde o deploy Production.

Melhorias desta versão:
- Mantém os recursos FFmpeg e classWorkerURL carregados por Blob URLs, evitando instanciar o Worker diretamente a partir do CDN.
- Preserva as dimensões originais; não faz upscaling artificial para 4K.
- Usa extensão original do arquivo de entrada para facilitar a identificação do contêiner.
- Limpa o buffer de entrada após gravá-lo no sistema de arquivos virtual do FFmpeg e tenta excluir os arquivos temporários ao final.
- Usa um único thread e oferece aviso para arquivos grandes em celulares.
- Perfis de compressão com CRF diferentes.

Limitações importantes:
- O FFmpeg ainda é baixado do CDN na primeira utilização; os vídeos são processados no navegador e não enviados ao servidor Quality Lab.
- O processamento depende da memória, CPU, navegador e duração/resolução do vídeo. A limpeza reduz referências temporárias, mas não elimina o pico de memória do FFmpeg.wasm.
- O perfil ultrafast prioriza velocidade, não a menor dimensão de arquivo possível.
- A saída é H.264/AAC em MP4; o TikTok pode recomprimir após o upload.
- Esta versão ainda precisa ser testada em diferentes aparelhos Android/Quetta.
- Não garante upload em 4K no TikTok Studio; preserva apenas a resolução de origem.
