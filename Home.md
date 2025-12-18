# HomeTrainer : 

## Introduction 

Dans le cadre du cours _"Capteurs sur le vivant"_, l'objectif était de développer un module basé sur un microcontrôleur, destiné à être intégré au projet du Home Trainer. Nous avons ainsi testé différents capteurs afin de constituer un ensemble fonctionnel et réutilisable pour la suite du projet.
Il fallait ainsi utiliser plusieurs capteurs pour comprendre leur utilité et leur fonctionnement. La consigne était d'utiliser au minimum un capteur de santé.

Ce wiki permet ainsi de montrer comment utiliser un ensemble de capteurs, dans notre cas un capteur de fréquence cardiaque et de conductivité, pour obtenir des données de santé exploitables. 
<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/d20f4d0e-886d-4680-8621-6e881aacacce" width="800" />
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/5005944e-ff93-48ca-a147-0ad1d12dc97f" width="800" />
    </td>
  </tr>
  <tr>
    <td align="center"><em>Prototype</em></td>
    <td align="center"><em>Dashboard Node-RED</em></td>
  </tr>
</table>


## Composants nécessaires

Notre projet est composé de : 
- un microcontrôleur Arduino
- une breadboard
- un capteur de fréquence cardiaque KY-039
- un capteur de sudation/conductivité Grove GSR (101020052)
- un écran OLED Grove 0.96
- un dashboard Node-RED
- de fils

## Project Overview

### Principe général
Notre système mesure deux paramètres de santé : 
- la fréquence cardiaque
- la sudation

Les valeurs sont dans un premier temps mesurées via les capteurs analogiques.
Elles sont ensuite traitée par le Arduino avant d'être transmise à un serveur MQTT.
Les données sont ensuite récupérées par node-red, traitées une seconde fois, puis affichées sur l'écran OLED et le Dashboard.

### Diagramme général

Le diagramme suivant présente un aperçu général de l'ensemble des intéractions entre les différentes parties de notre prototype : 

<img width="941" height="251" alt="home_trainer_diagram drawio" src="https://github.com/user-attachments/assets/0ece3c9a-c189-4dc1-a635-0ea128b83713" />


