# Projet ALCASAR - Portail Captif

## Description
Déploiement d'un portail captif ALCASAR 3.7.2 sur Mageia 9 avec authentification externe OpenLDAP.

## Architecture
- VM ALCASAR : Mageia 9 - 192.168.182.1
- VM Cliente : Debian 13 - 192.168.182.5
- OpenLDAP : dc=alcasar,dc=lan (port 389)

## Fonctionnalités
- Portail captif fonctionnel
- Authentification externe LDAP
- Gestion des utilisateurs via ACC
- Logs et traçabilité

## Accès
- Interface admin : https://192.168.182.1/acc
- Portail utilisateur : http://alcasar.lan

## Auteur
Nouha Boujnah - La Plateforme Cannes - 2025/2026
