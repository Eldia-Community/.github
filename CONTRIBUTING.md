# Contribuer à un projet Eldia

Ce guide vaut pour tous les projets de l'organisation. Si le README d'un projet donne ses propres règles, elles passent avant.

*Issues and pull requests in English are welcome too.*

## Signaler un bug

Regarde d'abord si une issue en parle déjà. Sinon, ouvres-en une avec les étapes pour reproduire le bug, la version que tu utilises et ton système. Une capture d'écran aide beaucoup.

## Proposer une idée

Ouvre une issue avant de coder une grosse nouveauté : on se met d'accord sur la solution, et tu ne travailles pas pour rien.

## Envoyer du code

1. Fais un fork du dépôt, puis clone-le.
2. Crée une branche par sujet, par exemple `correctif/bouton-pause` ou `docs/installation`.
3. Teste ton changement.
4. Ouvre une pull request qui dit ce qui change et comment le vérifier, avec une capture si ça se voit à l'écran.

```sh
git clone https://github.com/TON-PSEUDO/PROJET.git
cd PROJET
git switch -c correctif/bouton-pause

# fais tes changements, puis :
git add .
git commit -m "Menu : le bouton pause répond au premier appui"
git push -u origin correctif/bouton-pause
```

Un seul sujet par pull request : c'est plus rapide à relire. Le message de commit commence par la partie touchée, puis dit ce qui change.

## Ta première contribution ?

Dis-le dans l'issue et commence petit : une faute dans un README, une traduction, un message d'erreur plus clair.

## Avant d'envoyer

- Aucun mot de passe, aucune clé d'API et aucune donnée personnelle dans les fichiers.
- Les images, les sons et les polices que tu ajoutes ont une licence qui permet de les publier, et leur auteur est cité.
- Ton code sera publié sous la licence du projet.

Merci de suivre aussi le [code de conduite](CODE_OF_CONDUCT.md).
