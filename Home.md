<html><body>
<!--StartFragment--><h2 id="Philosophie">Philosophie</h2>
<p>Le Grand Méchant Loop (LGML) est un logiciel musical dédié au Live Looping et au mixage sonore en direct. Créé pour les spectacles de la <a href="https://organic-orchestra.com/">Compagnie Organic Orchestra</a> , c’est un moteur audio léger,  multi-platform et libre, basé sur le framework en C++ : <a href="https://www.juce.com/">Juce</a>. Il est entièrement contrôlable en OSC et compatible avec les formats VST et AU de plugins audio.</p>
<h2 id="Specifications">Spécifications</h2>
<p>Le logiciel à été créé avec la volonté d’être le plus ouvert possible en respectant certaines contraintes :</p>
<ul>
<li>Basse latence</li>
<li>Faibles ressources</li>
<li>Multi-plateformes (OSX, Linux, Windows, Raspbery, IOS, Androïd)</li>
<li>Multiutilisateurs</li>
<li>Compatible VST, AU</li>
<li>Entièrement contrôlable en OSC</li>
<li>Possibilité de fonctionnement “headless” (sans interface graphique)</li>
<li>Quantisation métrée et libre</li>
<li>Presetable</li>
</ul>
<h2 id="environnement">Environnement de travail</h2>
<p><img src="https://user-images.githubusercontent.com/61836797/175000361-0f69f44d-0898-4a06-bf40-9cad01532172.jpg" alt="Vue générale"></p>
<h1 id="configuration">Configuration générale</h1>
<h2 id="preferences">Preferences</h2>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fc397ece-584a-473a-9670-5c7ce00edf25/Preferences.png" alt="Preferences.png"></p>
<p>Le menu de réglages des préférences est accessible via <strong>File</strong> → <strong>Preferences</strong> ou <strong>[cmd + ,]</strong>, il s’affiche alors dans l’<strong>inspector</strong>.</p>
<h3 id="startup">Startup and Update</h3>
<p><strong>Launch minimized :</strong> Lance <strong>LGML</strong> en arrière plan, accessible via la barre des taches</p>
<p><strong>Allow Multiple Instances</strong> : Autorise plusieurs instances <strong>LGML</strong> à être ouvertes en même temps.</p>
<p><strong>Check updates on startup :</strong> vérifie si de nouvelles mis à jour sont disponible au démarrage.</p>
<p><strong>Check for beta updates :</strong> vérifie si de nouvelles bêta sont disponibles au démarrage.</p>
<p><strong>Update help on startup :</strong> Mis à jour de l’aide au démarrage**.**</p>
<p><strong>Load last .lgml on startup :</strong> Charge le dernier projet au démarrage.</p>
<p><strong>Load spécific .lgml on startup :</strong> Charge un projet désigné au démarrage. ****</p>
<p><strong>File to load on startup :</strong> le projet désigné en question.</p>
<p><strong>Auto reopen crashed files :</strong> réouverture automatique des crash.</p>
<h3 id="interface">Interface</h3>
<p><strong>Close to system tray</strong> : si coché, fermer la fenêtre de <strong>LGML</strong> enlève l’affichage du logiciel mais le soft continue en tâche de fond, il se réaffiche en cliquant sur le logo accessible sur la barre des tâches.</p>
<p><strong>Front size :</strong> Réglage de la police.</p>
<p><strong>Help language :</strong> Langue de l’aide (complète en anglais - en devenir pour les autres choix)</p>
<h3 id="save">Save and load</h3>
<p><strong>Enable auto-save</strong> : Si coché un fichier de backup sera sauvegardé toutes les 5 minutes.</p>
<p><strong>Auto-save count</strong> : Nombre de fichiers de backup en tampon.</p>
<p><strong>Auto-save time</strong> : Nombre de minutes entre chaque sauvegarde de backup.</p>
<p><strong>Compress file :</strong> Compresse ou non le fichier d’enregistrement JSON, ****En ouvrant le fichier enregistré avec un editeur de texte,  la version compressée est sur une seule ligne, si elle n’est pas compressée elle sera plus lisible sur plusieurs lignes, mais le fichier est plus gros.</p>
<p><strong>Enable Crash upload :</strong> Si coché, envoi un <strong>Crash log</strong> au développeur.</p>
<p><strong>Test crash :</strong> Simule un crash test <strong>(attention)</strong></p>
<p><strong>Save logs :</strong> si coché, créer un fichier contenant les informations du <strong>logger</strong></p>
<h3 id="editing">Editing</h3>
<p><strong>Ask before removing items :</strong> Une confirmation sera demandée avant chaque suppression d’item.</p>
<p><strong>Default easing :</strong>  Mode de transition par defaut lors de la création d’un nouveau point sur une courbe.</p>
<h3 id="osc">OSC remote control</h3>
<p>Permet d’activer ou non le contrôle de <strong>LGML</strong> de manière extérieure.</p>
<p><strong>Local Port</strong> permet de régler le canal de communication.</p>
<p><strong>Log Incoming</strong> et <strong>Log Outcoming</strong> permettent d’afficher les données entrantes et sortantes dans le <strong>Logger</strong>.</p>
<h3 id="keymapping">Key Mappings</h3>
<p>Cette fenêtre permet de modifier les raccourcis clavier, des données sont implémentées par défauts.</p>
<h3 id="vst">VST plug-in Paths</h3>
<p>Permet de choisir les différentes sortes de <strong>plug-in</strong> acceptés dans <strong>LGML</strong>.</p>
<p><strong>Rescan</strong> permet de chercher les différents <strong>VST</strong> dans un dossier désigné.</p>
<h2>Project Settings…</h2>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/305bd1a2-a02b-409a-a56d-b5d2f67382f8/project_settings.png" alt="project settings.png"></p>
<p>Le menu de réglages des préférences liées au projet est accessible via <strong>File</strong> → <strong>Project settings…</strong> ou <strong>[cmd + ;]</strong>, il s’affiche alors dans l’<strong>inspector</strong>.</p>
<h3>Project Settings</h3>
<p><strong>Full screen on load</strong> : Si coché, le projet s’ouvre en plein écran à son chargement.</p>
<p><strong>Save layout in file</strong> : Si coché, le <strong>Layout</strong> du projet est sauvegardé dans le projet.</p>
<p><strong>Unlock only once</strong> : si coché, le mot de passe d’accès pour le <strong>Dashboard</strong> n’est demandé qu’une fois par session.</p>
<h3>Dashboard Settings</h3>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f8d9443d-a7c3-478b-8995-6c4c5dc99640/Dashboard_settings.png" alt="Dashboard settings.png"></p>
<p>L’activation et les réglages du <strong>Dashboard</strong> sont accessibles depuis cet onglet.</p>
<p><strong>Password</strong> : Definition d’un mot de passe d’accès pour le <strong>dashboard</strong>. La demande de mot de passe pour acceder au <strong>dashboard</strong> peut etre regler pour etre demandé une seule fois par session dans l’onglet <strong>Project Settings → Unlock Only Once.</strong></p>
<p>On peut y régler les différents paramètres d’affichages et d’accès ; des paramètres par défauts son implémentés mais réglables.</p>
<h3>Custom definition</h3>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e800680f-87c0-4ba4-9c6e-387514895b5c/custom_range.png" alt="custom range.png"></p>
<p>Permet de créer des <strong>ranges</strong> par défaut que l’on peut retrouver facilement, genre de preset de valeurs :</p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3f772bef-6d13-4162-9738-da26c5b2b41b/custom_range_preset.png" alt="custom range preset.png"></p>
<h3>Audio Settings</h3>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/43a6204a-3c4f-401a-857f-98378aa899b9/Audio_settings.png" alt="Audio settings.png"></p>
<p>Réglages des différentes entrées/sorties audio. Le bouton <strong>Test</strong> permet d’envoyer un signal audio de référence à la sortie audio et l’indicateur bleu permet de visualiser le signal sonore entrant.</p>
<p>On peut également régler la fréquence d’échantillonnage et la taille de la mémoire tampon. Des valeurs par défaut son implémentées mais peuvent être modifiées.</p>
<h2>Raccourcis / Pro tips</h2>
<h3>Édition de paramètres</h3>
<p>En général, dans le logiciel, il est bon d'essayer de faire un clic droit pour voir s'il y a plus d'options. Par exemple, un clic droit sur un paramètre dans l'<strong>inspector</strong> te permettra d'avoir des options étendues à son sujet. Tu peux modifier sa plage de valeurs [set range] (si c'est autorisé pour le paramètre), l'envoyer au <strong>Dashboard</strong>, copier son script ou son adresse de contrôle OSC.. Tu peux aussi choisir la manière de contrôler un paramètre [control mode] et ainsi faire référence à une variable extérieure</p>
<h3>Raccourcis communs</h3>
<p>Renommer un objet/module/preset : double cliques sur son nom</p>


