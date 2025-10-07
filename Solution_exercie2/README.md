# Correction exercice 2
## Mon exprience durant la résolution de l'exercice
Pour traiter cet exercice j'ai d'abord:
### Instruvtion: Depuis un repo clonez du nom: git-learning-2 que vous aurez créez créez une nouvelle branche du nom de myself.
créer un repo que j'ai ensuite cloner en local, pour enfin entrer de dans avec la commande ```gh repo create git-learning-2 --public --clone && cd git-learning-2```.
J'ai par la suite créer un premier fichier a commit sur la branch 'main' afin de créer cell-ci avec la commande ```touch README.md```, suivie de ```git add .``` et enfin ```git commit -m "Creation README"```.
J'ai ensuite créer la branche 'myself' avec la commande ```git branch myself```, suivie de ```git checkout myself``` pour retourner sur celle-ci.
### Instruction: Créez un fichier about.txt avec des infos sur vous (nom, prénom, lieu de naissance...)
Avec la commande ```cat > about.txt```à l'intérieur du quel j'ai renseigné les informations suivantes: "nom: Ismael Moctar, prénom: Abbas, lieu de naissance: Akokan".<br>
### Instruction: Faites un commit puis, puis pushez la branche myself.
Ensuite j'ai fait ```git add .``` pour faire suivre le fichier, suivit d'un ```git commit -m "Creation du fichier about.txt"``` pour commit les modifications et enfin ```git push origin myself```pour envoyer les modifications sur la branch myself du repo Github.
### Faites un pull request de git-learning-2/myself -> main.
Au niveau de la création du pull request, j'ai eu quelques difficulté. par la suite, après plusieurs recherches j'ai compris que l'echec de la création de la pull request etait du au fait que je n'avais aucun push sur ma branche main sur github, c'est à dire, en local celle-ci existait, mais sur Github elle n'existait pas. Pour régler ce problème, j'ai alors fait un ```git checkout main```pour retourner sur la branche main, suivie de ```git push origin main```pour push sur la branch main. Puis je suis retourner sur la branch 'myself' avec la commande ```git checkout myself``` et j'ai créer la pull request avec la commande ```gh pr create --base main --head myself --title "Pull Request myself -> main" --body "Creation d'une pull request contenant de la branch myself vers la branch main"```.
### Instruction: Mergez le pull request.
Pour le merge, j'ai fair la commande ```gh pr merge --squash --subject "Ajout d'un fichier about.txt" --body "Ce fichier contient les details sur mon nom, prenom, mon lieu de naissance"```. A ce niveau j'ai prilégier le drapeau '--squash' car je voulais personnaliser un commit avec les différents titres et commentaires. A ce niveau aussi, j'ai rencontré quelques difficulté car j'ai dans un premier changer de branche pensant qu'il faut etre sur la branch de destination. Après avoir rencontré une erreur j'ai fait des recherche sur l'origine de l'erreur j'ai compris qu'il faut etre sur la branch que l'on veut merge avant le merge.
### Instruction: Sur GitHub, vérifier l'historique.
![capture de l'historique des commits](historique_commits.png)
![capture de l'historique des commits](historique_pr.png)

## Captures d'ecran du terminal:
![capture du terminal](capture1.png)
![capture du terminal](capture2.png)
![capture du terminal](capture3.png)