(Réalisé sur https://app.diagrams.net/)

Le microcontrôleur Arduino publie les données sur un serveur MQTT. Node-RED assure la réception, le traitement et la visualisation des données sur un dashboard, ainsi que l’envoi de commandes vers le module embarqué, toujours via le serveur MQTT (capteur, microcontrôleur, écran oled). 
Un affichage local est également assuré par un écran OLED.
 
## Prérequis 

Il faut impérativement avoir un serveur node-red, ainsi qu'un accès à un broker MQTT
Pour la mise en œuvre du projet et la prise en main des différents capteurs, nous nous sommes appuyés sur plusieurs documentations existants.
Cette partie regroupe les principales ressources que nous avons utilisés pour la création du prototype.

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

<p align="center">
  <img src="https://github.com/user-attachments/assets/53d76a5d-bcb9-4c15-b317-039aa532f041" width="500">
</p>

-  **Capteur de conductivité de la peau Grove GSR**  
  Le capteur mesure la résistance électrique de la peau, indicateur de la sudation. La valeur analogique est également lue par le microcontrôleur.
  Les valeurs sont exprimées en ohms.
 

<p align="center">
  <img src="https://github.com/user-attachments/assets/43eaf21f-cc0d-44b4-a6ce-8ddada418024" width="500">
</p>


### Communication via MQTT

Les données sont transmises via le protocole **MQTT**.

- Le module et node-red transmetent les valeurs de fréquence cardiaque et de conductivité sur des topics MQTT.
- Le broker MQTT réceptionne les données publiées sur ses différents topic, et les partagent sur les topics "écoutés"
- Le module et node-red peuvent "écouter" certains topics du broker MQTT pour récupérer les informations partagées par ce dernier.


### Visualisation avec Node-RED

Node-RED est utilisé pour :
- recevoir les données envoyées par le module embarqué sur l'Arduino,
- appliquer un traitement logiciel complémentaire (filtrage, mise en forme),
- afficher les valeurs sur un **dashboard** (jauges, graphiques),
- déclencher des notifications sur le dashboard en fonction de seuils définis.

### Affichage sur écran OLED

En complément du dashboard, un affichage local est assuré par un écran OLED 0.96 inch :

- affichage de l’utilisateur sélectionné,
- affichage de messages du mini-jeu,

<p align="center">
  <img src="https://github.com/user-attachments/assets/f2e45d18-5aec-4ccd-9b23-1e7491cef6a0" width="400">
</p>

L’écran est dirigé par le microcontrôleur à partir des informations reçues via MQTT (ou générées localement).


### Schéma électrique simplifié   
Le schéma électrique ci-dessous illustre les connexions principales entre le microcontrôleur, les capteurs et l’écran OLED.
<p align="center">
  <img src="https://github.com/user-attachments/assets/aed76f8f-8430-4fd6-8cc9-46963b93d3dc" width="800">
</p>
<p align="center">
  <em>Schéma électrique simplifié du module embarqué.</em>
</p>

Pour ce qui est du capteur de conductivité, il possède une broche NC (Not Connected), non utilisée et volontairement laissée non connectée.

## Screenshot flow
<img width="1579" height="870" alt="image" src="https://github.com/user-attachments/assets/5034797e-7d96-4765-bd3d-702d6f418068" />

### Flow Node-RED – HeartBeat (topic `homeTrainerCastres/Group1-A/HeartBeat`)

Cette partie du flow Node-Red traite les mesures de fréquence cardiaque (BPM) envoyées via MQTT.  
Elle se découpe en deux étapes principales :
- une étape de **sanitization** (nettoyage et validation des données),
- une étape de **détection par seuils** pour le déclenchement de notifications.

<p align="center">
  <img src="https://github.com/user-attachments/assets/dde8a9a8-d65b-46e9-99a2-98414215038c" width="900">
</p>

Le MQTT reçoit des messages contenant la fréquence cardiaque (en battements par minute) dans `msg.payload`.

#### Fonction *Sanitize* – Passe-bas / passe-haut 
 
La fonction *Sanitize* joue le rôle d’un **passe-bas et passe-haut** appliqué aux valeurs de fréquence cardiaque reçues via MQTT.
Elle permet de :
- convertir la donnée reçue en valeur entière,
- filtrer les valeurs incohérentes ou impossibles (rôle de passe haut/passe bas),
- éviter l’affichage de valeurs aberrantes dues au bruit ou à des erreurs de mesure.

Une plage de valeurs comprise entre 0 et 250 BPM est considérée comme valide.
- **Passe-bas : 0 BPM**  
   Une valeur négative n’a pas de sens physiquement pour une fréquence cardiaque. Les valeurs inférieures à ce seuil sont donc considérées comme erronées.
- **Passe-haut : 250 BPM**  
   Une fréquence cardiaque supérieure à 250 BPM est rare voir impossible et incompatible avec un usage normal sur un Home Trainer.
Les valeurs supérieures à ce seuil sont généralement causées par du bruit, par un mauvais positionnement du capteur, etc.

En dehors de cet intervalle, la valeur est remplacée par 80 BPM, choisie comme valeur neutre afin de ne pas perturber les graphiques ni déclencher de fausses alertes.


### Flow Node-RED – Conductivity (topic `homeTrainerCastres/Group1-A/Conductivity`)

La même logique de passe haut/passe bas a été appliquée à la conductivité.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d00644af-90d7-4ec0-a3c1-0415349d7066" width="900">
</p>


### Système de notification – HeartBeat et Conductivity

Pour ces 2 flow, une fois les valeurs validées, elles peuvent ensuite être utilisées pour l’affichage
ou pour la génération de notifications via Node-RED.

Nous avons ainsi du déterminer des valeurs seuils pour lesquelles des messages adaptés étaient affichés :

Fréquence Cardiaque : 
- Fréquence < 30 --> message affiché "Warning, HeartBeat is way too low !"
- 30 < Fréquence < 50 --> message affiché "You might be sleeping"
- 120 < Fréquence < 200 --> message affiché "Keep exercising, it's good for your health"
- Fréquence > 200 --> message affiché "Warning, HeartBeat is way too high !"


Conductivité : 
- Conductivité < 100 --> message affiché "LIAAAAR"
- Conductivité > 1000 --> message affiché "cHILL AS A DEAD CORPSE"

Pour le choix de ces valeurs, nous les avons choisi en fonction de nos propres constantes vitales et en fonction des moyennes trouvées sur internet.


### Flow Node-RED – Select User

<p align="center">
  <img src="https://github.com/user-attachments/assets/7020aa2f-64c1-4f37-b8b7-a602507f0c81" width="900">
</p>

Le dashboard, lors de son exécution, vient ouvrir et lire un fichier de configuration dans lequel est présent différents profils d'utilisateurs. 
Lors de la sélection d'un utilisateur pour le mini-jeu, une variable globale est défini avec les données de l'utilisateur récupéré lors de la lecture.
Ainsi donc, les valeurs charnières vont changer en fonction du profil sélectionné; les messages d'erreurs vont se déclencher aux différents pallier.

### Flow Node-RED – LancerMini-Jeu

<p align="center">
  <img src="https://github.com/user-attachments/assets/ea2bb5e3-dba8-4ba3-b931-477797641470" width="900">
</p>

Quand nous appuyons sur lancer le mini-jeu, un décompte est effectué, simplement en envoyant des messages (5/4/3/2/1/run for your life) sur le serveur MQTT.
L'arduino, à la réception de ces messages, les affiches sur l'écran OLED.



Merci pour votre temps de lecture !!  :)




