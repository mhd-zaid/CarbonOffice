# CarbonOffice

Application web construite avec Symfony, EasyAdmin et PostgreSQL, dans le cadre d'un projet académique de Mastère à l'ESGI.

## Présentation

CarbonOffice est un projet orienté développement backend autour de l'écosystème Symfony. Il s'appuie sur une base PostgreSQL et une interface d'administration fournie par EasyAdmin.

## Stack technique

- PHP / Symfony
- EasyAdmin
- PostgreSQL
- Docker
- Caddy pour le serveur web et le HTTPS local

## Démarrage local

Prérequis : Docker et Docker Compose.

1. Construire les images :
   ```bash
   docker compose build --pull --no-cache
   ```
2. Démarrer les services :
   ```bash
   docker compose up
   ```
   Ou en arrière-plan :
   ```bash
   docker compose up -d
   ```
3. Ouvrir [https://localhost](https://localhost) dans le navigateur. L'environnement local utilise un certificat TLS généré automatiquement ; le navigateur peut demander de le confirmer.
4. Consulter les journaux :
   ```bash
   docker compose logs -f
   ```
5. Arrêter les services :
   ```bash
   docker compose down --remove-orphans
   ```

## À propos

Projet académique réalisé dans le cadre du Mastère à l'ESGI. Le dépôt sert de démonstration de compétences autour de Symfony et de Docker ; aucune instance publique de démonstration n'est actuellement annoncée.
