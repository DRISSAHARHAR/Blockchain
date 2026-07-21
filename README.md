# Blockchain Education System

Un projet de gestion éducative basé sur une blockchain simplifiée, conçu pour expérimenter la soumission de devoirs, la notation, les annonces et la validation de transactions via une API backend FastAPI et une interface frontend React + Vite.

## 🚀 Objectif

Ce système permet de simuler un environnement scolaire sécurisé où :
- les étudiants s’inscrivent et soumettent des devoirs,
- les enseignants créent des devoirs, publient des annonces et notent des soumissions,
- toutes les actions sont enregistrées sous forme de transactions dans une blockchain locale,
- l’intégrité de la chaîne peut être vérifiée et l’historique consulté.

## 🧩 Architecture

Structure du projet :
- `backend/` : API Python avec FastAPI.
- `frontend/` : interface React + Vite pour les interactions utilisateur.
- `docker-compose.yml` : orchestration des conteneurs frontend et backend.
- `start.sh` : script de démarrage Docker sous Linux/macOS.

## ⚙️ Technologies utilisées

Backend :
- `FastAPI`
- `Uvicorn`
- `PyCryptodome`
- `Pydantic`
- `python-multipart`

Frontend :
- `React`
- `Vite`
- `Tailwind CSS`
- `Node Forge`
- `Framer Motion`
- `Lucide React`

## 📌 Fonctionnalités principales

Backend :
- inscription d’étudiants et enseignants,
- génération de portefeuilles et de clés publiques,
- création de devoirs,
- soumission de devoirs chiffrés,
- notation et correction,
- création d’annonces,
- génération et récupération de clés de chiffrement,
- validation et export de la blockchain.

Frontend :
- interface utilisateur moderne avec React,
- formulaire d’inscription,
- tableau de bord pour enseignants et étudiants,
- affichage des annonces et des notes,
- chiffrage côté client pour les devoirs.

## 📦 Installation et exécution

### Prérequis

- Docker
- Docker Compose

### Lancer le projet

Ouvre un terminal à la racine du projet puis :

```bash
./start.sh
```

ou manuellement :

```bash
docker-compose down
docker-compose up --build -d
```

### Accès

- Frontend : `http://localhost:3000`
- Backend API : `http://localhost:8000`
- Docs Swagger FastAPI : `http://localhost:8000/docs`

## 🧪 Développement local

Si tu veux travailler sans Docker :

Backend :

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Frontend :

```bash
cd frontend
npm install
npm run dev
```

## 📁 Organisation du code

- `backend/app/main.py` : point d’entrée FastAPI.
- `backend/app/blockchain.py` : logique blockchain et transactions.
- `backend/app/crypto.py` : gestion des portefeuilles et du chiffrement.
- `backend/app/routers/` : routes API pour blockchain, étudiants et enseignants.
- `frontend/src/` : composants React et utilitaires.

## 💡 Notes

Ce projet sert de démonstration conceptuelle et éducative. La blockchain est implémentée localement pour l’apprentissage et n’est pas conçue pour un usage en production.

## 📬 Contact

N’hésite pas à explorer le code et à améliorer le système avec de nouvelles fonctionnalités !
