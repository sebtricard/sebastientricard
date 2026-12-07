# sebastientricard

Page de liens de Sébastien Tricard (fondateur de SPEED STRAT).

- `index.html` : la page, autonome (aucune dépendance à installer).
- `.github/workflows/deploy.yml` : à chaque push sur `main`, le site est envoyé par FTP sur l'hébergement.

## Mise en ligne

Dans Settings → Secrets and variables → Actions, créer :

- `FTP_SERVER`
- `FTP_USERNAME`
- `FTP_PASSWORD`

Adapter `server-dir` dans le workflow si le dossier du site n'est pas `/www/`.
