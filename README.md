<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:DF9780,50:EDDACB,100:6CB8B0&height=220&section=header&text=Xibarru%20Dakar&fontSize=55&fontColor=2F2A27&fontAlignY=38&desc=L%27actualité%20au%20Sénégal&descAlignY=60&descSize=20" width="100%"/>

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

![ESP](https://img.shields.io/badge/ESP-UCAD-DF9780?style=flat-square)
![Année](https://img.shields.io/badge/Année-2026-6CB8B0?style=flat-square)
![Équipe](https://img.shields.io/badge/Équipe-3_développeurs-2F2A27?style=flat-square)

**Une plateforme web de consultation et de gestion d'actualités, développée en PHP natif et MySQL.**

[Présentation](#-présentation) •
[Aperçu](#-aperçu) •
[Fonctionnalités](#-fonctionnalités) •
[Architecture](#-architecture-technique) •
[Installation](#-installation) •
[Équipe](#-équipe)

<br/>

<a href="https://youtu.be/2_7BGi7fdSE">
  <img src="https://img.shields.io/badge/VOIR_LA_DÉMONSTRATION-FF0000?style=for-the-badge&logo=youtube&logoColor=white"/>
</a>

</div>

<br/>

## ✦ Présentation

**Xibarru Dakar** est une application web dynamique dédiée à la publication, à la consultation et à l'administration d'actualités.

Développée en mars 2026 dans le cadre de la Licence en Génie Logiciel et Systèmes d'Information à l'**École Supérieure Polytechnique de Dakar (ESP – UCAD)**, elle met en pratique les principes du développement full-stack, de la gestion de données relationnelles et du contrôle des accès.

Le projet a été réalisé sans framework, avec une architecture PHP modulaire et une interface personnalisée.

## ✦ Aperçu

<div align="center">

<img src="docs/screenshots/01-home.png" alt="Page d'accueil de Xibarru Dakar" width="100%"/>

<sub>Page d'accueil — Consultation et filtrage des actualités</sub>

<br/><br/>

<img src="docs/screenshots/02-login.png" alt="Interface de connexion" width="85%"/>

<sub>Authentification — Accès aux espaces de gestion</sub>

</div>

### Identité visuelle

<div align="center">

![Terracotta](https://img.shields.io/badge/Terracotta-DF9780-DF9780?style=for-the-badge)
![Turquoise](https://img.shields.io/badge/Turquoise-6CB8B0-6CB8B0?style=for-the-badge)
![Crème](https://img.shields.io/badge/Crème-EDDACB-EDDACB?style=for-the-badge)
![Blanc](https://img.shields.io/badge/Blanc-FFFDFB-FFFDFB?style=for-the-badge)
![Brun](https://img.shields.io/badge/Brun-2F2A27-2F2A27?style=for-the-badge)

Une interface aux couleurs chaleureuses, associant cartes, dégradés, badges et composants réutilisables.

</div>

## ✦ Fonctionnalités

<table>
<tr>
<td width="50%" valign="top">

### 📰 Consultation des actualités

- Affichage dynamique des articles
- Filtrage par catégorie
- Consultation détaillée
- Pagination
- Informations sur les auteurs
- Dates de publication

</td>
<td width="50%" valign="top">

### ✍️ Gestion éditoriale

- Création d'articles
- Modification des contenus
- Suppression d'articles
- Association aux catégories
- Identification des auteurs
- Validation des formulaires

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⚙️ Administration

- Gestion des utilisateurs
- Gestion des catégories
- Attribution des rôles
- Contrôle des autorisations
- Gestion des contenus

</td>
<td width="50%" valign="top">

### 🔐 Authentification

- Connexion et déconnexion
- Sessions PHP
- Vérification des mots de passe
- Protection CSRF
- Restrictions d'accès

</td>
</tr>
</table>

### Profils utilisateurs

| Visiteur | Éditeur | Administrateur |
|:---:|:---:|:---:|
| Consultation publique | Gestion éditoriale | Administration |
| Navigation par catégorie | Accès authentifié | Gestion des utilisateurs |
| Lecture des articles | Gestion des articles | Gestion des catégories |

## ✦ Architecture technique

<div align="center">

```mermaid
flowchart TD
    A["Navigateur"] --> B["HTML · CSS · JavaScript"]
    B --> C["Application PHP"]
    C --> D["Authentification et sessions"]
    C --> E["Modules de gestion"]
    E --> F["PDO"]
    D --> F
    F --> G[("MySQL")]

    style A fill:#EDDACB,stroke:#DF9780,color:#2F2A27
    style B fill:#DF9780,stroke:#DF9780,color:#2F2A27
    style C fill:#6CB8B0,stroke:#6CB8B0,color:#2F2A27
    style D fill:#EDDACB,stroke:#DF9780,color:#2F2A27
    style E fill:#EDDACB,stroke:#DF9780,color:#2F2A27
    style F fill:#6CB8B0,stroke:#6CB8B0,color:#2F2A27
    style G fill:#DF9780,stroke:#DF9780,color:#2F2A27
```

</div>

### Stack technique

| Couche | Technologies |
|:---|:---|
| **Frontend** | HTML5, CSS3, JavaScript natif |
| **Backend** | PHP 8.x |
| **Base de données** | MySQL, SQL |
| **Accès aux données** | PDO |
| **Authentification** | Sessions PHP, mots de passe hachés |
| **Environnement local** | MAMP |
| **Collaboration** | Git, GitHub, branches et pull requests |

### Organisation du code

```text
📦 Projet-BackEnd
 ┣ 📂 articles        # Gestion et consultation des articles
 ┣ 📂 categories      # Gestion des catégories
 ┣ 📂 utilisateurs    # Gestion des comptes
 ┣ 📂 config          # Configuration et connexion PDO
 ┣ 📂 database        # Script SQL d'initialisation
 ┣ 📂 includes        # Authentification et fonctions communes
 ┣ 📂 docs
 ┃ ┗ 📂 screenshots
 ┣ 📜 accueil.php
 ┣ 📜 connexion.php
 ┣ 📜 deconnexion.php
 ┣ 📜 entete.php
 ┣ 📜 init.php
 ┣ 📜 menu.php
 ┣ 📜 main.js
 ┣ 📜 style.css
 ┗ 📜 README.md
```

### Modèle de données

```mermaid
erDiagram
    UTILISATEURS ||--o{ ARTICLES : redige
    CATEGORIES ||--o{ ARTICLES : contient

    UTILISATEURS {
        int id PK
        varchar prenom
        varchar nom
        varchar login UK
        varchar mot_de_passe
        enum role
    }

    CATEGORIES {
        int id PK
        varchar nom UK
    }

    ARTICLES {
        int id PK
        varchar titre
        text description_courte
        longtext contenu
        int categorie_id FK
        int auteur_id FK
        datetime date_publication
    }
```

La base de données `site_actualites` utilise des clés étrangères et des contraintes d'unicité afin de préserver l'intégrité des données.

### Sécurité applicative

| Mécanisme | Implémentation |
|:---|:---|
| Authentification | `password_verify()` |
| Gestion des sessions | `session_regenerate_id()` |
| Requêtes SQL paramétrées | PDO et requêtes préparées |
| Contrôle des accès | Vérification des rôles |
| Protection CSRF | Jetons générés et vérifiés côté serveur |
| Échappement HTML | `htmlspecialchars()` |
| Validation | PHP et JavaScript |

> [!NOTE]
> Ces mécanismes ont été développés dans un contexte académique. L'application n'a pas fait l'objet d'un audit de sécurité pour une mise en production.

## ✦ Démonstration vidéo

<div align="center">

<a href="https://youtu.be/2_7BGi7fdSE">
  <img src="https://img.youtube.com/vi/2_7BGi7fdSE/hqdefault.jpg" alt="Démonstration vidéo de Xibarru Dakar" width="65%"/>
</a>

<br/>

<a href="https://youtu.be/2_7BGi7fdSE">
  <img src="https://img.shields.io/badge/Regarder_sur_YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white"/>
</a>

**Présentation originale du projet — 7 min 43 s**

<sub>Base de données · Structure du code · Démonstration fonctionnelle</sub>

</div>

## ✦ Installation

### Prérequis

![PHP](https://img.shields.io/badge/PHP-8.1+-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Requis-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PDO](https://img.shields.io/badge/Extension-pdo__mysql-6CB8B0?style=flat-square)

**1. Cloner le repository**

```bash
git clone https://github.com/saly-os/Projet-BackEnd.git
cd Projet-BackEnd
```

**2. Initialiser la base de données**

Démarrer MySQL et importer le fichier `database/site_actualites.sql` depuis phpMyAdmin ou le terminal.

> [!WARNING]
> Le script SQL supprime et recrée la base `site_actualites`. Sauvegarder toute base existante avant l'importation.

**3. Configurer l'application**

Adapter les paramètres du fichier `config/config.php` à votre environnement.

| Paramètre | Configuration locale d'origine |
|:---|:---|
| `DB_HOST` | `127.0.0.1` |
| `DB_PORT` | `8889` — MAMP |
| `DB_NAME` | `site_actualites` |
| `DB_USER` | Utilisateur MySQL local |
| `DB_PASS` | Mot de passe MySQL local |
| `APP_BASE_PATH` | Vide pour le serveur PHP intégré |

Pour une nouvelle installation, définir les identifiants des comptes de démonstration avant d'utiliser les espaces authentifiés.

**4. Lancer le serveur**

```bash
php -S 127.0.0.1:8090
```

Accéder à **http://127.0.0.1:8090/accueil.php** depuis un navigateur.

## ✦ Équipe

<div align="center">

Projet réalisé en collaboration par trois étudiants de L2 GLSI.

<table>
<tr>
<td align="center" width="33%">
<a href="https://github.com/saly-os">
<img src="https://github.com/saly-os.png?size=120" width="100px" alt="Salimata"/>
<br/>
<strong>Sokhna Salimata<br/>Ogo Seck</strong>
</a>
<br/><br/>
<img src="https://img.shields.io/badge/Full--Stack-DF9780?style=flat-square"/>
<br/><br/>
<sub>Architecture initiale<br/>Développement backend<br/>Contribution frontend<br/>Intégration et versioning</sub>
</td>
<td align="center" width="33%">
<a href="https://github.com/OMAR-XI">
<img src="https://github.com/OMAR-XI.png?size=120" width="100px" alt="Oumar"/>
<br/>
<strong>Oumar</strong>
</a>
<br/><br/>
<img src="https://img.shields.io/badge/Database-6CB8B0?style=flat-square"/>
<br/><br/>
<sub>Conception MySQL<br/>Modèle relationnel<br/>Contraintes et relations<br/>Données initiales</sub>
</td>
<td align="center" width="33%">
<a href="https://github.com/lady818">
<img src="https://github.com/lady818.png?size=120" width="100px" alt="Mame Sadio"/>
<br/>
<strong>Mame Sadio<br/>Guisse</strong>
</a>
<br/><br/>
<img src="https://img.shields.io/badge/Frontend_Validation-DF9780?style=flat-square"/>
<br/><br/>
<sub>Validation JavaScript<br/>Formulaires<br/>Authentification<br/>Interactions utilisateur</sub>
</td>
</tr>
</table>

</div>

Le développement collaboratif s'est appuyé sur des branches Git individuelles, des pull requests et l'intégration progressive des contributions.

## ✦ Contexte académique

<div align="center">

| | |
|:---|:---|
| **Établissement** | École Supérieure Polytechnique de Dakar |
| **Université** | Université Cheikh Anta Diop |
| **Formation** | Génie Logiciel et Systèmes d'Information |
| **Niveau** | L2 GLSI |
| **Année universitaire** | 2025 – 2026 |
| **Réalisation** | Mars 2026 |
| **Module** | Développement web backend |

<br/>

![Full Stack](https://img.shields.io/badge/Full--Stack_Development-DF9780?style=flat-square)
![Database](https://img.shields.io/badge/Database_Design-6CB8B0?style=flat-square)
![Security](https://img.shields.io/badge/Web_Security-EDDACB?style=flat-square)
![Teamwork](https://img.shields.io/badge/Collaborative_Development-2F2A27?style=flat-square)

<br/>

**Xibarru Dakar — L'actualité au Sénégal**

*Projet académique · ESP / UCAD · 2026*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:DF9780,50:EDDACB,100:6CB8B0&height=110&section=footer" width="100%"/>

</div>
