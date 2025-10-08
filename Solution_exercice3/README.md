# Correction exercice 3
## Mon exprience durant la résolution de l'exercice
D'abord, j'ai commencé par la création d'un repo Github du nom de git-learning-3 que j'ai par la suite cloné en local avec la commande ```gh repo create git-learning3 --public --clone```.<br>
Pour ajouter un fichier 'notes.txt' contenant "Ligne écrite depuis la branche main", j'ai utilisé la commande ```cat > notes.txt```.<br>
Ensuite les commandes ```git add .```, ```git commit -m "Premier commit depuis main"``` et enfin ```git push origin main```.<br>
Pour créer la branche 'conflict-test', j'ai utilisé la commande ```git branch conflict-test```, suivie de ```git checkout conflict-test``` pour basculer sur la branche 'conflict-test'.<br>
```cat > notes.txt``` pour écrire "Ligne écrite depuis la branche conflict-test" dans le fichier 'notes.txt'.<br>
```git add .```, ```git commit -m "Modification depuis la branche conflict-test"```, ```git push origin conflict-test ```pour commit et push les modifications sur Github.<br>
J'ai d'abord fait un ```git-learning3 % git checkout main``` pour basculer sur main, suivie de ```cat > notes.txt``` afin d'écrire "Ligne écrite depuis la branche main pour la seconde fois" dans le fichier 'notes.txt'.<br>
```git add .```, ```git commit -m "Modification de notes.txt une seconde fois depuis main"``` et ```git push origin main``` pour commit et push.<br>
Pour cela, j'ai du faire ```git merge conflict-test```, il est alors apparu cette erreur:
------------------------------------------------------------
![conflit de merge](conflict_cap.png)
------------------------------------------------------------
Pour ouvrir mon éditeur de code, j'ai exécuté la commande ```code notes.txt``, ce qui a ouvert le fichier sur vscode me demandant de choisir ce que je dois garder, j'ai alors chois de garder les deux lignes:
------------------------------------------------------------
![lignes gardée](lignes.png)
------------------------------------------------------------
suivie d'un ```git status```, pour voir l'état, ```git add .``` et un ```git commit``` pour merge les branches et régler le conflit:
------------------------------------------------------------
![commits](commits.png)
------------------------------------------------------------
Ensuite ```git push origin main``` pour push les modifications sur Github et ```gh browse notes.txt```:
------------------------------------------------------------
![github](github.png)
------------------------------------------------------------