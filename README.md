📊 Analyse statistique de la performance et de la productivité des employés

1. Présentation du projet

La performance des employés est un sujet important pour toute entreprise. Mais comment savoir si les collaborateurs sont réellement performants ? Est-ce que le nombre d'heures travaillées, les formations suivies ou encore la satisfaction au travail ont un lien avec leurs résultats ?

C'est autour de ces questions que j'ai construit ce projet.

À partir d'un jeu de données contenant des informations sur 100 000 employés, j'ai réalisé une analyse statistique afin de mieux comprendre les différences de performance et de productivité entre les collaborateurs.

Je me suis également intéressé aux départs des employés pour chercher à identifier d'éventuelles différences entre ceux qui quittent l'entreprise et ceux qui y restent.

L'objectif était de ne pas me limiter aux moyennes et aux graphiques, mais d'aller plus loin en utilisant des tests statistiques pour vérifier si les différences observées étaient réellement significatives.

2. Objectifs de l'analyse

Au cours de ce projet, j'ai cherché à répondre à plusieurs questions :

- Les performances sont-elles différentes d'un département à un autre ?
- Les employés qui effectuent davantage d'heures supplémentaires ont-ils de meilleurs scores de performance ?
- Existe-t-il une relation entre la satisfaction des employés et leur performance ?
- Les employés qui quittent l'entreprise présentent-ils des caractéristiques différentes de ceux qui restent ?
- Le salaire ou les heures de travail sont-ils associés aux départs ?
- Le niveau de formation est-il associé à la productivité ?

Ces questions m'ont permis d'aborder le dataset sous plusieurs angles.

3. Contenu du dataset

Le dataset comprend 100 000 observations et 20 variables relatives aux employés.

Les informations disponibles portent notamment sur :

Catégorie| Variables
Informations personnelles| Age, Gender, Education_Level
Informations professionnelles| Department, Job_Title, Hire_Date
Expérience| Years_At_Company, Promotions
Performance| Performance_Score, Projects_Handled
Rémunération| Monthly_Salary
Organisation du travail| Work_Hours_Per_Week, Overtime_Hours, Remote_Work_Frequency
Bien-être| Employee_Satisfaction_Score, Sick_Days
Formation et équipe| Training_Hours, Team_Size
Départ| Resigned

Le dataset ne présente aucune valeur manquante ni aucun doublon dans sa version initiale.

4. Démarche suivie

J'ai organisé mon travail en plusieurs étapes.

Analyse exploratoire et nettoyage

Avant de commencer les analyses, j'ai vérifié la structure du dataset, les types de variables, les valeurs manquantes et les éventuels doublons.

J'ai également préparé les variables nécessaires aux différentes analyses, notamment la date d'embauche.

Analyse univariée

Cette première étape m'a permis de comprendre chaque variable individuellement.

J'ai notamment étudié :

- La distribution des salaires.
- L'âge des employés.
- Les scores de performance.
- Les heures supplémentaires.
- La satisfaction au travail.
- La répartition des départs.

Analyse bivariée

Je me suis ensuite intéressé aux relations entre deux variables.

Par exemple, j'ai comparé les scores de performance entre les départements et les caractéristiques des employés partis et restés.

Analyse statistique inférentielle

C'est l'une des parties les plus importantes de ce projet.

J'ai utilisé différents tests statistiques en fonction de la nature des variables et des comparaisons effectuées.

Méthode statistique| Objectif
Test de Welch| Comparer les moyennes de deux groupes indépendants
Mann-Whitney| Comparer les distributions de deux groupes
Kruskal-Wallis| Comparer plusieurs départements
Khi-deux| Étudier les associations entre variables catégorielles
Corrélation de Spearman| Étudier les relations monotones entre variables numériques
Correction de Holm| Contrôler le risque de faux positifs lors de tests multiples

J'ai également utilisé des mesures de taille d'effet, notamment le Cohen's d, le V de Cramér et l'epsilon carré.

L'idée était de ne pas interpréter uniquement les p-values, mais aussi de tenir compte de l'importance réelle des différences observées.

5. Technologies utilisées

- Python : langage utilisé pour réaliser les analyses.
- Pandas : manipulation et préparation des données.
- NumPy : calculs numériques.
- SciPy : réalisation des tests statistiques.
- Statsmodels : correction des p-values.
- Matplotlib : création des graphiques.
- Seaborn : visualisation et exploration statistique.
- Jupyter Notebook : environnement de travail.

6. Compétences développées

Ce projet m'a permis de travailler sur plusieurs compétences importantes en Data Analytics :

- Nettoyage et préparation de données.
- Analyse exploratoire des données (EDA).
- Statistiques descriptives.
- Analyse univariée et bivariée.
- Tests d'hypothèses statistiques.
- Comparaison de populations indépendantes.
- Analyse des corrélations.
- Interprétation des p-values.
- Mesure de la taille d'effet.
- Visualisation de données.
- Interprétation des résultats dans un contexte métier.

7. Principaux enseignements

L'analyse m'a permis de comprendre qu'il ne suffit pas de constater une différence entre deux groupes pour conclure qu'il existe une véritable différence statistique.

Par exemple, deux départements peuvent présenter des scores moyens différents sans que cette différence soit statistiquement significative.

De la même manière, une variable peut présenter une p-value faible sans que son effet soit suffisamment important pour justifier une décision de gestion.

Cette distinction entre observation, significativité statistique et importance métier constitue l'un des principaux enseignements de ce travail.

Les résultats détaillés des tests et des comparaisons sont disponibles dans les fichiers générés par le notebook.

8. Limites et perspectives

Cette analyse constitue une première exploration des données RH. Elle ne permet pas, à elle seule, d'établir des relations de causalité.

Pour aller plus loin, plusieurs pistes pourraient être explorées :

- Réaliser une analyse multivariée pour étudier plusieurs facteurs simultanément.
- Construire une régression logistique pour estimer la probabilité de départ d'un employé.
- Identifier les variables les plus associées au turnover.
- Comparer les résultats entre différents profils d'employés.

9. Conclusion

Ce projet m'a surtout permis de mieux comprendre l'importance des statistiques dans l'analyse des données.

Au-delà de la manipulation de Python et de la création de graphiques, j'ai appris à poser des questions, choisir des méthodes statistiques adaptées et interpréter les résultats avec davantage de rigueur.

Pour moi, le rôle d'un Data Analyst ne consiste pas simplement à présenter des chiffres, mais à comprendre ce qu'ils racontent et à déterminer dans quelle mesure ils peuvent aider à prendre de meilleures décisions.

---

Domaine : Data Analytics / People Analytics
Type d'analyse : Univariée et bivariée, avec approfondissement multivarié envisagé
Environnement : Python – Jupyter Notebook
Auteur : Salifou Kaka

