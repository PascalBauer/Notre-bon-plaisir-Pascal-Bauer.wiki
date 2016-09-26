## Topic :   /robotxx/cmd_vel

### donne : Les vitesses linéaires et angulaires en mètres  par seconde et  en radiant par secondes


### Ecrit part :

/robotxx/rplidar_watche_dog

/robotxx/path_follower_chorégraphic

/robotxx/robot_manager....................depuis les info de front_obstacle et de freeze

/robotxx/path_follower


### Lu part :

/robotxx/MD25



## Noeud:   /robotxx/MD25

### actions : Transforme les vitesses en énergie donnée au moteurs sur une échelle de  à 256, avec pour 0 la valeur 125 et les vitesses les plus grandes dans un sens et dans l'autre 0 et 256


### Lit dans :

/robotxx/cmd_vel................Les vitesses linéaires et angulaires en mètres  par seconde et  en radiant par secondes


###  Écrit dans :

/robotxx/odom

/robotxx/md25_input_power

/tf