## Intégration au projet Home Trainer

Notre module est destiné à être intégré au projet global du Home Trainer lors du second semestre.

Dans une version finale du Home Trainer, ce module pourrait être positionné proche du guidon, pour faciliter la prise des mesures de constantes vitales lors de l'utilisation.
Cela permettrait à l’utilisateur de poser naturellement ses doigts sur les capteurs pendant l’effort, sans perturber sa posture et son activité.

Notre module est conçu pour un utilisateur à la fois. 
Les données de fréquence cardiaque et de conductivité de la peau permettraient par exemple un suivi en temps réel de l’effort pendant la séance.

L’architecture reposant sur MQTT et Node-RED facilite l’intégration de ce module dans un système plus large, en complément d’autres modules développées par les autres groupes (par exemple l'authentification via Carte Etudiante pour la connexion au mini-jeu).


## Ouverture – Améliorations possibles et perspectives

Le nombre de capteurs utilisés dans ce projet était limité, mais c'était suffisant car leur mise en œuvre et surtout l'exploitation de leurs données étaient déjà une charge de travail importante.

D’un point de vue logiciel, des améliorations pourraient être apportées au traitement des données, notamment :
- un filtrage plus pertinent. Nous avons choisi des valeurs qui nous semblaient cohérentes, nous aurions pu pousser l'analyse plus loin.
- une personnalisation des seuils selon l’utilisateur,
- une exploitation plus poussée des données après la séance.


## Critique et limites du système

La principale critique de notre système serai la fiabilité des capteurs.
Le capteur de fréquence cardiaque, en particulier, nécessite :
- une pression constante du doigt,
- des conditions de luminosité favorables,
ce qui rend son usage difficile et peu fiable pour une utilisation réelle sur l'Home Trainer.

Il en est de même pour le capteur de conductivité de la peau, même si nous obtenions des valeurs plus stables.

