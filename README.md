# Multi-Manager Mobile (React Native)

Application Android **multi-activité** pour centraliser la gestion de :
- Stock (magasin, pharmacie, bar, boutique)
- Établissements scolaires
- Employés (tout type d'entreprise)

L'objectif est de construire une application modulable, fiable, sécurisée et extensible pour couvrir "le plus possible" de besoins métier.

## 1) Vision produit

Une seule application avec des modules activables selon le type d'organisation :

- **Module Stock**: entrées/sorties, inventaire, alertes de rupture, lots, dates d'expiration, multi-entrepôts.
- **Module Pharmacie**: ordonnances, classes thérapeutiques, suivi des lots, conformité et traçabilité.
- **Module Bar/Restaurant**: achats, stock ingrédients, recettes, consommation, caisse simplifiée.
- **Module Scolaire**: élèves, classes, enseignants, notes, présences, frais scolaires.
- **Module RH/Employés**: contrats, postes, planning, absences, paie simplifiée, évaluations.
- **Module Finance transversal**: dépenses, revenus, rapports journaliers/mensuels.

## 2) Architecture technique recommandée

- **Front mobile**: React Native + Expo + TypeScript
- **State management**: Redux Toolkit (ou Zustand si préférences)
- **Navigation**: React Navigation (stack + bottom tabs)
- **Backend**: NestJS (Node.js) + PostgreSQL
- **Auth**: JWT + refresh token + RBAC (rôles/permissions)
- **Offline-first**: SQLite local + synchronisation différée
- **Média/documents**: stockage objet (S3 compatible)
- **Monitoring**: Sentry + logs structurés

Référence détaillée: `docs/architecture.md`.

## 3) Modèle métier (domain-driven)

- **Tenant** (organisation cliente)
- **Site** (succursale/école/pharmacie)
- **User** (utilisateur)
- **Role/Permission**
- **InventoryItem**, **StockMovement**, **Supplier**
- **Student**, **Teacher**, **Classroom**, **Attendance**, **Grade**
- **Employee**, **Department**, **Contract**, **PayrollRecord**

Référence détaillée: `docs/data-model.md`.

## 4) Roadmap de livraison

### Phase 0 — Cadrage (1 semaine)
- Identifier 3 profils clients prioritaires.
- Définir MVP précis (20% fonctionnalités, 80% valeur).
- Fixer KPI (ex: réduction ruptures stock, suivi présence élèves, suivi RH).

### Phase 1 — Fondations (2 à 3 semaines)
- Auth multi-tenant
- Gestion des rôles et permissions
- UI kit commun
- Journal d'audit

### Phase 2 — MVP Modules (4 à 6 semaines)
- Stock (mouvements + inventaire)
- Scolaire (élèves + présences + notes de base)
- Employés (fiche + absences)
- Rapports simples PDF/Excel

### Phase 3 — Avancé (4 à 8 semaines)
- Pharmacie (lots/expiration avancé)
- Bar (recettes + consommation)
- Paie simplifiée
- Notifications push/WhatsApp/email

### Phase 4 — Échelle et qualité continue
- Optimisation performances
- Analytique usage produit
- Déploiement multi-région
- Programme de support & SLA

## 5) Fonctionnalités "premium" à prévoir

- Multi-langue (FR/EN)
- Thème clair/sombre
- Mode hors-ligne robuste
- Impression Bluetooth (tickets)
- Scan code-barres/QR
- Export comptable
- Workflow d'approbation (achats, dépenses, congés)

## 6) Sécurité et conformité

- Chiffrement en transit (TLS)
- Chiffrement local des données sensibles
- Permissions granulaires par module
- Journal d'accès et actions critiques
- Sauvegardes automatiques + plan de restauration

## 7) Démarrage rapide (scaffold recommandé)

```bash
npx create-expo-app@latest multi-manager-mobile --template
cd multi-manager-mobile
npx expo install @react-navigation/native @react-navigation/native-stack @react-navigation/bottom-tabs
npm i @reduxjs/toolkit react-redux zod react-hook-form axios
npx expo install expo-secure-store expo-sqlite expo-notifications
```

## 8) Next step immédiat

Si vous voulez, je peux générer ensuite une base de code complète avec:
- navigation multi-modules,
- authentification,
- structure des écrans Stock/Scolaire/RH,
- API client,
- et exemples de synchronisation offline.
