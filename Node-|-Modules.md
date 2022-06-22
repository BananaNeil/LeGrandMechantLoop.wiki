# Node | Modules

**LGML** fonctionne avec une interface nodale composée de blocs avec diverses fonctionnalités. Ces **Nodes** participent à la grande modularité du logiciel. Ces **Nodes** sont composés d’entrées et de sorties signifiés par des carrés bleus pour le son et des carrés verts pour des informations MIDI. Les **Nodes** ont chacun un **Inspector** associé ou on peut personnaliser les caractéristiques de chacun de ces modules. 

## Câbles (routing des nodes)

<img width="553" alt="LGML Câbles" src="https://user-images.githubusercontent.com/61836797/175042943-37af1840-1991-4e96-8e79-fc7c6a2f424b.png">

Dans le pannel Node 2D, l’utilisateurice peut les router le signal entre deux **Nodes** l’aide de câbles reliant ces différents objets.
On créé des câbles avec la souris entre une sortie d’un **Node** et l’entrée d’un autre. 
On peut déplacer ces câbles par drag and drop du rond bleu à leur extremité.  
En selectionnant un câble, dans l’**Inspector** on peut router le signal à l’interieur même du câble entre les sorties et entrées des nodes correspondant. Les propriétés de chacun des nodes permettent de définire le nombre d’entrées et sorties de ceux cis (cf: Num Channels dans les Nodes)

## **Audio**

### Audio In

Modules d’entrée de son, nombre de canaux d’entrée définissable par l’utilisateurice et un canal de sortie. Plusieurs paramètres sont également disponibles, le volume, l’activité (active ou non) et l’affichage du niveau (**RMS**). Le son analogique entre forcément par ce **node**.

<img width="641" alt="AudioIn_Node" src="https://user-images.githubusercontent.com/61836797/175043094-4f4adff1-7a89-41ca-9246-6241e54b59fe.png">

- **Gain** : gère le gain audio ;
- **Active** : active ou désactive l’audio ;
- **RMS** : indicateur de volume.

### Audio Output

<img width="634" alt="AudioOut_Node" src="https://user-images.githubusercontent.com/61836797/175043145-3083a9a6-283b-48aa-bfee-e2271b81ea4d.png">


Très similaire au module d’entrée mais avec les sorties.
Les paramètres sont également les mêmes. Le son analogique sort forcément du logiciel par ce **Node**.

- **Gain** : gère le gain audio ;
- **Active** : active ou désactive l’audio ;
- **RMS** : indicateur de volume.

### Audio Looper

Le boucleur constitue une partie importante de LGML. Il permet d’enregistrer des pistes audio afin de pouvoir les boucler ou les jouer par la suite. 

<img width="312" alt="AudioLooper_Node" src="https://user-images.githubusercontent.com/61836797/175043243-2e11aaf4-6bb8-4f00-af93-6f07af6e63ad.png">


Audio Looper Node

- **Is Node Playing** : s’illumine lorsque le looper est en lecture
- **Channel Per Track** : nombre de canaux audio circulant dans chaque tracks, ceci affecte le nombre d’entrées et sorties du node
- **Output Mode** : Mixed Only, Track Only, Mixed and Tracks

**Out** : sortie audio

**View** : défini quel paramètre afficher dans la vue nodale en 2D

**Track Parameters** : paramètres de track

- **Track Count** : nombre de track
- **Current Track** : track actuelle sélectionnée (utile pour les mapping)
- **Current Section** : section de track actuelle sélectionnée (utile pour les mapping)
- **Play Stop Fade** : durée en ms du fondue de sortie de la track

**Recording** : paramètres d’enregistrements :

- **Recording State :** état de l’enregistrement
- **Quantization :** mode de quantization (Default, First Loop, Bar, Beat, Free)
- **Fill Mode** : défini comment remplir le buffer quand la mesure est incomplète
- **Double Rec Mode :** défini le comportement quand le bouton REC est déjà appuyé
- **Double Rec Value** : le temps d’enregistrement défini par le mode juste au dessus.
- **Temp Mute Mode :** défini la manière de mute la mesure suivante
- **First Rec Treshold :** si le bouton Rec n’est pas enclenché, défini un seuil de détection activant l’enregistrement
- **Monitor Mode :** défini comment monitorer (Always, Armed Track, When Recording, Off)
- **Fade Time :** nombre de ms de fade entre le début et la fin de la boucle

**Controls** : permet d’enclancher des contrôles du looper

**Save and Load** : paramètres d’enregistrement et de chargement des comportements

- **Save and Load Mode** : None, Auto, Auto no Overwrite, Load only, Save Only
- **Sample Directory** : chemin directionnel pour l’enregistrement ou le chargement d’un sample
- **Save Samples** : active l’enregistrement du sample
- **Load Samples** : active le chargement du sample
- **Clear Samples** : active le clear du sample

