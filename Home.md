### 1.1 Présentation et motivation du procédé de développement logiciel choisi

Le procédé de développement logiciel que nous avons choisi est le modèle en cascade. Ce modèle traditionnel a les avantages d’être simple, logique et adapté pour les petits systèmes. Surtout, il est idéal pour les projets dont les spécifications sont stables. Ses désavantages d’être mal adapté aux systèmes complexes et de demander du temps avant d’obtenir des résultats ne sont pas des problèmes pour nous étant donné qu’ils ne s’appliquent pas.

### 1.2 Présentation et motivation de la stratégie d’essai

Les trois types de tests que nous avons effectués sont des analyses transactionnelles et des graphes fonctionnels. Et la revue du code.

Pour l’analyse transactionnelle, nous avons fait un diagramme de flux de données (voir figure 1) et avons fait les tests unitaires couvrants les possibilités de transaction. Tester uniquement les flux de données qui modifient l’état de la base de données était suffisant pour tout couvrir. Il y a donc trois tests unitaires soit : la création d’une anomalie, la modification d’une anomalie et l’ajout d’un commentaire.

Pour les graphes fonctionnels, nous avons dessiné le graphe des différents états du système et des transitions possible entre eux (voir figure 2). Pour chaque navigateur à tester, nous avons testé les transitions.

### 1.3 Présentation et motivation des jeux d’essai

Pour les tests unitaires, effectués lors de l’analyse transactionnelle, nous avons sélectionné trois jeux d’essai par test. Il s’agit ici de tester des valeurs minimales, normales et maximales. Ces jeux d’essai couvrent toutes les erreurs possibles au niveau transactionnel. Comme il ne s’agit que d’écrire dans une base de données, il est impossible qu’un jeu échoue sans qu’une des valeurs extrêmes n’échoue également. Par exemple, les valeurs utilisées dans les tests pour une valeur entière sont 0 et un nombre élevé comme xxxxxxx. Pour une chaine de caractère, nous avons testé la chaine vide et une chaine extrêmement longue.

Ensuite, pour les tests fonctionnels, les jeux de test sont les mêmes, mais il s’agit maintenant de vérifier si l’interface utilisateur réagit bien.

### 1.4 Description du banc d’essai
