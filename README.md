# Election Analytics Platform

## Description

Plateforme d'analyse et de prédiction électorale construite avec Docker, PostgreSQL, MinIO et Dataiku DSS.

Le projet permet :

* L'intégration de données électorales françaises (2012 et 2017)
* L'intégration de données socio-économiques
* La construction d'un Data Warehouse PostgreSQL
* La préparation et la transformation des données avec Dataiku DSS
* La visualisation des résultats électoraux
* La prédiction des tendances politiques par Machine Learning

## Architecture

* Docker
* PostgreSQL 15
* MinIO Object Storage
* Dataiku DSS
* Réseau Docker privé

## Données utilisées

### Données électorales

* Résultats des élections présidentielles 2012
* Résultats des élections présidentielles 2017

### Données socio-économiques

* Taux de chômage
* Taux de pauvreté
* Revenu médian
* Nombre d'entreprises
* Nombre de ménages fiscaux

## Pipeline

1. Chargement des données brutes
2. Nettoyage des données
3. Jointure des données électorales et socio-économiques
4. Construction du dataset analytique final
5. Stockage dans PostgreSQL
6. Analyse exploratoire
7. Modélisation Machine Learning
8. Visualisation des résultats

## Machine Learning

Objectif :

Prédire la famille politique dominante d'une commune à partir des indicateurs socio-économiques et électoraux.

Variables utilisées :

* Taux de chômage
* Taux de pauvreté
* Revenu médian
* Nombre d'entreprises
* Participation électorale
* Nombre de votants
* Nombre d'inscrits

## Résultats

Le modèle permet d'identifier les tendances politiques locales et de mesurer l'influence des facteurs socio-économiques sur les comportements électoraux.

## Auteur

Projet réalisé dans le cadre d'un portfolio Data Engineering & Data Science.
