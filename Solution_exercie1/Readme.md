# Correction exercice 1

## Procedure suive et commandes utilisée:
Pour traiter cet exercice j'ai comme demandé créer un repertoire github portant le nom de git-learning. Pour faire cela, j'ai d'abord créer une connection avec mon compte Github avec la commande ```gh auth login```. Puis, j'ai créer le repo ensuite je l'ai cloner avec la commande ```gh repo create git-learning-1 --public --clone```.<br>
J'ai ensuite créer le fichier README.md pour écrire "Mon premier projet Git" avec la commande ```cat > README.md```.<br>
J'ai par la suite écris une deuxieme ligne contenant mon nom et le numéro de mon Mac avec la commande ```cat >> README.md```.<br>
Puis, un ```git add .``` pour faire suivre le fichier, ```git commit -m "Commit après les différentes intructions réalisées"```pour enregistrer les modifications et enfin un ```git push --set-upstream origin main```pour envoyer les modifications dans le repo Github.

## Historique des commandes sur le terminal
![capture d'ecran exercice 1](capture_ecran_exercice1.png)
## Historique des commits sur Github
![capture d'ecran exercice 1](capture_ecran_Github.png)