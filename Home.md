### 1.1 Présentation et motivation du procédé de développement logiciel choisi

Le procédé de développement logiciel que nous avons choisi est le modèle en cascade. Ce modèle traditionnel a les avantages d’être simple, logique et adapté pour les petits systèmes. Surtout, il est idéal pour les projets dont les spécifications sont stables. Ses désavantages d’être mal adapté aux systèmes complexes et de demander du temps avant d’obtenir des résultats ne sont pas des problèmes pour nous étant donné qu’ils ne s’appliquent pas.

### 1.2 Présentation et motivation de la stratégie d’essai

Les trois types de tests que nous avons effectués sont des analyses transactionnelles et des graphes fonctionnels. Et la revue du code.

Pour l’analyse transactionnelle, nous avons fait un diagramme de flux de données (voir figure 1) et avons fait les tests unitaires couvrants les possibilités de transaction. Tester uniquement les flux de données qui modifient l’état de la base de données était suffisant pour tout couvrir. Il y a donc trois tests unitaires soit : la création d’une anomalie, la modification d’une anomalie et l’ajout d’un commentaire.

Pour les graphes fonctionnels, nous avons dessiné le graphe des différents états du système et des transitions possible entre eux (voir figure 2). Pour chaque navigateur à tester, nous avons testé les transitions.
