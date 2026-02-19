# Polypocket — GitHub Pages

Page dédiée pour ta progression gamification (parcours 50k$, milestones, défis, streak). Hébergeable sur GitHub Pages.

## Déploiement sur GitHub Pages

### Option A : Nouveau dépôt dédié `polypocket`

1. **Créer un dépôt GitHub** nommé `polypocket` (vide, sans README).

2. **Pousser le contenu de ce dossier** comme racine du dépôt :
   ```bash
   cd /chemin/vers/Polymarket-Weather-Arbitrage-Bot
   git clone https://github.com/TON_USERNAME/polypocket.git polypocket-ghp
   cd polypocket-ghp
   cp -r ../polypocket/* .
   git add .
   git commit -m "Polypocket: page progression pour GitHub Pages"
   git push -u origin main
   ```

3. **Activer GitHub Pages** : dans le dépôt → Settings → Pages → Source : **Deploy from a branch** → Branch : **main** (ou **master**) → dossier **/ (root)** → Save.

4. **URL finale** : `https://TON_USERNAME.github.io/polypocket/`

### Option B : Depuis ce dépôt (branch ou dossier)

- Soit créer une branche `gh-pages` dont la racine contient uniquement `index.html` (copie de `polypocket/index.html`), puis dans Settings → Pages → Source : branch **gh-pages**.
- Soit publier le dossier `docs/` : copier `polypocket/` dans `docs/polypocket/`, activer Pages from **main** → **/docs** → l’URL sera `https://TON_USERNAME.github.io/Polymarket-Weather-Arbitrage-Bot/polypocket/`.

## Utilisation

1. Ouvre la page (ex. `https://TON_USERNAME.github.io/polypocket/`).
2. Saisis l’**URL de ton serveur dashboard** (ex. `https://mon-vps.com:8000` ou `http://192.168.1.10:8000`) — le serveur qui tourne avec `python scripts/serve_dashboard.py`.
3. Clique sur **Enregistrer**. La page appelle `GET /api/gamification` sur cette URL et affiche ta progression.
4. L’URL est stockée dans le navigateur (localStorage) pour les prochaines visites.

**Important** : le serveur dashboard doit autoriser CORS (les réponses incluent déjà `Access-Control-Allow-Origin: *` pour `/api/gamification`). Si tu accèdes à l’API en HTTPS depuis une page GitHub Pages en HTTPS, le serveur doit être en HTTPS ou accepter les requêtes depuis `https://TON_USERNAME.github.io`.
