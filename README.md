# Megaram Casa

Ce projet est une démonstration d’architecture orientée microservices pour la gestion de films, de projections et de réservations.

## Vue d’ensemble

L’application est composée de :

- un API Gateway en Node.js/Express pour router les requêtes,
- un microservice Films en Node.js pour créer des films et les publier dans RabbitMQ,
- un microservice Projections en Node.js pour consommer les messages et exposer la programmation des séances,
- un microservice Reservations en PHP/Slim pour créer des réservations.

Cette structure permet de séparer les responsabilités métier et d’utiliser un bus de messages pour l’intégration entre services.

## Architecture

- API Gateway : port 3000
- Microservice Films : port 3001
- Microservice Projections : port 3002
- Microservice Reservations : port 3003 (via PHP/Slim)

Le flux principal est le suivant :

1. Un film est créé via le microservice Films.
2. Le film est publié dans la file RabbitMQ "films_queue".
3. Le microservice Projections consomme cette file et stocke les données de projection.
4. L’API Gateway centralise l’accès aux différents services.

## Structure du projet

- api-gateway/ : point d’entrée central et proxy HTTP
- microservice-films/ : service de gestion des films
- microservice-projections/ : service de consultation des projections
- microservice-reservations/ : service de réservation en PHP/Slim

## Fonctionnalités principales

### API Gateway
- Centralise les appels externes
- Utilise CORS, Morgan et http-proxy-middleware
- Redirige vers les microservices

### Microservice Films
- Reçoit les données d’un film
- Publie les informations dans RabbitMQ
- Expose une route d’ajout de film

### Microservice Projections
- Consomme les messages RabbitMQ
- Fournit la liste des films et la planification hebdomadaire

### Microservice Reservations
- Crée une réservation via une API Slim
- Valide les données requises

## Prérequis

Avant de lancer le projet, assurez-vous d’avoir :

- Node.js et npm
- PHP avec Composer
- RabbitMQ disponible sur localhost

## Installation

### 1. Installer les dépendances Node.js

```bash
cd api-gateway
npm install

cd ../microservice-films
npm install

cd ../microservice-projections
npm install
```

### 2. Installer les dépendances PHP

```bash
cd ../microservice-reservations
composer install
```

## Lancement des services

Ouvrez quatre terminaux séparés.

### Terminal 1 - API Gateway

```bash
cd api-gateway
node app.js
```

### Terminal 2 - Microservice Films

```bash
cd microservice-films/src
node app.js
```

### Terminal 3 - Microservice Projections

```bash
cd microservice-projections/src
node app.js
```

### Terminal 4 - Microservice Reservations

```bash
cd microservice-reservations/src/public
php -S localhost:3003
```

## Exemples d’appels

### Ajouter un film

```bash
POST http://localhost:3001/api/films
```

Exemple de corps JSON :

```json
{
  "id_film": 1,
  "titre": "Inception",
  "durée": 148,
  "lienTelechargement": "https://example.com/inception",
  "date_projection": "2026-06-10T18:30:00"
}
```

### Consulter les projections

```bash
GET http://localhost:3002/api/projections
```

### Créer une réservation

```bash
POST http://localhost:3003/api/reservations
```

Exemple de corps JSON :

```json
{
  "id_film": 1,
  "id_utilisateur": 42
}
```

## Technologies utilisées

- Node.js
- Express
- RabbitMQ
- amqplib
- PHP
- Slim Framework
- Composer

## Notes

Ce projet sert de base de démonstration pour illustrer une architecture microservices avec communication asynchrone via RabbitMQ et point d’entrée unique via un API Gateway.
