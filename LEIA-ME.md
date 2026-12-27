# GT Nelson IPTV na web (site particular)

Versão web do app para uso próprio (notebook Windows e iPhone), fora do site oficial. Decisão do dono (27/11/2026): publicada no GitHub Pages, num repositório próprio e público (`dson0202-max/gt-nelson-web`); não tem problema se alguém achar o link. O login do servidor fica só no navegador de quem usa. `robots.txt` e `noindex` pedem aos buscadores que não listem.

- `app/`: o app (versão para computador, `src/web/`), gerado pelo `tools/publicar-web.sh` a cada publicação. Não fica no git. A raiz do site leva para ele.
- `teste/`: página de teste, antes de construir o app.
  - Aparelho: Media Source, codecs, faixas de áudio, janela flutuante.
  - Dados guardados.
  - API e listas completas.
  - Para onde o vídeo vai (http dentro de https é bloqueado).
  - Canais .ts com o mpegts.js (comum, 1080 e 4K).
  - Filmes MP4, MKV, com dois áudios e com áudio Dolby.
  - No iPhone, também: VLC, tela cheia, janela flutuante e tela bloqueada.
  - Pergunta o que a pessoa viu e ouviu e gera um relatório sem usuário e senha.
- `teste/mpegts.js`: mpegts.js 1.8.2 (licença Apache 2.0, em `mpegts.LICENSE.txt`), que toca o canal .ts no navegador.
- Publicar (Termux): `bash tools/publicar-web.sh`. Na primeira vez, o script cria o repositório e liga o GitHub Pages.
- Endereço: `https://dson0202-max.github.io/gt-nelson-web/`. O teste fica em `.../teste/`.
