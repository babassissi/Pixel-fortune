# Pixel Fortune — Casino Arcade Pixel

Pixel Fortune est un casino arcade en pixel art, jouable dans le navigateur et adapte aux ecrans tactiles.

## Jeux

- Machines a sous : trois rouleaux animes, lignes de paiement et symboles pixel.
- Roulette europeenne : roue et bille animees, tableau de mises interactif.
- Blackjack : distribution de cartes animee et actions du joueur.
- Plinko : bille animee, obstacles et multiplicateurs.

Les jeux utilisent exclusivement des jetons fictifs, sans achat, depot, retrait ni valeur monetaire. Le solde est partage entre les jeux et conserve localement sur l'appareil.

## Technologie

JavaScript natif, Canvas 2D basse resolution, rendu pixel net, animations image par image et sons 8-bit generes avec Web Audio. Aucun bundler ni dependance externe necessaire.

## Attribution et licence

Le moteur de jeu et plusieurs scenes sont adaptes du projet open source **Casino by AI** de Lemelson :
https://github.com/Lemelson/casino-by-ai

Le code source d'origine est distribue sous licence MIT. La licence et l'avis de copyright d'origine sont conserves dans le fichier `LICENSE`. Pixel Fortune ajoute sa propre identite visuelle, son nom, son interface et son portefeuille de jetons.

## Publication

Le site est servi comme un site statique GitHub Pages. L'entree est `index.html` et les modules JavaScript sont charges depuis `src/`.
