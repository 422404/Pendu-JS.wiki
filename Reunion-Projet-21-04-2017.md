## Réunion Projet 21/04/2017
### Rôle temporaires fixés
* ELyan : Recherches sur le XML pour sauvegarder les comptes côté serveur + recherche d'une méthode pour garder l'utilisateur connecté malgré le changement de page
* Morgane : Modélisation du site web
* Pierre : Modélisation UML du pendu
* Aleksandr : Modélisation UML du pendu
<br />

### Idées citées
#### Système de score
* Le score d'une partie prends en compte la difficulté, le nombre de coups perdants, le temps de résolution et la longueur du mot
* Gain de titres (en fonction d'un score global)
* Gain de skins (en fonction d'un score global)
* Historiques des highscores (personnels ou globaux)
<br />

#### Compte
* Système de question secrète en cas d'oubli du mot de passe
* Mot de passe d'au moins 8 caractères
* Données du compte stockée sur serveur, recours à une BD ? Du XML ???
<br />

#### Dictionnaires
L'utilisateur pourra choisir différents dictionnaires:
* Français
* Anglais
* Français/Anglais
L'utilisation de l'un de ces dictionnaires sera à paramétrer sur la page du compte de l'utilisateur
<br />

#### En jeu
* Le déroulement de la partie est en partie affecté par la difficulté choisie
* L'utilisateur peut entrer plus d'une lettre, a ce moment là la saisie sera prise en compte comme si l'utilisateur entrait le mot entier. Si le mot entré est le bon la partie est gagnée instantanément et le score ne prends en compte que le temps et la difficulté, sinon la partie est perdue et le score est nul
* En fin de partie, deux choix sont mis en avant, rejouer avec la même difficulté ou retourner à l'accueil.
* Quand l'utilisateur entre plus d'une lettre un message (non gênant) indique qu'il va tenter de deviner le mot entier et l'avertira sur les issues possible que cela entraînerai
<br />

#### Niveaux de difficulté
Les niveaux de difficulté influent sur divers éléments lors d'une partie.
<br />
3 niveaux de difficulté possibles:
* Facile
    * Affichage des lettres jouées, pas de pénalités en cas de saisies de celles-ci
    * Première lettre du mot affichée
    * 10 chances
* Intermédiaire
    * Affichage des lettres jouées, pénalités en cas de saisies de celles-ci
    * Lettre à un indice aléatoire affichée au début
    * 6 chances
* Difficile
    * Pas d'affichage des lettres déjà jouées
    * Aucune lettre affichée dès le début
    * 3 chances
<br />

#### Aide
L'aide peut être affichée à tout moment grâce à un bouton en bas à droite de la page.
<br />
*A été énoncé: popup dans la page (pas de rafraîchissement + un peu de transparence + fond noir + écriture claire)*