**Tracks** : propritétés propres à chacune des pistes du looper

- **Gain** : Volume de la track
- **Active** : Mute ou non la track
- **State** : État de la track (Iddle - will record - recording - finish record)
- **Record** : Pour demarrer un enregistrement
- **Play** : Lecture de la track
- **Stop** : Arrêt de lecture de la track
- **Clear** : Supprime le contenu de la track
- **Current Beat** : Beat courant pendant la lecture du sample
- **Current Bar** : Mesure courante pendant la lecture de la boucle
- **Progression** : Progression temporelle du sample
- **Num beat** : Adapte la taille de la boucle à un nombre de mesures précises, sur 0 la lecture de la boucle se fait à la vitesse ou elle à été enregistrée. 
- **Section** : Permet d'assigner la boucle à un groupe.

### Sampler

Le sampler permet d’échantillonner une source audio en éventements sonores non quantisés et facilement déclenchables. Son **Node** est un clavier de piano. Il offre des possibilités standards comme le type de lecture [**Play Mode**] ou encore des options sur l’enveloppe (Attack, Delay, Sustain, Release). On peut également importer ou exporter les samples qui sont effectués par l’utilisateurice. 

<img width="261" alt="Sampler" src="https://user-images.githubusercontent.com/61836797/175043366-1af689ac-3106-4cc1-b5d2-760e65f56895.png">


- **Num Channels** : nombre de canal utilisé pour l’enregistrement et le jeu.
- **Monitor** : moniteur d’entrée audio.
- **Play Mode** : comment les samples sont traités (Hit Loop, Hit One Shot, Peek Continuous, Keep Hold).
- **Auto Key** : défini si le déclenchement d’une note non enregistrée se fait à partir de la note enregistrée la plus proche ou non.
- **Fade Time MS** : nombre de ms de fade entre le début et la fin du sample
- **Is Recording** : indicateur d’enregistrement
- **Clear Mode** : choix du mode de clear des notes jouées ou enregistrées
- **Clear Last Mode** : Last Played ou Last Recorded
- **Clear Last** : activation du clear last
- **Clear All Notes** : activation du Clear all notes
- **Attack** : temps de l’attaque en ms
- **Attack Curve** : forme de l’attaque
- **Decay** : temps du decay en ms
- **Sustain** : valeur de sustain en dB
- **Release** : temps du release en ms
- **Release Curve** : forme du release
- **Samples Folder** : dossier de sample
- **Export Samples** : activation de l’enregistrement des samples.

### VST

**LGML** offre la possibilité d’intégrer des **VST**s dans son interface. Tout d’abord dans les paramètres globaux, **LGML** offre la possibilité de scanner l’ensemble du disque pour trouver les VSTs **(Global Settings → VST Plugin Paths → Rescan)**. 

<img width="656" alt="VST_Node" src="https://user-images.githubusercontent.com/61836797/175043470-7a55461d-4817-4559-bbcc-f3eaccad9100.png">


VST Inspector et Caption

- **Audio Input** : choisi le nombre d’entrée audio
- **Audio Output** : choisi le nombre de sortie audio
- **VST** : sélection du VST voulu
- **Preset** : sélection du preset
- **Num Macros** : sélection du nombre de macro pour ce vst
- **Auto Bypass Macro** : choisi quel index de macro est bypass
- **Auto Bypass Range** : échelle sur laquelle le VST est bypass

### Mixer

Une fonction simple de mixage est également mise à disposition, on y choisi le nombre d’entrée et de sortie. On peut ensuite choisir de muter les entrées ou les sorties (avec le toggle [Active]), ainsi que le gain de ces pistes. L’index permet de router une entrée vers les sorties. 

<img width="525" alt="Mixer_Inspector" src="https://user-images.githubusercontent.com/61836797/175043576-a3dff906-f285-4af6-9102-9f92b10f3960.png">

<img width="213" alt="Mixer_Node" src="https://user-images.githubusercontent.com/61836797/175043623-92980ddf-9ca5-4e10-a6f6-4e80f62489fe.png">

### Spat

Dans la même philosophie que le mixer, **LGML** permet de spatialiser le son. On peut personnaliser cette interface avec un nombre d’entrée et de sortie définies. Les différents Mode permettent de définir le type de spatialisation et leur forme. Ce **node** permet de faire de la quadriphonie par exemple. 

- **Audio Input** : nombre d’entrées
- **Audio Output** : nombre de sorties
- **Mode** : mode de spatialisation (Circle ou Free)
- **Position** : position du point
- **Radius** : taille des cercles
- **Circle Radius** : écartement des cercles
- **Circle Angle** : rotation des cercles
    
