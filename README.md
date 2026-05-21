# CineTrack By Dorian Delale

Application web de suivi de films inspirée de Letterboxd, développée avec React et l'API TMDB.

## Aperçu

CineTrack permet de parcourir les films populaires, rechercher un titre, consulter la fiche complète d'un film et gérer une liste personnelle de films à voir et de films vus.

## Fonctionnalités

- Page Découverte avec pagination et filtre par genre
- Recherche en temps réel avec debounce
- Fiche film complète avec casting et films similaires
- Watchlist persistée en localStorage
- Comparaison côte-à-côte de deux films
- Design responsive avec Tailwind CSS

## Technologies utilisées

- React 18
- React Router v6
- Tailwind CSS
- API TMDB
- Vite
- localStorage

## Installation

git clone https://github.com/doriandelale/cinetrack.git
cd cinetrack
npm install

Créez un fichier .env à la racine :

VITE_TMDB_KEY=votre_clé_api
VITE_TMDB_BASE=https://api.themoviedb.org/3
VITE_IMG_BASE=https://image.tmdb.org/t/p

Lancez le projet :

npm run dev

## Déploiement

L'application est déployée sur Vercel : https://cinetrackapp.vercel.app

## Crédits

Données fournies par TMDB — Projet React Formation Développeur Full Stack.