Raccourci | Description
-- | --
(Ctrl or ⌘) + N | Creates a new file
(Ctrl or ⌘) + N |  
Creates a new file |  
(Ctrl or ⌘) + O |  
  |  


<!--EndFragment-->
</body>
</html>## Philosophie

Le Grand Méchant Loop (LGML) est un logiciel musical dédié au Live Looping et au mixage sonore en direct. Créé pour les spectacles de la [[Compagnie Organic Orchestra](https://organic-orchestra.com/)](https://organic-orchestra.com/) , c’est un moteur audio léger,  multi-platform et libre, basé sur le framework en C++ : [[Juce](https://www.juce.com/)](https://www.juce.com/). Il est entièrement contrôlable en OSC et compatible avec les formats VST et AU de plugins audio.

## Spécifications

Le logiciel à été créé avec la volonté d’être le plus ouvert possible en respectant certaines contraintes : 

- Basse latence
- Faibles ressources
- Multi-plateformes (OSX, Linux, Windows, Raspbery, IOS, Androïd)
- Multiutilisateurs
- Compatible VST, AU
- Entièrement contrôlable en OSC
- Possibilité de fonctionnement “headless” (sans interface graphique)
- Quantisation métrée et libre
- Presetable

## Environnement de travail

![LGML Vue générale.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a004b9df-4b8f-40cf-a4af-37c8c55a3eff/LGML_Vue_generale.png)

# Configuration générale

## Preferences

![Preferences.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fc397ece-584a-473a-9670-5c7ce00edf25/Preferences.png)

Le menu de réglages des préférences est accessible via **File** → **Preferences** ou **[cmd + ,]**, il s’affiche alors dans l’**inspector**.

### Startup and Update

**Launch minimized :** Lance **LGML** en arrière plan, accessible via la barre des taches

**Allow Multiple Instances** : Autorise plusieurs instances **LGML** à être ouvertes en même temps.

**Check updates on startup :** vérifie si de nouvelles mis à jour sont disponible au démarrage.

**Check for beta updates :** vérifie si de nouvelles bêta sont disponibles au démarrage.

**Update help on startup :** Mis à jour de l’aide au démarrage**.**

**Load last .lgml on startup :** Charge le dernier projet au démarrage.

**Load spécific .lgml on startup :** Charge un projet désigné au démarrage. ****

**File to load on startup :** le projet désigné en question.

**Auto reopen crashed files :** réouverture automatique des crash.

### Interface

**Close to system tray** : si coché, fermer la fenêtre de **LGML** enlève l’affichage du logiciel mais le soft continue en tâche de fond, il se réaffiche en cliquant sur le logo accessible sur la barre des tâches.

**Front size :** Réglage de la police.

**Help language :** Langue de l’aide (complète en anglais - en devenir pour les autres choix)

### Save and load

**Enable auto-save** : Si coché un fichier de backup sera sauvegardé toutes les 5 minutes.

**Auto-save count** : Nombre de fichiers de backup en tampon.

**Auto-save time** : Nombre de minutes entre chaque sauvegarde de backup.

**Compress file :** Compresse ou non le fichier d’enregistrement JSON, ****En ouvrant le fichier enregistré avec un editeur de texte,  la version compressée est sur une seule ligne, si elle n’est pas compressée elle sera plus lisible sur plusieurs lignes, mais le fichier est plus gros.

**Enable Crash upload :** Si coché, envoi un **Crash log** au développeur. 

**Test crash :** Simule un crash test **(attention)** 

**Save logs :** si coché, créer un fichier contenant les informations du **logger** 

### Editing

**Ask before removing items :** Une confirmation sera demandée avant chaque suppression d’item.

**Default easing :**  Mode de transition par defaut lors de la création d’un nouveau point sur une courbe.

### OSC remote control

Permet d’activer ou non le contrôle de **LGML** de manière extérieure.

**Local Port** permet de régler le canal de communication.

**Log Incoming** et **Log Outcoming** permettent d’afficher les données entrantes et sortantes dans le **Logger**. 

### Key Mappings

Cette fenêtre permet de modifier les raccourcis clavier, des données sont implémentées par défauts.

### VST plug-in Paths

Permet de choisir les différentes sortes de **plug-in** acceptés dans **LGML**.

**Rescan** permet de chercher les différents **VST** dans un dossier désigné.

## Project Settings…

![project settings.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/305bd1a2-a02b-409a-a56d-b5d2f67382f8/project_settings.png)

Le menu de réglages des préférences liées au projet est accessible via **File** → **Project settings…** ou **[cmd + ;]**, il s’affiche alors dans l’**inspector**.

### Project Settings

**Full screen on load** : Si coché, le projet s’ouvre en plein écran à son chargement.

**Save layout in file** : Si coché, le **Layout** du projet est sauvegardé dans le projet.

**Unlock only once** : si coché, le mot de passe d’accès pour le **Dashboard** n’est demandé qu’une fois par session.

### Dashboard Settings

![Dashboard settings.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f8d9443d-a7c3-478b-8995-6c4c5dc99640/Dashboard_settings.png)

L’activation et les réglages du **Dashboard** sont accessibles depuis cet onglet. 

**Password** : Definition d’un mot de passe d’accès pour le **dashboard**. La demande de mot de passe pour acceder au **dashboard** peut etre regler pour etre demandé une seule fois par session dans l’onglet **Project Settings → Unlock Only Once.**

On peut y régler les différents paramètres d’affichages et d’accès ; des paramètres par défauts son implémentés mais réglables.

### Custom definition

![custom range.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e800680f-87c0-4ba4-9c6e-387514895b5c/custom_range.png)

Permet de créer des **ranges** par défaut que l’on peut retrouver facilement, genre de preset de valeurs :

![custom range preset.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3f772bef-6d13-4162-9738-da26c5b2b41b/custom_range_preset.png)

### Audio Settings

![Audio settings.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/43a6204a-3c4f-401a-857f-98378aa899b9/Audio_settings.png)

Réglages des différentes entrées/sorties audio. Le bouton **Test** permet d’envoyer un signal audio de référence à la sortie audio et l’indicateur bleu permet de visualiser le signal sonore entrant.

On peut également régler la fréquence d’échantillonnage et la taille de la mémoire tampon. Des valeurs par défaut son implémentées mais peuvent être modifiées.

## Raccourcis / Pro tips

### Édition de paramètres

En général, dans le logiciel, il est bon d'essayer de faire un clic droit pour voir s'il y a plus d'options. Par exemple, un clic droit sur un paramètre dans l'**inspector** te permettra d'avoir des options étendues à son sujet. Tu peux modifier sa plage de valeurs [set range] (si c'est autorisé pour le paramètre), l'envoyer au **Dashboard**, copier son script ou son adresse de contrôle OSC.. Tu peux aussi choisir la manière de contrôler un paramètre [control mode] et ainsi faire référence à une variable extérieure

### Raccourcis communs

Renommer un objet/module/preset : double cliques sur son nom

| Raccourci | Description |
| --- | --- |
| (Ctrl or ⌘) + N | Creates a new file |
| (Ctrl or ⌘) + N  |  |
| Creates a new file  |  |
| (Ctrl or ⌘) + O  |  |
|  |  |