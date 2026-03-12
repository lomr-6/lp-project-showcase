<p align="center">
  <img src="./assets/banner.svg" alt="L//P//PROJECT Banner" width="100%"/>
</p>

<p align="center">
  <strong>Marketplace de mise en relation artisans ↔ particuliers en France</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/statut-MVP%20en%20cours-adc178?style=flat-square" alt="Statut"/>
  <img src="https://img.shields.io/badge/stack-NestJS%20%2B%20Next.js%20%2B%20React%20Native-6c584c?style=flat-square" alt="Stack"/>
  <img src="https://img.shields.io/badge/licence-propri%C3%A9taire-a98467?style=flat-square" alt="Licence"/>
</p>

---

## 🎯 Le projet

**L//P//PROJECT** est une plateforme web et mobile qui met en relation des particuliers avec des artisans du bâtiment en France.

Contrairement aux annuaires classiques, la plateforme offre :

- **Un profil artisan "Instagram-like"** — vitrine professionnelle avec portfolio visuel des réalisations, bio, compétences et zone d'intervention
- **Un double flux de mise en relation** — le particulier cherche un artisan (recherche active) OU publie une demande de travaux pour que les artisans viennent à lui
- **Un outil de devis sur-mesure intégré** — création, personnalisation et envoi de devis directement depuis la plateforme
- **Une messagerie sécurisée en temps réel** — échanges fluides entre artisans et particuliers
- **Un système d'avis vérifiés** — uniquement après un échange effectif, pour garantir l'authenticité

---

## 📸 Aperçu

> *Screenshots à venir — MVP en cours de développement.*

<p align="center">
  <img src="./assets/screenshot-placeholder.svg" alt="Aperçu de l'application" width="80%"/>
</p>

---

## 🛠 Stack technique

### Backend
| | |
|---|---|
| **Framework** | NestJS + TypeScript |
| **Base de données** | PostgreSQL + PostGIS |
| **ORM** | TypeORM |
| **Cache** | Redis |
| **Auth** | JWT + OAuth (Google / Apple) |
| **Temps réel** | Socket.io |
| **Emails** | Brevo |

### Frontend Web
| | |
|---|---|
| **Framework** | Next.js + TypeScript |
| **UI** | Shadcn/ui (Radix + Tailwind CSS) |
| **Carte** | Leaflet + OpenStreetMap |

### Frontend Mobile
| | |
|---|---|
| **Framework** | React Native + Expo |

### Infrastructure
| | |
|---|---|
| **Hébergement** | VPS OVH (Docker Compose) |
| **Architecture** | API unique + deux fronts (web & mobile) |
| **Monorepo** | Turborepo |

---

## 🏗 Architecture

```
lp-project/
├── apps/
│   ├── api/          → Backend NestJS (Clean Architecture)
│   ├── web/          → Frontend Next.js
│   └── mobile/       → React Native + Expo
├── packages/
│   └── shared/       → Types, DTOs, constantes partagés
├── turbo.json
└── package.json
```

Un backend API unique consommé par deux clients séparés (web + mobile), avec partage des types TypeScript via un package commun.

---

## ✨ Fonctionnalités MVP

| Fonctionnalité | Description |
|---|---|
| **Profil artisan** | Vitrine pro avec portfolio photos, bio, secteurs d'activité, zone d'intervention |
| **Vérification SIRET** | Vérification automatique via API Sirene + fallback admin |
| **Recherche** | Par corps de métier, zone géographique, carte interactive |
| **Annonces** | Publication de demandes de travaux avec photos et niveau d'urgence |
| **Messagerie** | Communication temps réel (Socket.io) entre artisans et particuliers |
| **Avis** | Système de notation conditionné à un échange effectif |
| **Notifications** | Email (Brevo) + push mobile (Firebase Cloud Messaging) |

---

## 🎨 Direction artistique

<p align="center">
  <img src="https://img.shields.io/badge/Primary-%23adc178-adc178?style=for-the-badge" alt="Primary"/>
  <img src="https://img.shields.io/badge/Dark-%236c584c-6c584c?style=for-the-badge" alt="Dark"/>
  <img src="https://img.shields.io/badge/Secondary-%23a98467-a98467?style=for-the-badge" alt="Secondary"/>
  <img src="https://img.shields.io/badge/Background-%23f0ead2-f0ead2?style=for-the-badge" alt="Background"/>
  <img src="https://img.shields.io/badge/Surface-%23dde5b6-dde5b6?style=for-the-badge" alt="Surface"/>
</p>

Style **Clean SaaS / Minimaliste** — typographie Inter, icônes Lucide Icons, composants Shadcn/ui.

---

## 📄 Licence

Ce projet est propriétaire. Le code source n'est pas disponible publiquement.

---

<p align="center">
  <sub>Développé avec ☕ à Lyon</sub>
</p>