<img width="387" alt="Spat_Inspector" src="https://user-images.githubusercontent.com/61836797/175043882-bc07cad2-4b2c-4e99-9234-2f7b9a6e663e.png">

    
    Spat Inspector
    
<img width="538" alt="Spat_Node" src="https://user-images.githubusercontent.com/61836797/175043917-571fbb0c-73f6-4425-a0bc-a5439dfb891f.png">

    
    Spatialisation Node (Dual et Quadriphonie)
    

### Audio Router

Permet de router différentes entrées et différentes sorties ensemble avec différents groupes. 

<img width="608" alt="AudioRouter_Node" src="https://user-images.githubusercontent.com/61836797/175043976-78c6bb7e-72c1-4f96-860f-58cd343bf6e5.png">


Audio Router Inspector et Node

- **Audio Inputs** : nombre d’entrées audio
- **Audio Outputs** : nombre de sortie audio
- **Channels Per Group** : nombre de channel par groupe
- **Input** : sélection de l’entrée courante
- **Output** : sélection de la sortie
- **Transition** : temps de transition entre les sorties en ms

### Audio Recorder

Permet d’enregistrer du son. On peut choisir d’enregistrer de manière synchroniser avec les différents événements du dispositif LGML. 

<img width="535" alt="AudioRecorder_Node" src="https://user-images.githubusercontent.com/61836797/175044048-d076241c-83f7-4559-9913-a9e21e0dbc63.png">


Recorder Inspector et Node

- **Audio Inputs** : nombre d’entrées
- **Rec Folder** : dossier du fichier
- **Base Filename** : nom du fichier
- **Auto Rec On Play** : active l’enregistrement sur un play
- **Auto Stop on Stop** : active l’arrêt sur l’arrêt global
- **Separate Channels** : active la séparation des channels
- **Rec** : activation de l’enregistrement
- **Is Recoding** : indicateur d’enregistrements

### Audio Analysis

Permet d’analyser le son en entrée de plusieurs manières notamment en analyse fréquentielle avec une FFT. 

<img width="554" alt="AudioAnalysis_Node" src="https://user-images.githubusercontent.com/61836797/175044069-bf66f268-1b26-428d-8a53-23be8fc0f25f.png">


Audio Analysis Inspector et Node

- **Activity Treshold** : threshold de détection d’activité
- **Pitch Detection Method** : méthode de détection de la hauteur (None, MPM, YIN)
- **Keep Values** : garde en mémoire la valeur précédente quand rien n’est détecté

## **MIDI**

### MIDI IO

<img width="240" alt="MIDI IO" src="https://user-images.githubusercontent.com/33526688/175059283-c3d45b84-c7f9-48d1-a3da-adf476ab0baf.png">

- **Node** permettant un interfaçage MIDI avec des appareils externes.
- **MIDI device** : Le réglage des entrées MIDI **IN** et **OUT** permet de sélectionner l'outil avec lequel on veut communiquer en MIDI.
- **Pedal Sustain** : Si coché, le MIDI CC 64 sera interprété comme une donnée de sustain.
- **Force sustain** : Si coché, le sustain sera déterminé manuellement.
- **Force note offs on enable** : Coupe toutes les données de note MIDI lors d'un changement d'état.
- **Log incoming** messages : Affiche les données MIDI entrantes dans le **Logger**.
- **Auto Feedback** : Envoie les messages MIDI entrants à l'Output. 
- **Send clock** : Envoie une donnée de Clock à l'appareil MIDI connecté.


### MIDI Looper

**LGML** propose également un Looper MIDI fonctionnant de la même manière que l’**Audio Looper** tant au niveau de l’organisation que de l’interface mais bouclant des signaux midi. 

<img width="378" alt="MidiLooper_Node" src="https://user-images.githubusercontent.com/61836797/175044971-65bcbf14-2d09-4d40-bfcd-4a78e7936219.png">

## **Container**

Le Container permet d’optimiser l’affichage et de créer ses propres **Nodes** personnalisés à partir des fonctions décrites précédemment. 

<img width="261" alt="Container_Node" src="https://user-images.githubusercontent.com/61836797/175045003-e8e6ac65-b156-46d0-ab7e-cd30430206cd.png">


Container Node

Une fois le **Container** créé on peut cliquer sur le bouton bleu avec un clé afin d’accéder à son contenu. 

<img width="496" alt="Containeer_Contenu" src="https://user-images.githubusercontent.com/61836797/175045033-c52c3e14-a40c-478f-a773-4f495ccb2d1f.png">


Par exemple dans l’image ci-dessus on a créer une entrée et sortie audio. La sortie du **Container** sera l’**Audio Out**.