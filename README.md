# Matrimonio Corazzato

Sito di **matrimoniocorazzato.com**, gestito nel repository [icorazzati/matrimoniocorazzato](https://github.com/icorazzati/matrimoniocorazzato).

## Struttura

- `index.html`: home provvisoria “Ci stiamo corazzando. Tornate tra poco.”, responsive e senza dipendenze esterne.
- `assets/`: personaggi originali forniti dagli sposi: Daniel, Claudia, Paolo e Mosto.
- Il carattere Anton è ospitato localmente; licenza SIL Open Font License in `assets/OFL-Anton.txt`.
- `.nojekyll`: pubblicazione dei file statici senza elaborazione Jekyll.
- `CNAME`, quando configurato: dominio personalizzato di GitHub Pages.

## Pubblicazione

GitHub Pages pubblica dal branch `main`, cartella `/ (root)`. Gli aggiornamenti a questo branch vengono pubblicati automaticamente. Il repository contiene soltanto file destinati a essere pubblici; credenziali e dati riservati non vanno aggiunti.

Il dominio da configurare nelle impostazioni Pages è `matrimoniocorazzato.com`. Su Namecheap, i record A per `@` devono puntare a `185.199.108.153`, `185.199.109.153`, `185.199.110.153` e `185.199.111.153`; il CNAME per `www` a `icorazzati.github.io`. Aggiungere prima il dominio in GitHub Pages, poi aggiornare i DNS. Conservare i record relativi alla posta elettronica.

La pagina provvisoria include `noindex, nofollow`; rimuoverlo al lancio dei contenuti definitivi.

## Anteprima locale

Dalla cartella del progetto, eseguire `python3 -m http.server 8765 --bind 127.0.0.1`, poi aprire `http://127.0.0.1:8765`.

## Riferimenti

- [Domini personalizzati su GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
- [Collegamento del dominio Namecheap](https://www.namecheap.com/support/knowledgebase/article.aspx/9645/2208/how-do-i-link-my-domain-to-github-pages/)
