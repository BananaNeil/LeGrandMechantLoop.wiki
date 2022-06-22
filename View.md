# Layout

**(Menu → View → Layout )**

![LGML_View_vue générale JPG](https://user-images.githubusercontent.com/61836797/175047277-bdb500a4-6b17-47d2-8a5f-0c90c1ca031d.jpg)


Le **Layout** par défaut (comprendre la disposition graphique de **LGML** par défaut) se compose de différents **panels** qui ont chacun leurs fonctions et leurs emplacements.

Pour afficher la disposition par défaut : **(Menu → View → Layout → Load Defaut Layout).** 

<img width="360" alt="View layout" src="https://user-images.githubusercontent.com/61836797/175047312-cfc751b9-5c8f-444c-8b07-09dfc5efe867.png">


L'interface de **LGML** est basée sur un sous-système appelé "Organic UI", qui inclut un mécanisme de "ShapeShifter”. Cela signifie que tu peux supprimer, ajouter et déplacer les différents **panels**, et ainsi modifier le **Layout**. Ensuite, tu peux sauvegarder une disposition pour revenir facilement dessus plus tard (**View → Save Current Layout**)

En fonction de ton utilisation de **LGML**, tu peux naviguer entre différents **Layout** via le menu (**View → Layout** → **[**Nom donné au layout**]**)

Tu peux aussi retrouver la disposition de ta dernière session rapidement (**View** → **Layout** → _lastSession)

La fonction **Lock Panel** présente dans le menu déroulant **View** te permettra aussi de bloquer la disposition pour éviter les fausses manipulations.

Pour afficher **LGML** en plein écran : **(Menu →View → Toggle Full Screen)** ou **F11**

<h1 id="panels"> Panels </h1>

Les **Panels** sont les différents tableaux de travail présents dans le logiciel, ils ont tous une fonction particulière et sont modulables.

- Pour afficher un **Panel**, il faut aller dans **(Menu → View)**, on y retrouve la liste des différents panels.
    
<img width="263" alt="panels" src="https://user-images.githubusercontent.com/61836797/175047367-c0e7e3e4-66fe-40cb-adca-7670c715997f.png">

    
- Pour supprimer un **panel**, tu peux cliquer sur la croix rouge à droite de son nom.
- Pour afficher un **panel** en grand, tu peux double cliquer sur le nom du **panel** en haut à gauche. Double-cliques à nouveau pour revenir à la disposition précédente.
- Les **panels** peuvent être déplacés ou tu le souhaite, en faisant un cliqué - glissé et en le déplaçant sur l’écran, des repères oranges vont apparaitre pour signaler les endroits ou il peuvent potentiellement se mettre.
- Plusieurs **panels** peuvent être placés au même endroit, ils se superposent et se comportent alors comme des onglets.

<img width="319" alt="Onglets" src="https://user-images.githubusercontent.com/61836797/175047417-afb56f78-b879-4063-a0da-ed9c779032e8.png">


<h2 id="nodeslist">Nodes (List View)</h2>

Tu peux trouver la liste de tes modules. Ce panneaux est pratique pour naviguer rapidement entre tes différents modules et afficher leur **Inspector** et position dans le **Panel Node** (2D View) en faisant un clic gauche dessus

<img width="302" alt="Node list view" src="https://user-images.githubusercontent.com/61836797/175047493-fc3bd994-2eed-4bd6-8109-20f9cccd8606.png">


<h2 id="nodes2d"> Nodes (2D View)</h2>

<img width="843" alt="Nodes 2D view" src="https://user-images.githubusercontent.com/61836797/175047678-5f23507f-8940-4108-84ec-98261bd3e057.png">

Vue spatiale de tes **Nodes** permettant de les déplacer dans l’espace et tisser les liens entres eux. Cette section te permettra de créer tes propres règles d’interactions pour avoir un contrôle temps-réel de ton système. Pour cela, tu peux maintenir le clic gauche sur une poignée à l’extrémité d’un module et relier une autre poignée en respectant le type de lien (poignée verte = data | poignée bleue = audio)

<img width="343" alt="Nodes 2D view" src="https://user-images.githubusercontent.com/61836797/175047794-67e27da5-6b6f-4bcc-a7c1-35ce1445303a.gif">


Pour modifier la taille d’un module, tu peux maintenir le clic sur les 3 petits traits en bas d’un module puis te déplacer dans l’espace

Pour gagner en visibilité, tu peux réduire le module en cliquant sur le symbole en haut à droite du module

Pour activer ou désactiver le module, tu peux appuyer sur le bouton en haut à gauche du module.

<h2 id="transport">Transport</h2>

Ce **panel** te permet de contrôler le temps dans ta composition :

<img width="343" alt="View transport" src="https://user-images.githubusercontent.com/61836797/175047941-05a63ff9-ceb3-49ed-a6fd-7b33c8ad96e7.jpg">


- Quantisation (liste déroulante) : te permet de choisir si les loops se calent sur un paramètre ou non:
    - **First loop** : pour que la première loop définisse le BPM (en fonction de la métrique choisie)
    - **Bar** : Les loops enregistrées vont se caler sur les mesures
    - **Beat** : Les loops enregistrées vont se caler sur les temps
    - **Free** : les loops ne se calent sur rien en particulier
    
    La quantisation peut être défini de façon personnalisée dans l’inspector de chacun des looper
    
- Boutons play stop (bas gauche) : permet de lancer ta composition en forçant un BPM
- **BPM** : choix du tempo
- Métrique (carrés en bas à droite) : choix de la métrique de la composition

<h2 id="presets">Presets</h2>

<img width="343" alt="presets" src="https://user-images.githubusercontent.com/61836797/175048172-052dee50-b28c-4f68-9d36-ffb238ee05e0.jpg">


Les **presets** te permettent d’enregistrer l’état de tes **modules** et leurs paramètres à un instant puis de les appeler à tout autre moment. Pour en créer un, clique sur (+) en haut à droite du pannel.

Tu peux appeler un **preset** en cliquant sur **load** à droite de ton **preset.**

<img width="351" alt="LGML preset clic droit parametres" src="https://user-images.githubusercontent.com/61836797/175048268-5a710c46-c307-4aec-bb67-06cb8275a39e.png">


Pour enregistrer des paramètres dans ton preset tu dois d’abord les rendre **presetables**. 
Pour rendre **Presetable** un paramètre tu dois faire un clic droit sur celui ci et cliquer sur **“Pressetable”**. 

Enregistrer et effacer une valeur de paramètre dans un preset : 

Une fois la valeur réglée, sur un paramètre, au clic droit sur celui-ci tu peux sélectionner : 

- **“Save to current”** pour sauver la valeur dans le preset actuellement chargé.
- **“Save to…”** pour sélectionner un autre preset dans lequel tu veux sauvegarder la valeur.
- **“Remove from current”** pour effacer la valeur dans le preset actuellement chargé.
- **“Remove from…”** pour sélectionner un autre preset dans lequel tu veux supprimer la valeur.

Pour supprimer les valeurs tu peux aussi sélectionner le preset et dans **( Inspector → Values )** cliquer sur une croix de suppression à droite de la valeur désirée

<img width="469" alt="LGML Preset Remove value" src="https://user-images.githubusercontent.com/61836797/175048505-5712d6d8-48bd-409b-97e3-9201cd4ecd81.png">


**Save Current :** Pour sauvegarder l’état général de tous les paramètres déclarés comme presetables dans le logiciel dans un **preset**, tu peux cliquer sur **save current** pour sauvegarder dans le **preset** loadé. Tu peux aussi faire clic-gauche sur un **preset** puis cliquer sur le bouton **save** dans l’**inspector** .

**Save child pressetable to current :** Sur un objet tu peux faire un clic droit “**Save child pressetable to current”** cela permet de ne sauvegarder dans le **preset** chargé que les parametres de cet objet.

Tu peux aussi créer des **sub-preset** à l’intérieur des presets en cliquant sur le petit (+) à droite d’un preset. En chargeant un **sub-preset**, cela récupérera cela chargera les valeur du preset parent en intégrants les paramètres spécifiques enregistrés **sub-preset**.

**Transitions :  (TODO)**

<h2 id="mappings"> Mappings</h2>

Les différents mapping permettent d’interface ton dispositif LGML avec d’autres logiciel ou contrôleur. 

Pour un mapping MIDI on agit de la manière suivante :

<img width="511" alt="Mapping" src="https://user-images.githubusercontent.com/61836797/175048579-a5412c40-f161-4e8b-8aa8-29a6bb87813c.png">


- **Interface** : choix de la source ;
- **Type** : type du message MIDI (CC, Note ou Pitchwheel);
- **Channel** : canal midi choisi ;
- **Number** : numéro de message CC ;
- **Learn MIDI** : activation de la détection automatique des signaux MIDI entrants ;
- **Target** : cible du mapping MIDI ;
- **Input Range** : échelle des valeurs d’entrées ;
- **Output Range** : échelle des valeurs de sorties ;
- **Outside Behaviour** : défini le comportement du mapping quand la valeur d’entrée est en dehors de l’échelle.
- **Boolean Behaviour** : défini le comportement du mapping quand la cible est un booléen (Vrai ou Faux), Non-Zéro signifie que tout ce qui est positif est **true**.

Pour un mapping Generic : 

<img width="510" alt="Mapping_Generic" src="https://user-images.githubusercontent.com/61836797/175048632-f11b7436-6f2d-4f23-ac85-45cbc3e27713.png">

Ce mapping permet de créer des connections et des échanges de variables dans LGML entre les différents modules ou avec d’autres logiciel. 

- **Source** : origine du signal ;
    
<img width="172" alt="ListeGeneric" src="https://user-images.githubusercontent.com/61836797/175048690-f4273a3e-4ee5-42fc-804e-b8bc3820fa23.png">

    
- **Target** : cible du mapping  ;
- **Input Range** : échelle des valeurs d’entrées ;
- **Output Range** : échelle des valeurs de sorties ;
- **Outside Behaviour** : défini le comportement du mapping quand la valeur d’entrée est en dehors de l’échelle.
- **Boolean Behaviour** : défini le comportement du mapping quand la cible est un booléen (Vrai ou Faux), Non-Zéro signifie que tout ce qui est positif est **true**.

<h2 id="mappingmacro">Mapping Macro :</h2>

<img width="511" alt="Mapping_macro" src="https://user-images.githubusercontent.com/61836797/175048738-b161b33d-6615-4af4-9956-9546f1ec02f7.png">


On peut choisir une valeur à mapper sur une cible dans LGML. 

- **Value** : valeur arbitraire ;
- **Target** : cible du mapping  ;
- **Input Range** : échelle des valeurs d’entrées ;
- **Output Range** : échelle des valeurs de sorties ;
- **Outside Behaviour** : défini le comportement du mapping quand la valeur d’entrée est en dehors de l’échelle.
- **Boolean Behaviour** : défini le comportement du mapping quand la cible est un booléen (Vrai ou Faux), Non-Zéro signifie que tout ce qui est positif est **true**.

<h2 id="interfaces">Interfaces</h2>

**LGML** donne la possibilité d’interagir avec des systèmes extérieur et d’autres protocoles grâce à des modules contrôleurs appelés Interfaces.  

<h3 id="midi">MIDI</h3>

LGML peut communiquer avec différents systèmes notamment avec le protocole MIDI. Ce système permet de faire les mapping correspondant aux types de contrôles matériel voulu par l’utilisateurice.  

- **Log Incoming Data** : indicateur de réception de données MIDI ;
- **Log Outgoing Data** : indicateur d’envoi de données MIDI ;
- **Devices** : choix des dispositifs MIDI d’entrées et de sorties ;
- **Is Connected** : indicateur de connection d’appareil MIDI.

<img width="503" alt="Midi_Interfaces" src="https://user-images.githubusercontent.com/61836797/175048961-a0a7f42b-6687-4587-9e2c-95ca5237ef63.png">


Si tu veux envoyer des données MIDI à un autre logiciel sur le même ordinateur (comme Ableton Live) tu auras besoin d'un **MIDI Loopback,** qui te permettra de créer des périphériques MIDI virtuels sur ton ordinateur, que tu peux utiliser en Output sur Chataigne et en Input sur ton autre logiciel.

- Sur MacOS, tu peux utiliser le "Gestionnaire de Bus IAC"
- Sur Windows, je recommande personnellement **[[loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html)](https://www.tobias-erichsen.de/software/loopmidi.html)**, qui est gratuit, simple, stable et permet de créer autant de périphériques virtuels que tu veux.

Tu peux même envoyer des données MIDI sur un autre ordinateur à travers le réseau en utilisant un périphérique **RTP MIDI.**

- Sur MacOS, tu peux activée "Réseau MIDI" dans le panneau "Studio MIDI"
- Sur Windows, tu peux utiliser **[[rtpMIDI](http://www.tobias-erichsen.de/software/rtpmidi.html)](http://www.tobias-erichsen.de/software/rtpmidi.html)**, qui a le même fonctionnement que le "Réseau MIDI" de Mac.

<h3 id="osc">OSC</h3>

La grande force de **LGML** est également sont interactivité via le protocole OSC. On peut alors communiquer en OSC avec d’autres logiciels, comme [[Chataigne](http://benjamin.kuperberg.fr/chataigne/en)](http://benjamin.kuperberg.fr/chataigne/en), [[Blux](http://benjamin.kuperberg.fr/blux/en)](http://benjamin.kuperberg.fr/blux/en) ou tout autres logiciels communiquant de cette manière. Dans l’**Inspector** on peut modifier le port OSC d’entrée et de sortie de cette interface et choisir combien d’entrée et de sortie. 

- **OSC Input :** La section OSC Input gère les paramètres de réception de l'OSC. *Si ton module n'a pas vocation à recevoir des messages, mais uniquement envoyer, alors je te conseille de désactiver cette section (avec le bouton rouge à gauche du titre). Dans la liste des modules dans le panel "Modules", tu verras que l'icône "Incoming Data" deviendra cachée au moment de désactiver la réception.***Local Port :** C'est le port sur lequel ton logiciel externe va envoyer les messages OSC.
- **OSC Outputs :** La section OSC Outputs gère les paramètres d'envoi des messages OSC. Si ton module n'a pas vocation à envoyer des messages, mais uniquement recevoir, alors je te conseille de désactiver cette section (avec le bouton rouge à gauche du titre). Dans la liste des modules dans le panel "Modules", tu verras que l'icône "Outgoing Data" deviendra cachée au moment de désactiver l'envoi.Tu peux créer autant d'Output que tu veux, chaque Output enverra exactement les même données au même moment au déclenchement d'une commande.
    - **Local :** Cela permet de forcer l'envoi sur le même ordinateur et ne pas utiliser le champs "Remote Host". Pratique pour basculer rapidement entre un contrôle d'ordinateur à distance ou en local.
    - **Remote host :** C'est l'adresse IP de l'ordinateur à qui tu envoies les messages OSC. Tu dois désactiver "Local" pour pouvoir utiliser ce paramètres.
    - **Remote port :** Le port sur lequel envoyer les messages.
    - **Listen to Feedback** : permet d’écouter la réponse de la source OSC.

<img width="506" alt="OSC_Interfaces" src="https://user-images.githubusercontent.com/61836797/175049057-ae63d5d5-7893-4d4d-aa2c-4b310db88c78.png">


<h2 id="inspector">Inspector (Éditeur de propriétés)</h2>

<img width="343" alt="View inspector" src="https://user-images.githubusercontent.com/61836797/175049095-e4be46a8-c1f7-4a2e-be07-5a603c4fd3c7.jpg">


L'**inspector** est ton panneau principal de paramétrage, tu vas y passer un paquet de temps ! Toutes les propriété de chaque objet sélectionné est affiché en détails dans ce panneau. 
Si tu sélectionnées un autre objet, alors l'affichage dans ce panneau changer pour montrer les propriétés de ce nouvel objet sélectionné.

<h2 id="outliner"> Outliner</h2>

<img width="343" alt="Outliner" src="https://user-images.githubusercontent.com/61836797/175049226-18bf3ecb-0c4e-46a8-9d45-6414ec5aed41.jpg">


L’**Outliner** te permet d’accéder à l’arborescence de ta session **LGML** avec tous les détails et variable de ta session. 

Tu peux cliquer sur l’oeil à droite de chaque élément pour choisir s’il est visible ou non de l’extérieur du logiciel via OSC Querry.

<h2 id="dashboard"> Dashboard</h2>

Ce **Panel** te permet de créer un tableau de bord pour interagir facilement avec ta session. Tu peux placer et personnaliser tous les éléments; tu peux aussi créer autant de **Dashboard** que tu le souhaites. 

<img width="843" alt="View Dashboard" src="https://user-images.githubusercontent.com/61836797/175049344-cbd30181-f4fe-4cb7-ae7a-38a7869223ab.jpg">


**(+)** en haut à droite te permet d’ajouter un **Dashboard**
**Edit Mode** : te permet de passer du mode personnalisation de ton **Dashboard** au mode utilisation du **Dashboard** (clic sur les boutons, glisser les sliders…)
**Snaping** : Active le magnétisme lorsque tu déplaces des objets pour faciliter les alignement

**Liste Icones** 

<img width="40" alt="icone dashboard 1" src="https://user-images.githubusercontent.com/107990569/175055165-a6833adb-b5df-4da6-b0c7-85e624733aec.png"> Aligne le côté gauche des éléments sur l'élément le plus à gauche

<img width="40" alt="icone dashboard 2" src="https://user-images.githubusercontent.com/107990569/175056099-a19892b6-6f98-4cd3-9bd8-9ca5342b13aa.png"> Centre les éléments verticalement

<img width="40" alt="icone dashboard 3" src="https://user-images.githubusercontent.com/107990569/175056119-f9fd5445-c1d2-4f4c-9567-120b8e7423e9.png"> Aligne le côté droit des éléments sur l'élément le plus à droite

<img width="40" alt="icone dashboard 4" src="https://user-images.githubusercontent.com/107990569/175056142-543251d0-e2b1-4724-96e6-5b230bff52b3.png"> Aligne le haut des éléments sur l'élément le plus haut

<img width="40" alt="icone dashboard 5" src="https://user-images.githubusercontent.com/107990569/175056181-9beb081d-f26c-4d92-a4f2-3b2765549468.png"> Centre les éléments horizontalement

<img width="40" alt="icone dashboard 6" src="https://user-images.githubusercontent.com/107990569/175056211-235f8c00-669f-42d6-b9ab-5f8f93375c54.png"> Aligne le bas des éléments sur l'élément le plus bas

<img width="40" alt="icone dashboard 7" src="https://user-images.githubusercontent.com/107990569/175056251-2d234bff-4db3-4476-9672-b00a5b36c257.png"> Réparti uniformément les éléments horizontalement

<img width="40" alt="icone dashboard 8" src="https://user-images.githubusercontent.com/107990569/175056274-760adbfc-32f2-4a5c-8fd7-63c7f475f983.png"> Réparti uniformément les éléments verticalement

<img width="40" alt="icone dashboard 9" src="https://user-images.githubusercontent.com/107990569/175056292-aba1b3da-7dfa-45a4-a9a5-51cdec89f9e4.png"> Active le magnétisme des éléments sur la grille

<img width="40" alt="icone dashboard 10" src="https://user-images.githubusercontent.com/107990569/175056311-1eac5a38-1969-412a-bcf0-6b814cc459a9.png"> Affiche la grille magnétique

<img width="90" alt="icone dashboard 11" src="https://user-images.githubusercontent.com/107990569/175056337-6943bb22-747d-41a4-b019-0e32eefa9960.png"> Modifie la taille des cellules de la grille magnétique

Pour ajouter un élement au Dashboard tu peux, sur la plupart des boutons/variables du logiciel, faire (clic droit → send to dashboard → [Nom du dashboard])

Pour personnaliser tes boutons (modifier la manière d’intéragir, le texte, les couleurs, ajouter des images…), clique sur un élement et modifie ses caractéristiques dans le **pannel** **inspector** 

<h2 id="logger">Logger</h2>

Le **Logger** est ton ami bavard. Il te donnera des infos sur tout ce qu'il se passe dans le logiciel :

- La version du logiciel
- L’adresses IP de ton ordinateur
- Si quelque chose c'est bien ou mal passé
- Les flux de communication entrants et sortants. (Preferences → OSC Remote Control → Log Incoming ou Log Outcoming)

<h2 id="parrots">Parrots</h2>

Le **pannel** **parrots** est un enregistreur, un perroquet. Il te permet d’enregistrer l’évolution d’une valeur ou d’un objet dans le temps puis de la rejouer quand tu le souhaites. Cet outil est très pratique quand tu utilises du matériel à un instant T auquel tu n’auras pas accès pendant quelques temps; afin d’enregistrer son comportement dans LGML et de le rejouer plus tard.

Pour utiliser le **parrots** sur une valeur, tu peux appuyer sur le (+) en haut à droite du **pannel**. Tu peux aussi faire (clic droit → **set in Parrot** → choix du parrot).

Ensuite, dans l’**inspector :** 

- **Current Record** : Choix du composant où enregistrer
- **Status** : état du **parrot**
- **Start Record** : démarrer l’enregistrement
- **Stop Record** : Arrêter l’enregistrement
- **Play** : jouer l’enregistrement
- **Pause** : Mettre en pause l’enregistrement
- **Stop** : Arrêter l’enregistrement
- **Trim to first Data** : Aller à la première valeur de l’enregistrement
- **Trim to last Data** : Aller à la dernière valeur de l’enregistrement
- **Force Start Value** : ***(A COMPLETER)***
- **Play progression** : état de progression de la lecture
- **Loop** : Jouer en boucle
- **Targets** : choix des éléments à enregistrer dans le record
- **Records** : Liste des fichiers d’enregistrements

<h2 id="thedetective"> The Detective</h2>

**The Detective** te permet de suivre l’évolution d’un paramètre dans le temps.

clic droit sur un paramètre → **watch this with the detective**

<h2 id="warnings">Warnings</h2>

Le panneau **Warning** rassemble toutes les erreurs détectées dans le logiciel comme des liens cassés, des serveurs OSC ou TCP mal initialisés, etc.

<h2 id="help">Help</h2>

Ce panneau est un pense-bête idéal pour commencer, et t'affichera des informations et des raccourcis clavier sur l'élément que tu survoles avec la souris.