# Architecture cible — Multi-Manager

## Principes

1. **Modulaire**: chaque domaine métier (Stock, Scolaire, RH, etc.) est un module activable.
2. **Multi-tenant**: isolation logique des données par organisation.
3. **Offline-first**: la continuité opérationnelle est prioritaire.
4. **API-first**: contrats versionnés pour faciliter l'évolution.

## Vue d'ensemble

- App mobile React Native (clients Android)
- API Gateway (NestJS)
- Services métiers (modulaires)
- Base PostgreSQL
- Cache + queue (Redis) pour tâches async
- Objet storage pour documents/factures/photos

## Couches backend

- `auth-service`: login, refresh token, gestion sessions
- `tenant-service`: organisations, abonnements, plans
- `inventory-service`: articles, mouvements, inventaires
- `school-service`: élèves, classes, notes, présences
- `hr-service`: employés, contrats, absences, paie
- `report-service`: exports PDF/Excel
- `notification-service`: push/sms/email

## Schéma d'autorisation

- Modèle RBAC + claims de tenant
- Permissions par module + action (`read`, `write`, `approve`, `admin`)
- Scope site/succursale pour limiter l'accès terrain

## Mode hors-ligne

- Persistance locale SQLite
- Queue locale d'actions métier (create/update)
- Stratégie de sync:
  - Pull des mises à jour serveur (versionning incrémental)
  - Push des actions locales
  - Résolution de conflits (last write + validation métier)

## Observabilité

- Traces et logs corrélés par `tenant_id`, `site_id`, `user_id`
- Alertes sur erreurs sync, API 5xx, latence
- Dashboard de santé (uptime + backlog jobs)

## Sécurité

- Rotation des clés JWT
- Secure storage mobile pour tokens
- WAF + rate limiting côté API
- Audit trail immuable des actions sensibles
