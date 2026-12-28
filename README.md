# YT Downloader — Atualizações

Este repositório publica os pacotes usados pelo atualizador interno do YT Downloader.

## Publicar uma nova versão

1. Na branch de desenvolvimento, atualize a versão em `update_config.py`, `ui/main_window.py`, `build.py` e `installer.iss`.
2. Execute `python build.py` em um ambiente Windows com as dependências e o FFmpeg de distribuição configurados.
3. O build gera `dist/YT-DOWNLOADER-portable.zip` e `dist/latest.json`. O manifesto contém o SHA-256 do ZIP e a URL da release.
4. Crie uma GitHub Release neste repositório com a tag `vVERSAO` (ex.: `v0.2.5`) e anexe o ZIP com o nome exato gerado.
5. Atualize `latest.json` na branch `main` com o arquivo gerado em `dist/latest.json`.
6. Abra o aplicativo e use **Configurações → Procurar atualizações** para validar a detecção.

O manifesto só deve apontar para uma release já publicada com o pacote anexado. Não publique um manifesto apontando para um arquivo inexistente.

## Segurança e compatibilidade

- O aplicativo só aceita manifesto servido por HTTPS.
- O pacote é conferido por SHA-256 antes da instalação.
- O atualizador extrai em uma área temporária, valida os executáveis, aguarda o encerramento do app e mantém rollback se a nova versão não iniciar.
- Configurações e downloads ficam fora da pasta do aplicativo e não são substituídos pelo pacote.
