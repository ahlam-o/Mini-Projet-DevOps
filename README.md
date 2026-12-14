# Mini-Projet DevOps — Annuaire de Contacts (Flask + Docker + GitHub Actions)

**Université Oran 1 – Ahmed Ben Bella** | FSEA – Département Informatique | M1 SI – Matière DevOps (2026-2027)

## Membres de l'équipe (Binôme)

- **OUIKENE Ahlem**
- **ATBI Farah**

## Lien vers le dépôt et registre

- **Dépôt GitHub :** [https://github.com/ahlam-o/Mini-Projet-DevOps](https://github.com/ahlam-o/Mini-Projet-DevOps)
- **Image Docker (GHCR) :** [`ghcr.io/ahlam-o/mini-projet-devops`](https://github.com/ahlam-o/Mini-Projet-DevOps/pkgs/container/mini-projet-devops)

---

## Architecture du projet

```text
Mini-Projet-DevOps/
├── .github/
│   └── workflows/
│       └── ci-cd.yml           # Pipeline CI/CD GitHub Actions (Build, Test, Deploy)
├── docs/
│   └── images/
│       ├── pipeline-ci-cd.png  # Capture des 3 étapes CI/CD en vert
│       └── ghcr-package.png    # Capture du package publié sur GHCR
├── .dockerignore               # Fichiers exclus du contexte de build Docker
├── .gitignore                  # Fichiers ignorés par Git (.venv, __pycache__, etc.)
├── Dockerfile                  # Image Docker Python 3.11-slim pour Flask (port 5000)
├── README.md                   # Rapport et documentation du mini-projet
├── app.py                      # Application web Flask (routes /, /ajouter, /supprimer/<id>)
├── contacts.csv                # Fichier de persistance des contacts
├── requirements.txt            # Dépendances Python (Flask, pytest)
└── test_app.py                 # Suite de 4 tests automatisés Pytest
```

---

## 1. Initialisation du projet et vérification locale

1. Initialisation du dépôt Git sur la branche principale `main` et publication du code source sur GitHub.
2. Installation des dépendances et exécution de la suite de tests automatisés en local :

```bash
pip install -r requirements.txt
pytest -v
```

Les 4 tests de [`test_app.py`](test_app.py) utilisent la fixture `tmp_path` de Pytest pour valider :
- `test_page_accueil_lit_csv` : affichage de la page d'accueil (`/`) avec les contacts du CSV.
- `test_ajouter_contact_persiste_dans_csv` : ajout d'un contact via `POST /ajouter` et écriture dans le fichier CSV.
- `test_ajouter_contact_incomplet` : retour du code HTTP `400` lorsque des champs obligatoires manquent.
- `test_supprimer_contact_met_a_jour_csv` : suppression d'un contact via `POST /supprimer/<id>` et mise à jour du CSV.

---

## 2. Containerisation avec Docker

Le fichier [`Dockerfile`](Dockerfile) utilise l'image légère `python:3.11-slim`, configure les variables d'environnement Python (`PYTHONDONTWRITEBYTECODE=1` et `PYTHONUNBUFFERED=1`), installe les dépendances via `pip install --no-cache-dir -r requirements.txt`, copie `app.py` et `contacts.csv`, expose le port `5000` et démarre Flask avec `CMD ["python", "app.py"]`.

Le fichier [`.dockerignore`](.dockerignore) exclut `.git/`, `.github/`, `.venv/`, les caches, `docs/`, `README.md` et `test_app.py` du contexte de build.

### Construction de l'image Docker

```bash
docker build -t annuaire-contacts:latest .
```

### Lancement avec volume persistant (`contacts.csv`)

Pour conserver les contacts après arrêt, suppression et redémarrage du conteneur, le fichier `contacts.csv` est monté en *bind mount* sur `/app/contacts.csv` :

- **Linux / macOS / Git Bash :**
  ```bash
  docker run -d --name annuaire-contacts -p 5000:5000 -v "$(pwd)/contacts.csv:/app/contacts.csv" annuaire-contacts:latest
  ```
- **Windows PowerShell :**
  ```powershell
  docker run -d --name annuaire-contacts -p 5000:5000 -v "${PWD}\contacts.csv:/app/contacts.csv" annuaire-contacts:latest
  ```

L'interface web est accessible sur [http://localhost:5000](http://localhost:5000).

### Vérification de la persistance

1. Ajouter un contact depuis le formulaire web sur `http://localhost:5000`.
2. Arrêter et supprimer le conteneur :
   ```bash
   docker rm -f annuaire-contacts
   ```
3. Relancer un nouveau conteneur avec la même option `-v` : les contacts ajoutés précédemment sont toujours affichés et enregistrés dans `contacts.csv`.

---

## 3. Pipeline CI/CD (GitHub Actions + GHCR)

Le workflow [`.github/workflows/ci-cd.yml`](.github/workflows/ci-cd.yml) se déclenche automatiquement à chaque `push` sur la branche `main` et exécute **3 étapes séquentielles** sur `ubuntu-latest` :

1. **`build` — Build et publication GHCR :**
   - Récupération du dépôt avec `actions/checkout@v4` et configuration de Docker Buildx (`docker/setup-buildx-action@v3`).
   - Authentification à GitHub Container Registry (`ghcr.io`) via `GITHUB_TOKEN` (permission `packages: write`).
   - Génération automatique des tags `latest` et `sha-<commit>` via `docker/metadata-action@v5`.
   - Construction de l'image et publication sur `ghcr.io/ahlam-o/mini-projet-devops` avec cache GitHub Actions (`type=gha`).
2. **`test` — Tests automatisés (`needs: build`) :**
   - Configuration de Python 3.11 (`actions/setup-python@v5`), installation des dépendances (`pip install -r requirements.txt`) et exécution de `pytest -v`.
3. **`deploy` — Déployer et vérifier le conteneur (`needs: test`) :**
   - Authentification à GHCR et récupération (`docker pull`) de l'image `ghcr.io/ahlam-o/mini-projet-devops:sha-${{ github.sha }}`.
   - Démarrage du conteneur sur le port `5000` avec montage du fichier persistant : `--mount "type=bind,source=${PWD}/contacts.csv,target=/app/contacts.csv"`.
   - Vérification de disponibilité de `http://localhost:5000/`, ajout d'un contact de test via `POST /ajouter`, contrôle de son écriture dans `contacts.csv`, suppression puis redémarrage du conteneur avec le même volume pour valider la persistance des données, et nettoyage final (`docker rm --force`).

---

## 4. Captures d'écran (preuves d'exécution)

### Succès du pipeline CI/CD (3 étapes en vert : Build, Test, Deploy)

![Pipeline CI/CD GitHub Actions - 3 étapes en vert](docs/images/pipeline-ci-cd.png)

### Publication de l'image Docker dans GitHub Container Registry (GHCR)

![Image Docker publiée sur GitHub Container Registry](docs/images/ghcr-package.png)

---

## 5. Difficultés rencontrées et solutions apportées

| Difficulté rencontrée | Solution apportée |
| :--- | :--- |
| **Redirection HTTP 302 lors du test `curl` sur `/ajouter` dans le job `deploy`** : l'option `-X POST` combinée aux redirections Flask pouvait perturber la requête vers `/` après ajout d'un contact. | Suppression de `-X POST` au profit de `curl --fail --silent --show-error --data-urlencode ...` (qui envoie déjà une requête `POST`), suivie d'une vérification directe dans `contacts.csv` puis sur `/` après redémarrage. |
| **Permissions de publication sur GHCR** : par défaut, `GITHUB_TOKEN` ne dispose pas toujours des droits d'écriture pour pousser des images dans GitHub Container Registry. | Ajout explicite du bloc `permissions: { contents: read, packages: write }` dans [`.github/workflows/ci-cd.yml`](.github/workflows/ci-cd.yml). |
| **Casse du nom d'image dans GHCR** : le dépôt `Mini-Projet-DevOps` comporte des majuscules alors que les registres Docker exigent des noms en minuscules. | Définition explicite de la variable `IMAGE_NAME: ghcr.io/${{ github.repository_owner }}/mini-projet-devops` en minuscules dans le workflow. |
| **Montage du volume `contacts.csv` avec Docker** : si le fichier hôte `contacts.csv` n'existe pas lors du `docker run`, Docker crée un dossier à la place du fichier, provoquant une erreur dans Flask. | Checkout du dépôt dans le job `deploy` avant le démarrage du conteneur et utilisation de `--mount "type=bind,source=${PWD}/contacts.csv,target=/app/contacts.csv"`. |
| **Délai de démarrage du serveur Flask** : un `curl` exécuté immédiatement après `docker run -d` échoue si Flask n'écoute pas encore sur le port `5000`. | Ajout d'une boucle d'attente (jusqu'à 20 tentatives espacées de 2 secondes) avant d'envoyer les requêtes de vérification. |
