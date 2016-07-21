Installation
============
### Gazebo

Si vous avez installé ros via le paquet `ros-indigo-desktop-full`, gazebo est déjà installé, sinon installez le package `ros-indigo-simulators` et vous aurez tout le nécessaire.  

### Modèles gazebo

Clonez notre dépôt : https://github.com/PyroTeam/gazebo-rcll  
C'est une fork du dépôt de la RoboCup Logistic League, contenant tous les modèles de MPS, robotinos and co, auxquels nous avons ajouté nos modèles personnalisés.  
Placez vous sur la branche `feature/pyroRobotino` pour avoir nos modèles :  
````
git checkout -t origin/feature/pyroRobotino     # Première fois, récupération de la branche distance
git checkout feature/pyroRobotino && git pull   # Branche déjà présente en local
````

Il faut maintenant renseigner le chemin de ce dépôt de modèles à gazebo en modifiant `/usr/share/gazebo/setup.sh`.

Ajoutez les entrées suivantes en bas du fichier. **Changez la première ligne pour donner le chemin correct du dépôt de modèles** :  

````shell
export GAZEBO_RCLL=/home/user/gazebo-rcll
export GAZEBO_RESOURCE_PATH=$GAZEBO_RESOURCE_PATH:$GAZEBO_RCLL/worlds
export GAZEBO_PLUGIN_PATH=$GAZEBO_PLUGIN_PATH:$GAZEBO_RCLL/plugins/lib/gazebo
export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:$GAZEBO_RCLL/models
# To include team specific models, also add for example this line:
export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:$GAZEBO_RCLL/models/pyro
````
Assurez vous que ce `setup.sh` est bien sourcée dans votre `.bashrc` : `source /usr/share/gazebo/setup.sh`

*__NOTE__: Si vous ajoutez ces entrées directement au fichier `.bashrc`, les plugins ne seront pas trouvés quand gazebo sera lancé en tant que node ROS (ce qui sera notre cas).*
