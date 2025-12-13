## Intégration au projet Home Trainer

Notre module est destiné à être intégré au projet global du Home Trainer lors du second semestre.

Dans une version finale du Home Trainer, ce module pourrait être positionné
**à proximité du guidon**, afin de faciliter la prise des mesures de constantes vitales.
Ce placement permettrait à l’utilisateur de poser naturellement ses doigts sur les capteurs pendant l’effort, sans perturber sa posture et son activité.

Le module est conçu pour un utilisateur à la fois. 
Les données de fréquence cardiaque et de conductivité de la peau permettraient :
- un **suivi en temps réel** de l’effort pendant la séance,
- une **analyse** des performances au cours de l’entraînement.

L’architecture basée sur MQTT et Node-RED facilite l’intégration de ce module dans un système plus large, en complément d’autres modules développées par les autres groupes (par exemple l'authentification via Carte Etudiante).



## Ouverture – Améliorations possibles et perspectives

Le nombre de capteurs utilisés dans ce projet était limité, mais c'était suffisant car leur mise en œuvre était déjà une charge de travail importante.

Une perspective d’amélioration majeure concernerait la **qualité et la fiabilité des capteurs** utilisés. 
Le capteur de fréquence cardiaque, en particulier, nécessite :
- une pression constante du doigt,
- des conditions de luminosité favorables,
ce qui rend son usage difficile et peu fiable pour une utilisation réelle sur lHome Trainer.

Il en est de même pour le capteur de conductivité de la peau.

D’un point de vue logiciel, des améliorations pourraient être apportées au traitement des données, notamment :
- un filtrage plus robuste, //alias chat qui a écrit jsp quoi mettre
- une personnalisation des seuils selon l’utilisateur,
- une exploitation plus poussée des données après la séance.


## Critique et limites du système

jsp
