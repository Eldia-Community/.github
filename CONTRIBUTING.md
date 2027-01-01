# Contribuer à un projet Eldia

Ce guide vaut pour tous les projets au code ouvert de l'organisation. Si le README d'un projet donne ses propres règles, elles passent avant.

*Issues and pull requests in English are welcome too.*

## Signaler un bug

Regardez d'abord si une issue en parle déjà. Sinon, ouvrez-en une avec les étapes pour reproduire le bug, la version utilisée et votre système. Une capture d'écran aide beaucoup.

## Proposer une idée

Ouvrez une issue avant de coder une grosse nouveauté : on se met d'accord sur la solution, et vous ne travaillez pas pour rien.

## Envoyer du code

1. Faites un fork du dépôt, puis clonez-le.
2. Créez une branche par sujet, par exemple `correctif/bouton-pause` ou `docs/installation`.
3. Testez votre changement.
4. Ouvrez une pull request qui dit ce qui change et comment le vérifier, avec une capture si cela se voit à l'écran.

```sh
git clone https://github.com/VOTRE-PSEUDO/PROJET.git
cd PROJET
git switch -c correctif/bouton-pause

# faites vos changements, puis :
git add .
git commit -m "Menu : le bouton pause répond au premier appui"
git push -u origin correctif/bouton-pause
```

Un seul sujet par pull request : c'est plus rapide à relire. Le message de commit commence par la partie touchée, puis dit ce qui change.

## Première contribution ?

Dites-le dans l'issue et commencez petit : une faute dans un README, une traduction, un message d'erreur plus clair.

## Avant d'envoyer

- Aucun mot de passe, aucune clé d'API et aucune donnée personnelle dans les fichiers.
- Les images, les sons et les polices ajoutés ont une licence qui permet de les publier, et leur auteur est cité.
- Votre code sera publié sous la licence du projet.

Merci de suivre aussi le [code de conduite](CODE_OF_CONDUCT.md).
