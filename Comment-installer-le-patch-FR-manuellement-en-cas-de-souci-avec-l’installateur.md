Le patch consiste principalement en deux éléments : la traduction (on voit mal comment s’en passer) et les voix (elles, sont optionnelles). Une étape supplémentaire est à ajouter si on installe sur Steam Deck ou un autre système d’exploitation que Windows.

## Installation du patch des voix
Pour commencer, si vous prévoyez d'installer le mod qui rajoute les voix de la version évolution, il est recommandé de démarrer avec son installation avant de faire celle du patch de traduction. 
## Installation de la traduction
### Obligatoire pour tout système d’exploitation :
Premièrement, récupérer le zip contenant les fichiers du patch > [ici](".") <.\
Son contenu doit correspondre à peu près à ceci : 
<p align="center">
<img src="https://github.com/Schneitizel/SetupLiberlNews/assets/69110695/42f45b03-b2e2-493a-a542-e7ca10c082b9" width="500" height="auto">
</p>
L’extraire à la racine du jeu (typiquement pour Windows dans le dossier <code>C:\Program Files (x86)\Steam\steamapps\common\Trails in the Sky FC</code> pour Steam, <code>C:\GOG Games\Trails in the Sky FC</code> pour GOG, et de manière générale dans le dossier contenant le fichier <code>ed6_win.exe</code>).

<p align="center">
<img src="https://github.com/Schneitizel/SetupLiberlNews/assets/69110695/fe275afc-5735-4c25-a39f-6992169ee227" width="500" height="auto">
</p>


### Obligatoire pour le Steam Deck/autres OS que Windows
Pour les OS autres que Windows, c'est la dll système <code>dinput8.dll</code> qui est lancée au démarrage du jeu, et non notre dll custom. Pour dire à Steam de lancer le jeu avec notre dll, il faut se rendre dans les options de lancement de Steam et entrer la commande <code>WINEDLLOVERRIDES="dinput8=n,b" %command%</code>

![tuto launch options](https://github.com/Schneitizel/SetupLiberlNews/assets/69110695/f17052a3-c252-4b89-a306-b39ab5fafe50)

Enfin, dans le cas où on n'utilise pas Steam et où l'OS n'est pas un Windows, il faudra ajouter la variable d'environnement <code>WINEDLLOVERRIDES="dinput8=n,b" wine ed6_win.exe</code>. Ne pas hésiter à venir sur le [discord](https://discord.gg/wVaxZT5pV4) demander de l'aide si cette partie vous pose problème.

