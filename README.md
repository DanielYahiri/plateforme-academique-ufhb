# Plateforme académique de la Classe Étoile (UFR Mathématiques et Informatique, UFHB)

Plateforme web de la Classe Étoile de l'UFR Mathématiques et Informatique de l'Université Félix Houphouët-Boigny. Elle regroupe les ressources de la licence, de la L1 à la L3 : sujets de devoirs et d'examens, TD, supports de cours, ainsi que le suivi des promotions et de ce que deviennent les « Étoilés » après la licence.

**Site en ligne :** https://classe-etoile-plateforme-academique-ufhb.onrender.com

**FastAPI · Supabase / PostgreSQL · Jinja2 · Chart.js · Render**

## Le point de départ

La Classe Étoile est la classe d'excellence de l'UFR Mathématiques et Informatique de l'UFHB, à Cocody. Ses étudiants sont sélectionnés parmi les meilleurs bacheliers des séries C, D et E orientés dans l'UFR ; la première promotion, de 34 étudiants, a été présentée officiellement en juillet 2022 ([Fraternité Matin](https://www.fratmat.info/article/222351/societe/universite-de-cocody/universite-fhb-de-cocody-la-premiere-classe-etoile-de-competences-mathematiques-presentee), [Koaci](https://www.koaci.com/article/2022/07/15/cote-divoire/societe/cote-divoire-incubateur-de-competences-en-mathematiques-et-physiques-34-etudiants-de-lufr-des-sciences-de-mathematiques-et-de-linformatique-selectionnes-pour-la-classe-etoile_161612.html)). À la rentrée 2026-2027, la Classe Étoile a donné naissance à la classe MPSI de l'UFR.

Avant la plateforme, les sujets de la classe étaient éparpillés entre les étudiants et difficiles à retrouver d'une promotion à l'autre. Il était aussi impossible de dire avec précision ce que devenaient les diplômés après la licence.

La plateforme répond à ces deux problèmes : elle rassemble les sujets et les supports au même endroit, et elle garde la trace des promotions et des parcours de leurs étudiants.

## En chiffres

Au 8 décembre 2026, la plateforme contient :

| Contenu | Nombre |
| --- | --- |
| Matières (L1 à L3) | 40 |
| Sujets d'examens | 79 |
| Fiches de TD | 66 |
| Supports de cours | 41 |
| Sujets de devoirs | 27 |
| Promotions suivies | 3 |

Soit 213 ressources, classées par année, niveau, matière et semestre.

## Ce que l'on peut y faire

| Rubrique | Contenu |
| --- | --- |
| Matières | Une carte par matière, puis une page qui range ses TD, devoirs, examens et supports |
| Ressources | Devoirs, examens, TD et supports, filtrables par année, niveau, matière et semestre |
| Étudiants admis | Liste des diplômés, filtrable par année de licence et par genre |
| Promotions | Admis par promotion et par genre (Chart.js), et « Où sont passés nos Étoilés ? » : un nuage de bulles des parcours après la licence |
| Conditions d'accès | Les conditions de passage pour chaque niveau |
| Beauté des Nombres | Une sélection de vidéos sur l'histoire et les curiosités des mathématiques |
| Contribuer | Envoi d'un sujet manquant et formulaire de retour, transmis par email |
| Espace administrateur | Ajout et suppression de documents, après connexion |

## Choix techniques

- **Données centralisées dans Supabase (PostgreSQL).** Les statistiques des promotions sont calculées par une vue SQL, pas stockées à la main.
- **Authentification maison** : mots de passe hachés avec bcrypt, session dans un cookie httpOnly, réinitialisation du mot de passe par email (Resend).
- **Pensé pour l'offre gratuite de Render** : les images des matières sont servies en local, les vidéos renvoient vers YouTube au lieu d'être intégrées, et une tâche planifiée interroge une route de l'API pour que la base ne se mette pas en pause.

## Architecture

```
Navigateur                      Serveur (Render)                  Base de données
Pages Jinja2 + JavaScript  →    FastAPI : pages, API /api,   →    Supabase (PostgreSQL) :
Graphiques Chart.js             authentification, emails          tables, vues, fonctions
```

## Lancer le projet en local

```bash
pip install -r requirements.txt
cp .env.example .env      # renseigner les clés Supabase et Resend
uvicorn main:app --reload
```

## Organisation du code

```
main.py            point d'entrée FastAPI
routers/           pages, API de données, authentification, emails, upload
templates/         pages Jinja2
static/            CSS, JavaScript, images des matières
scripts/           outils de maintenance (images des matières, catalogue vidéo)
```

---

YAHIRI Boh Daniel · Master 2 Data Science & IA, Université Félix Houphouët-Boigny · [LinkedIn](https://linkedin.com/in/yahiri-boh-daniel-35a532392)
