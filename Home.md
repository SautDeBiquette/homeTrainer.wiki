# HomeTrainer : 

## Introduction 

Dans le cadre du cours _"Capteurs sur le vivant"_, l'objectif était de développer un module basé sur un microcontrôleur, destiné à être intégré au projet du Home Trainer. Nous avons ainsi testé différents capteurs afin de constituer un ensemble fonctionnel et réutilisable pour la suite du projet.

Ce wiki permet ainsi de montrer comment utiliser l'ensemble des capteurs pour obtenir des données de santé exploitables. 

![Screenshot_20251211_190659](https://github.com/user-attachments/assets/d20f4d0e-886d-4680-8621-6e881aacacce)
<img width="916" height="953" alt="image" src="https://github.com/user-attachments/assets/5005944e-ff93-48ca-a147-0ad1d12dc97f" />
**//voir comment mettre joli les photos**

## Composants nécessaires

Notre projet est composé de : 
- un microcontrôleur Arduino
- une breadboard
- un capteur de fréquence cardiaque KY-039
- un capteur de sudation/conductivité Grove GSR (101020052)
- un écran OLED Grove 0.96
- un dashboard Node-RED
- fils

## Project Overview

### Principe général
Notre système mesure deux paramètres de santé : 
- la fréquence cardiaque
- la sudation

Les valeurs sont dans un premier temps mesurées via les capteurs analogiques.
Elles sont ensuite traitée par le Arduino avant d'être transmise via MQTT à un broker.
Les données sont ensuite envoyées sur node-red, puis affichées sur l'écran OLED et le Dashboard.

### Diagramme général
- un schéma/diagramme descriptif général **//à faire**

 
## Prérequis 
- liens vers les tutoriels d’installation de **Node-RED**
- liens vers la documentation du **broker MQTT**
- liens vers la documentation des capteurs utilisés
// à faire + phrases explicatives du genre "nous avons eu besoin pour mettre en oeuvre notre projet et faire fonctionner les capteurs de diverses documentaitons que voici : "



## Fonctionnement de notre circuit

### Schéma électrique simplifié   
( https://wokwi.com/, https://app.cirkitdesigner.com/project) 

### Screenshot flow

### Description code principal 
- explication code - seulement celles primordiales (visual studio et node red)
- bien bien bien expliquer les passes haut et passe bas 
- bien préciser les fonctions sanitaze et leur logique





