# Souk Dyali 🛍️

Marketplace mobile (Flutter + Firebase) b7al Avito — bi3 w chri entre particuliers.

## Features

- ✅ Sign Up / Login (téléphone, ville, nom)
- ✅ Annonces: titre, photos multiples, prix, ville, description, catégorie
- ✅ 9 catégories (Immobilier, Voitures, Électronique, Mode, Emploi, Maison, Multimédia, Sport, Autres)
- ✅ Recherche + filtres (catégorie, ville, prix min/max)
- ✅ Favoris
- ✅ Chat privé lié à chaque annonce
- ✅ Profile (mes annonces, stats)

## Structure

```
lib/
├── main.dart
├── firebase_options.dart      # Auto-généré b flutterfire configure
├── core/                      # Constants, theme, widgets réutilisables, validators
├── models/                    # User, Category, Listing, Message/Chat
├── services/                  # Auth, Listing, Storage, Favorites, Chat
├── providers/                 # State management (Provider)
└── screens/
    ├── auth/                  # Login, Signup, AuthWrapper
    ├── listings/               # Discovery (accueil), Filtres, Détail annonce
    ├── create_listing/         # Publier une annonce
    ├── favorites/               # Mes favoris
    ├── chat/                    # Conversations, Chat
    ├── profile/                 # Profil utilisateur
    └── home/                    # Bottom nav + FAB
```

## Setup

### 1. Dependencies
```bash
flutter pub get
```

### 2. Firebase
```bash
npm install -g firebase-tools
firebase login
dart pub global activate flutterfire_cli
flutterfire configure
```

### 3. Firebase Console
- **Authentication** > Email/Password > Enable
- **Firestore Database** > Create database > copier `firestore.rules` dans l'onglet Rules
- **Storage** > Get started > copier `storage.rules` dans l'onglet Rules

### 4. Lancer
```bash
flutter run
```

## Database Schema

### `users/{uid}`
uid, email, name, phone, city, photoUrl, createdAt

### `users/{uid}/favorites/{listingId}`
addedAt (juste un marqueur de présence)

### `listings/{id}`
title, description, price, city, categoryId, photoUrls[], sellerId, sellerName, sellerPhotoUrl, createdAt, isActive

### `chats/{listingId_uid1_uid2}`
listingId, listingTitle, listingPhotoUrl, listingPrice, participants[], lastMessage, lastMessageTime, lastMessageSenderId

### `chats/{chatId}/messages/{id}`
senderId, text, timestamp

## Notes techniques

- Chat ID déterministe: `{listingId}_{uid1}_{uid2}` (triés) — chaque conversation est liée à une annonce précise, comme sur Avito
- Recherche/filtres: côté client (suffisant tant que le volume d'annonces reste modéré ; migrer vers Algolia/Firestore composite queries si le volume grandit)
- Suppression d'annonce = soft delete (`isActive: false`), pas de suppression physique

## Prochaines features (V2)

- Notifications push (nouveau message, annonce favorite vendue)
- Système de notation/avis vendeur
- Boost/mise en avant d'annonce (monétisation)
- Signalement d'annonces frauduleuses
- Localisation GPS précise + carte
