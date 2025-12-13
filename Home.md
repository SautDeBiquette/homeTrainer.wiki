# HomeTrainer : 

## Introduction 

Dans le cadre du cours _"Capteurs sur le vivant"_, l'objectif était de développer un module basé sur un microcontrôleur, destiné à être intégré au projet du Home Trainer. Nous avons ainsi testé différents capteurs afin de constituer un ensemble fonctionnel et réutilisable pour la suite du projet.

Ce wiki permet ainsi de montrer comment utiliser un ensemble de capteurs, dans notre cas un capteur de fréquence cardiaque et de conductivité, pour obtenir des données de santé exploitables. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/d20f4d0e-886d-4680-8621-6e881aacacce" width="45%">
  <img src="https://github.com/user-attachments/assets/5005944e-ff93-48ca-a147-0ad1d12dc97f" width="45%">
</p>
<p align="center">
  <em>Prototype et dashboard Node-RED.</em>
</p>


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

Le diagramme suivant présente un aperçu général de l'ensemble des intéractions entre les différentes parties de notre prototype : 

<img width="941" height="251" alt="home_trainer_diagram drawio" src="https://github.com/user-attachments/assets/0ece3c9a-c189-4dc1-a635-0ea128b83713" />


(si jamais je l'ai fait sur (https://app.diagrams.net/)

LE microcontrôleur Arduino publie les données via un broker MQTT. Node-RED assure la réception, le traitement et la visualisation des données sur un dashboard, ainsi que l’envoi de commandes vers le
module embarqué (capteur, microcontrôleur, écran oled). 
Un affichage local est également assuré par un écran OLED.
 
## Prérequis 

Pour la mise en œuvre du projet et la prise en main des différents capteurs, nous nous sommes appuyés sur plusieurs documentations existants.
Cette partie regroupe les principales ressources que nous avons utilisés pour la création du prototype.

### Capteurs et actionneurs utilisés

- liens vers les tutoriels d’installation de **Node-RED**  --> Etienneee je ne sais pas
- liens vers la documentation du **broker MQTT** --> Etienneee je ne sais pas 

### Capteurs et actionneurs utilisés
- **Capteur de fréquence cardiaque KY-039**  
  https://www.gotronic.fr/pj2-sen-ky039hs-manual-21-05-19-2001.pdf?srsltid=AfmBOooDyIsL9gMpcBOZ8fpbqyUdrZHV6Ha296Hgeq6orVceqvzjuY3m

- **Capteur de conductivité de la peau Grove GSR (101020052)**  
  https://wiki.seeedstudio.com/Grove-GSR_Sensor/

- **Écran OLED Grove 0.96 inch**  
  https://wiki.seeedstudio.com/Grove-OLED_Display_0.96inch/




## Fonctionnement de notre circuit

Le circuit électrique de notre projet correspond au module embarqué du HomeTrainer. 

### Signaux biologiques

Deux capteurs de santé sont utilisés :

- **Capteur de fréquence cardiaque KY-039**  
  Ce capteur délivre un signal analogique correspondant aux variations de flux sanguin détectées au niveau du doigt. Ce signal est acquis par une
  entrée analogique du microcontrôleur. 
  Les pics du signal sont détectés afin d’identifier les battements. Le temps entre deux battements successifs permet de calculer la fréquence
  cardiaque en battements par minute (BPM).

//mettre capture 'écran 

-  **Capteur de conductivité de la peau Grove GSR**  
  Le capteur mesure la résistance électrique de la peau, indicateur de la sudation. La valeur analogique est également lue par le microcontrôleur.7
  Les valeurs sont exprimées en ohms.
//mettre capture 'écran 

### Communication via MQTT

Les données sont transmises via le protocole **MQTT**.

- Le microcontrôleur transmet les valeurs de fréquence cardiaque et de conductivité sur des topics MQTT.
- Le broker MQTT joue le rôle d’intermédiaire entre le module embarqué et node-red.


### Visualisation avec Node-RED

Node-RED est utilisé pour :
- recevoir les données envoyées par le module embarqué,
- appliquer un traitement logiciel complémentaire (filtrage, mise en forme),
- afficher les valeurs sur un **dashboard** (jauges, graphiques),
- déclencher des notifications en fonction de seuils définis.

### Affichage sur écran OLED

En complément du dashboard, un affichage local est assuré par un écran OLED 0.96 inch :

- affichage de l’utilisateur sélectionné,
- affichage de messages du mini-jeu,

L’écran est dirigé par le microcontrôleur à partir des informations reçues via MQTT (ou générées localement).
//mettre capture 'écran 

### Schéma électrique simplifié   
Le schéma électrique ci-dessous illustre les connexions principales entre le microcontrôleur, les capteurs et l’écran OLED.

( https://wokwi.com/, https://app.cirkitdesigner.com/project) 

### Screenshot flow
s'articule autour de différentes fonctions 
<img width="1579" height="870" alt="image" src="https://github.com/user-attachments/assets/5034797e-7d96-4765-bd3d-702d6f418068" />


### Description code principal 
- explication code - seulement celles primordiales (visual studio et node red)
- bien bien bien expliquer les passes haut et passe bas 
- bien préciser les fonctions sanitaze et leur logique





