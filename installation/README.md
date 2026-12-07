# Installation d'ArangoDB

Deux méthodes : **Docker** (recommandée, identique sur toutes les plateformes, c'est celle du dépôt) ou **installation native**.

Dans les deux cas, l'interface web est sur http://localhost:8529 (utilisateur `root`).

## Méthode 1 : Docker (macOS, Windows, Linux)

### 1. Installer Docker

| Plateforme | Outil | Lien |
|---|---|---|
| macOS | Docker Desktop (Apple Silicon ou Intel) | https://www.docker.com/products/docker-desktop/ |
| Windows | Docker Desktop (avec WSL 2 activé) | https://www.docker.com/products/docker-desktop/ |
| Linux | Docker Engine + plugin Compose | https://docs.docker.com/engine/install/ |

Vérifier :

```bash
docker --version
docker compose version
```

### 2. Lancer ArangoDB

Un seul conteneur :

```bash
docker run -d -p 8529:8529 -e ARANGO_ROOT_PASSWORD=motdepasse arangodb
```

Ou avec ce dépôt (ArangoDB + API FastAPI, mot de passe lu dans `.env`) :

```bash
docker compose up -d
./scripts/init.sh
```

### 3. Vérifier

Ouvrir http://localhost:8529, se connecter avec `root` et le mot de passe choisi.

### Commandes utiles

```bash
docker compose ps        # état des conteneurs
docker compose logs -f   # logs
docker compose down      # arrêter (les données restent)
docker compose down -v   # arrêter et supprimer les données
```

> Sous Windows, lancer les commandes dans PowerShell ou dans un terminal WSL. Pour `./scripts/*.sh`, utiliser WSL ou Git Bash.

## Méthode 2 : installation native

Télécharger l'installeur ou le paquet de la version 3.12 sur https://arango.ai/downloads/ puis :

| Plateforme | Étapes |
|---|---|
| **Windows** | Lancer l'installeur `.exe`, choisir le mot de passe `root`, laisser l'installeur démarrer le service `ArangoDB`. |
| **macOS** | Ouvrir le `.dmg` / l'archive, glisser l'application, la lancer ; le serveur démarre et l'interface s'ouvre. |
| **Debian / Ubuntu** | `sudo apt install ./arangodb3_*.deb`, puis définir le mot de passe `root` demandé à l'installation. |
| **RHEL / Fedora / CentOS** | `sudo dnf install ./arangodb3-*.rpm` (ou `yum`), puis définir le mot de passe `root`. |

Sous Linux, démarrer le service si l'installeur ne l'a pas fait :

```bash
sudo systemctl enable --now arangodb3
```

Les noms exacts des fichiers dépendent de la version téléchargée. Consulter la page de téléchargement pour la procédure à jour.

## Vérifier avec le client

Le serveur est `arangod`. Le client `arangosh` se connecte ainsi :

```bash
# Docker (ce dépôt)
./scripts/arangosh.sh

# Installation native
arangosh --server.endpoint tcp://127.0.0.1:8529 --server.username root
```

## Dépannage

| Problème | Piste |
|---|---|
| Port 8529 déjà utilisé | Changer le port : `-p 8530:8529`, puis http://localhost:8530 |
| `Cannot connect to the Docker daemon` | Démarrer Docker Desktop (ou `sudo systemctl start docker` sous Linux) |
| Mot de passe oublié (Docker) | `docker compose down -v` puis relancer avec un nouveau mot de passe (efface les données) |
| Apple Silicon : avertissement de plateforme | Utiliser l'image officielle `arangodb` ; Docker Desktop gère l'émulation si besoin |
