### Description du projet


Notre idée de base pour notre projet était que les joueurs auront une somme de départ qu’ils pourront miser comme au casino : sur un nombre en particulier, sur un intervalle, la parité, la couleur ou la colonne. Après chaque tirage une case sera sélectionnée. Une case comprend une couleur un nombre, une parité et est compris dans une intervalle et une colonne. Les gagnants recevront leurs gains en fonction de leur mise et perdrons leur mise si leur prédiction est fausse. 

Après avoir reproduit un plateau de jeu de roulette avec toutes les sortes de 
	paris possible nous avons décidé d’ajouter des compteurs qui indiquait, en 
	plus du total que le joueur avait, l’argent total qu’il avait gagné/perdu, 
	le nombre partie gagné et perdue et enfin la balance de gain/perte. Après avoir 
	finit l’espace GUI nous avons décidé d’implémenter une DBA, puisque c’était 
	demandé  dans la fiche d’évaluation, en ajouter un simple joueur de tel sorte 
	que si l’utilisateur fermait sa fenêtre de jeu, lorsqu’il réouvrait l’application 
	il récupérait sa partie. 

Lors de la démonstration console avec Monsieur Dewulf 
	nous lui avons présenter également la vue GUI qui était déjà terminé. Il nous a 
	alors émis l’idée d’ajouter un écran de connexion, ce que nous avons alors 
	implémenter en faisant une récupération dans la base de donnée à condition que 
	le username et le password était correct. Après réflexion nous trouvions que 
	l’idée d’un écran de connexion sans possibilités de création de compte était 
	futile, nous avons donc rajouter un écran de création de compte qui était 
	également lié à la base de données.