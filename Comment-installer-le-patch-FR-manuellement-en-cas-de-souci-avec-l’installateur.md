Le patch consiste principalement en deux éléments : la traduction (on voit mal comment s’en passer) et les voix (elles, sont optionnelles). Une étape supplémentaire est à ajouter si on installe sur Steam Deck ou un autre système d’exploitation que Windows.

## Installation du patch des voix
Pour commencer, si vous prévoyez d'installer le mod qui rajoute les voix de la version évolution, il est **obligatoire** de démarrer avec son installation avant de faire celle du patch de traduction.

En premier, récupérez cet [installateur](https://github.com/chyyran/skyinstaller/releases/tag/1.4.0), en choisissant la version appropriée selon votre système d'exploitation.

<p align="center">
<img src="https://github.com/Schneitizel/SetupLiberlNews/assets/69110695/5ba0e9ef-154a-4504-a354-dfb6e3c3a53a" width="300" height="auto">
</p>

Sélectionnez Trails in the Sky FC
<p align="center">
<img src="https://github.com/Schneitizel/SetupLiberlNews/assets/69110695/ae3a08a6-e471-43ae-8e8d-307a4c934a57" width="500" height="auto">
</p>
Puis cliquez sur "Install" et patientez jusqu'à la fin de l'installation.
<p align="center">
<img src="https://github.com/Schneitizel/SetupLiberlNews/assets/69110695/8fe3b549-5bb2-4e5d-b30e-63ac15161370" width="500" height="auto">
</p>

<h2> Installation de la traduction </h2>
<h3> Obligatoire pour tout système d’exploitation</h3>
Deux possibilités, soit passer par l'installateur de secours, soit manuellement avec le zip contenant les fichiers du patch. 
<h4>Installateur de secours</h4>
L'installateur de secours est disponible <a href="https://github.com/Schneitizel/SetupLiberlNews/releases/download/v1.0.0/ED6_FR_setup.exe">ici</a>. Lancer l'exe et cliquer sur suivant en acceptant les options par défaut (bien veiller à quand même vérifier que le patch s'installe à la racine de son jeu).
<p align="center">
<img src="https://github.com/Schneitizel/SetupLiberlNews/assets/69110695/a0ffc4fa-b2a8-4456-92b4-15cb45667221" width="500" height="auto">
</p>
Une fois l'installation terminée, vous pouvez vous arrêter là.
<h4>Zip du patch</h4>
Pour la méthode manuelle, premièrement, récupérez le zip contenant les fichiers du patch > <a href="https://drive.google.com/file/d/10S4PdFWsMYtOsiYhXqbEdgcwikDNsI7b/view?usp=drive_link">ici</a> <.

Son contenu doit correspondre à peu près à ceci : 
<p align="center">
<img src="https://github.com/Schneitizel/SetupLiberlNews/assets/69110695/42f45b03-b2e2-493a-a542-e7ca10c082b9" width="500" height="auto">
</p>
Extrayez le à la racine du jeu (typiquement pour Windows dans le dossier <code>C:\Program Files (x86)\Steam\steamapps\common\Trails in the Sky FC</code> pour Steam, <code>C:\GOG Games\Trails in the Sky FC</code> pour GOG, et de manière générale dans le dossier contenant le fichier <code>ed6_win.exe</code>).

<p align="center">
<img src="https://github.com/Schneitizel/SetupLiberlNews/assets/69110695/fe275afc-5735-4c25-a39f-6992169ee227" width="500" height="auto">
</p>


<h3> Obligatoire pour le Steam Deck/autres OS que Windows </h3>
Pour les OS autres que Windows, c'est la dll système <code>dinput8.dll</code> qui est lancée au démarrage du jeu, et non notre dll custom. Pour dire à Steam de lancer le jeu avec notre dll, il faut se rendre dans les options de lancement de Steam et entrer la commande <code>WINEDLLOVERRIDES="dinput8=n,b" %command%</code>

![tuto launch options](https://github.com/Schneitizel/SetupLiberlNews/assets/69110695/f17052a3-c252-4b89-a306-b39ab5fafe50)

Enfin, dans le cas où on n'utilise pas Steam et où l'OS n'est pas un Windows, il faudra ajouter la variable d'environnement <code>WINEDLLOVERRIDES="dinput8=n,b" wine ed6_win.exe</code>. Ne pas hésiter à venir sur le [discord](https://discord.gg/wVaxZT5pV4) demander de l'aide si cette partie vous pose problème.

