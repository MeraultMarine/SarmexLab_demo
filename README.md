# SarmexLab : présentation du projet

**Outil bio-informatique d'exploration de variants génétiques issus de séquençage haut débit (NGS)**

Développé par **Marine Mérault** (étudiante en L3 double diplôme Informatique et
Sciences de la Vie, Université Paris-Saclay, site de Versailles) lors d'un stage
volontaire au **département de génétique de l'hôpital Henri Mondor (AP-HP), Créteil**,
de juillet à août 2026.

Projet réalisé en collaboration avec le **Dr Serge Pissard** et le
**Dr Alix de Becdelièvre**.

> **Le code source de SarmexLab n'est pas public.**
> Il s'agit d'un projet propriétaire, lié à un contexte de génétique médicale.
> Toute publication, modification ou utilisation commerciale requiert la validation
> de l'autrice, du Dr Serge Pissard ou du Dr Alix de Becdelièvre.
> Cette page présente uniquement le projet, avec des **données entièrement fictives** :
> aucune donnée de patient n'est publiée ici.

---

## Contexte

Le département de génétique analyse des données de séquençage pour rechercher
des variants responsables de maladies. SarmexLab permet aux médecins généticiens
et biologistes de rechercher, filtrer et comparer des variants à partir de
fichiers de séquençage annotés, sans écrire de requêtes.

## Mon rôle

- Recueil des besoins auprès des Drs Pissard et de Becdelièvre
- Conception et développement complet de l'outil, en autonomie
- Tests et itérations successives selon les retours de l'équipe
- Rédaction du guide utilisateur et du guide d'installation

## Fonctionnalités

- Recherche de variants avec filtres : qualité, type de variant, épissage, gènes
- Recherche booléenne multi-critères (ET / OU / SAUF) sur les échantillons et les variants
- Panel de gènes personnalisable (liste de gènes et de transcrits)
- Détection des hétérozygotes composés
- Gestion des variants hémizygotes
- Comparaison d'échantillons (recherche « en entonnoir »)
- Comparaison avec les fréquences de la base gnomAD
- Statistiques sur l'ensemble de la base de données
- Import et suppression de données dans une base locale
- Export des résultats (CSV, HTML, TXT)
- Protection des données sensibles : identifiants d'échantillons chiffrés
- Interface graphique

## Captures d'écran (données fictives)


## Technologies

Python · Tkinter · DuckDB · Parquet · Polars · SQL · API gnomAD · annotations SnpEff

## Compétences mobilisées

Programmation Python · bases de données et SQL · annotation et interprétation
de variants · gestion de données sensibles · documentation technique ·
travail avec des cliniciens

## Démonstration

Une démonstration est possible sur demande avec des données fictives. 
