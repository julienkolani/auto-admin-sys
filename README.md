# Auto Admin Sys

Outil d'administration système automatisé qui surveille des services et envoie des rapports sur Rocket.Chat.

## Fonctionnalités

- Surveillance de services systemctl et conteneurs Docker Compose
- Redémarrage automatique en cas de panne détectée
- Rapport d'état envoyé sur Rocket.Chat toutes les 4 heures
- Configuration via fichier `.conf` (types de services, webhooks)

## Stack technique

- Python, Docker
- Rocket.Chat API (webhooks)
- systemctl, ConfigParser, threading

## Installation

```bash
pip install -r requirements.txt
# Configurer autoadmin.conf avec vos valeurs
python autoadmin.py
```
