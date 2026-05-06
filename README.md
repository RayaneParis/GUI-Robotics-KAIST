<div align="center">

<br/>

```
 ██████╗ ██╗   ██╗██╗      ██████╗  ██████╗  ██████╗ ████████╗██╗ ██████╗███████╗
██╔════╝ ██║   ██║██║     ██╔══██╗██╔═══██╗██╔═══██╗╚══██╔══╝██║██╔════╝██╔════╝
██║  ███╗██║   ██║██║     ██████╔╝██║   ██║██║   ██║   ██║   ██║██║     ███████╗
██║   ██║██║   ██║██║     ██╔══██╗██║   ██║██║   ██║   ██║   ██║██║     ╚════██║
╚██████╔╝╚██████╔╝██║     ██║  ██║╚██████╔╝╚██████╔╝   ██║   ██║╚██████╗███████║
 ╚═════╝  ╚═════╝ ╚═╝     ╚═╝  ╚═╝ ╚═════╝  ╚═════╝    ╚═╝   ╚═╝ ╚═════╝╚══════╝
```

<h3>Interface Graphique de Visualisation Robotique</h3>

<p>
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-11557c?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Architecture-MVC-00897B?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Stage-KAIST%20%F0%9F%87%B0%F0%9F%87%B7-E8453C?style=for-the-badge"/>
</p>

<p><em>Développé lors d'un stage à <strong>KAIST — Korea Advanced Institute of Science and Technology</strong><br/>Avril 2024 → Juillet 2024</em></p>

</div>

---

## À propos

**GUI-Robotics** est une application graphique Python permettant de **visualiser, simuler et analyser** les mouvements articulaires d'un système robotique ou biomécanique.

Conçue dans un contexte de recherche, elle offre une interface claire et interactive pour explorer des données de mouvement au format CSV, avec des représentations 2D et 3D en temps réel.

---

## Fonctionnalités

### 🖥️ Interface principale

| Composant | Description |
|---|---|
| Fenêtre d'accueil | Image d'intro + boutons d'entrée / fermeture |
| Navigation par onglets | Séparation claire entre Simulation et Données |
| Indicateurs d'état | Batterie, action en cours, statut de simulation |

---

### 🤖 Onglet Simulation

Visualisation et contrôle en temps réel des mouvements articulaires.

- **Rendu 3D** des positions articulaires et connexions
- **Projection 2D** complémentaire
- Affichage des **coordonnées X, Y, Z** de chaque articulation
- Calcul et affichage du **centre de masse**
- Contrôles : démarrage / arrêt de la simulation
- Zone dédiée à la **détection de défauts**

---

### 📊 Onglet Données

Analyse graphique des fichiers CSV de mouvement.

- Sélection interactive d'une articulation
- Courbes de position selon les axes **X, Y et Z**
- Visualisation via **Matplotlib**
- Analyse de l'évolution temporelle des mouvements

---

## Architecture

Le projet suit le patron **MVC (Model — View — Controller)** :

```
Model      →   Gestion des données CSV et état de la simulation
View       →   Interface graphique, affichage 2D/3D, onglets
Controller →   Liaison modèle/vue, gestion des interactions utilisateur
```

---

## Structure du projet

```
GUI-Robotics/
│
├── main.py                  # Point d'entrée
├── README.md
├── requirements.txt
├── .gitignore
│
└── src/
    ├── controllers/
    │   └── controller.py    # Logique de contrôle
    │
    ├── models/
    │   └── model.py         # Données et état
    │
    ├── views/
    │   └── view.py          # Interface graphique
    │
    ├── performance/
    │   └── performance.py   # Mesures de performance
    │
    ├── data/
    │   ├── gait_swing_left_joint_position.csv
    │   └── updated_cleaned_gait_swing_left_joint_position.csv
    │
    └── css/
        └── style.css
```

---

## Installation

```bash
# Cloner le dépôt
git clone https://github.com/RayaneParis/GUI-Robotics.git
cd GUI-Robotics

# Installer les dépendances
pip install -r requirements.txt

# Lancer l'application
python main.py
```

---

## Contexte

Ce projet a été développé lors d'un stage de recherche au **KAIST (Korea Advanced Institute of Science and Technology)**, en Corée du Sud, d'avril à juillet 2024.

Il s'inscrit dans un domaine à l'intersection de la **robotique**, de la **simulation de mouvement** et de la **visualisation de données**, avec pour ambition de rendre accessibles et lisibles des données articulaires brutes dans un environnement de recherche.

---

<div align="center">

<sub>Stage réalisé à KAIST, Corée du Sud · Avril – Juillet 2024</sub>

</div>