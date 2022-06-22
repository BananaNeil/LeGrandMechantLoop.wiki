# Pour commencer

[## Philosophie](#philosophie)

Source: https://prograide.com/pregunta/5868/comment-creer-un-lien-vers-une-ancre-nommee-dans-multimarkdown

**Le Grand Méchant Loop** (**LGML**) est un logiciel musical dédié au Live Looping et au mixage sonore en direct. Créé pour les spectacles de la [[Compagnie Organic Orchestra](https://organic-orchestra.com/)](https://organic-orchestra.com/) , c’est un moteur audio léger,  multi-plateforme et libre, basé sur le framework en C++ : [[Juce](https://www.juce.com/)](https://www.juce.com/). Il est entièrement contrôlable en OSC et compatible avec les formats VST et AU de plugins audio.

[## Spécifications](#specifications)

Le logiciel à été créé avec la volonté d’être le plus ouvert possible en respectant certaines contraintes : 

- Basse latence
- Multi-plateformes (OSX, Linux, Windows, Raspbery)
- Multiutilisateurs
- Compatible VST, AU
- Entièrement contrôlable en OSC, MIDI et via des scripts
- Possibilité de fonctionnement “headless” (sans interface graphique)
- Quantisation métrée et libre
- Presettable

[## Environnement de travail](#environnement)

<img width="1440" alt="LGML Vue générale (1)" src="https://user-images.githubusercontent.com/61836797/175036341-d552fac2-6abf-4d7c-a6af-f5e7604510fd.png">

Ci-dessus, un exemple de session sur **LGML**.

- Dans le cadre Violet en haut à gauche, c’est le **Menu principal**.
- Dans le cadre Jaune, la version de **LGML** utilisé est indiqué, ainsi que le nom du projet actuel.
- Dans le cadre Orange, on retrouve le pourcentage d’utilisation du CPU. Le CPU c’est le cerveau de l’ordinateur, plus le pourcentage est elevé, plus l’ordinateur aura du mal à travailler. Pour palier à une trop grande consomation de CPU, tu peux baisser la mémoire tampon de ton projet. (voir **Project Settings → Audio Settings → Audio Buffer Size)**
- Les cadres verts entourent différents **Panels** disponible sur **LGML**, ce sont les zones de travail du logiciel. Mais attention, tout ces **Panels** sont deplacable et modulables, c’est donc juste un exemple de disposition du logiciel

.