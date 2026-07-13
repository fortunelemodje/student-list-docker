# 🎓 Student List – Projet Docker (POZOS)

> Conteneurisation d'une application de gestion de liste d'étudiants à l'aide de Docker, Docker Compose et d'un registre Docker privé.

**Auteurs :** Lemodje Fortune · Djiedieu Franck · Liedji Emmanuel
**Formation :** Licence 3 – Génie Logiciel
**UE :** DevOps
**Établissement :** INUBIL / ISTAMA – Douala, Cameroun

---

## 📖 Présentation du projet

L'entreprise **POZOS** souhaite moderniser son application de gestion de la liste des étudiants. L'application existante est composée de deux modules :

- une **API REST** (écrite en Python avec Flask) qui fournit les données des étudiants (nom et âge) ;
- un **site web** (écrit en PHP) qui interroge l'API et affiche la liste des étudiants.

L'objectif de ce projet est de **conteneuriser** ces deux modules avec Docker, de les orchestrer avec Docker Compose, puis de mettre en place un **registre Docker privé** pour stocker l'image de l'API.

---

## 🏗️ Architecture

```
Navigateur  ──►  Conteneur Website (PHP/Apache)  ──►  Conteneur API (Flask, port 5000)  ──►  /data/student_age.json
                          (port 8080)                        (réseau privé Docker)
```

Les deux conteneurs communiquent sur un **réseau Docker privé**. Le site web joint l'API grâce à son nom de service (`api`), sans avoir besoin d'adresse IP.

---

## 📂 Structure du dépôt

```
student-list/
├── simple_api/
│   ├── Dockerfile            # Recette de construction de l'image API
│   ├── student_age.py        # Code de l'API Flask
│   ├── student_age.json      # Données des étudiants
│   └── requirements.txt      # Dépendances Python
├── website/
│   └── index.php             # Interface web (PHP)
├── registry/
│   ├── docker-compose.yml    # Déploiement du registre privé + interface
│   └── config.yml            # Configuration du registre (CORS)
├── images/                   # Captures d'écran des tests
├── docker-compose.yml        # Orchestration API + Website
└── README.md
```

---

## ⚙️ Prérequis

- Docker Engine
- Docker Compose
- Un port `8080` (site web) et `8081` (interface du registre) disponibles

---

## 🚀 Étape 1 – Construire et tester l'API

### Construction de l'image

Depuis le dossier `simple_api/` :

```bash
docker build -t student-api:1.0 .
```

### Lancement du conteneur

```bash
docker run -d -p 5000:5000 \
  -v $(pwd)/student_age.json:/data/student_age.json \
  --name mon-api student-api:1.0
```

### Test de l'API

```bash
curl -u toto:python -X GET http://localhost:5000/pozos/api/v1.0/get_student_ages
```

### Résultat obtenu

```json
{
  "student_ages": {
    "alice": "12",
    "bob": "13"
  }
}
```

![Test de l'API avec curl](images/etape1-curl.png)

---

## 🚀 Étape 2 – Infrastructure as Code (Docker Compose)

Le fichier `docker-compose.yml` décrit les deux services (API + site web) et les démarre ensemble sur un réseau privé.

### Lancement

```bash
docker compose up -d
```

Le site web est ensuite accessible sur **http://localhost:8080**. Un clic sur le bouton **List Student** affiche la liste des étudiants récupérée depuis l'API.

![Liste des étudiants sur le site web](images/etape2-website.png)

---

## 🚀 Étape 3 – Registre Docker privé

Un **registre Docker privé** (image `registry:2`) est déployé avec une interface web de visualisation (`joxit/docker-registry-ui`), configurés dans `registry/docker-compose.yml`.

### Lancement du registre

```bash
cd registry/
docker compose up -d
```

### Publication de l'image de l'API dans le registre

```bash
docker tag student-api:1.0 localhost:5000/student-api:1.0
docker push localhost:5000/student-api:1.0
```

L'interface du registre est accessible sur **http://localhost:8081** et affiche l'image publiée.

![Interface du registre privé](images/etape3-registry.png)

---

## 🧩 Difficultés rencontrées et solutions

| Difficulté | Solution appliquée |
|------------|--------------------|
| Docker ne démarrait pas sous WSL2 (Ubuntu 24.04) | Bascule du pare-feu sur `iptables-legacy` |
| Erreur CORS dans l'interface du registre | Ajout d'un fichier `config.yml` avec les en-têtes `Access-Control-Allow-Origin` |
| Interface du registre : erreur de connexion | Suppression de `REGISTRY_URL` pour utiliser le proxy interne nginx |

---

## ✅ Conclusion

Ce projet a permis de mettre en pratique les concepts fondamentaux de Docker :

- l'écriture d'un **Dockerfile** et la construction d'une image ;
- l'utilisation des **volumes** pour la persistance des données ;
- l'orchestration multi-conteneurs avec **Docker Compose** ;
- la mise en réseau de conteneurs ;
- le déploiement d'un **registre Docker privé**.

---

*Projet d'équipe réalisé dans le cadre de l'UE DevOps – Licence 3 Génie Logiciel.*
