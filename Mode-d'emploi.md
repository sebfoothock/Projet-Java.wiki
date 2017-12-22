MODE D'EMPLOI POUR UTILISATION.

	LOGICIEL NECESSAIRE : 
		- MySQL WorkBench
		- Eclipse
	
	A EFFECTUER AU PREALABLE :
		Dans MySQL WorkBench mettre la base de donnée en localhost et
                crée un utilisateur avec comme login : root & password : root.
		Ensuite injecter en query cette requête :
			"CREATE TABLE wheel(
   				id INT PRIMARY KEY AUTOINCREMENT,
    				player varchar(45) null,
				total int(11) null,
				totalWin int(11) null,
				totalLoose int(11) null,
				nbWon int(11) null,
				nbLost int(11) null,
				WL int(11) null,
				pwd varchar(255) null
				)
			"
	        Et enfin télécharger le dossier "ProjetRouletteV2 FINAL" 
                après avoir fait ceci, lancé la class test qui est le main 
                du programme. Avant de pouvoir jouer il vous faut évidemment crée
                un compte en cliquant sur "create account", quand celui ci est 
                fait revenir dans Home, connecter vous et vous pouvez jouer.