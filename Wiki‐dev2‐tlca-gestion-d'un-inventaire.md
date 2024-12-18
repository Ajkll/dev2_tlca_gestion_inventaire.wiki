# wiki : dev2_tlca_gestion_inventaire
Bienvenue su ce wiki réaliser par mes soins pour vous présenter ce que j'ai développer en utilisant massivement chatgpt comme autoriser dans les consignes .
Exercices réalisés par chatgpt et superviser par Alexis Jacobs:

# Contexte


"Une entreprise locale vous fournit des fichiers CSV contenant des informations sur ses stocks (nom du produit, quantité, prix unitaire, catégorie, ...). Chaque fichier correspond à une catégorie ou un département. Elle souhaite :

    Consolider ces fichiers en une base unique.
    Rechercher des informations rapidement (par produit, catégorie, prix, etc.).
    Générer un rapport récapitulatif exportable.

Votre mission est de développer une solution (en ligne de commande uniquement) qui répond à ces besoins"

source : tlca - consignes


# Fonctionnalités 

Le programme (sans compter le "frameWork" et les "tests unitaires" consiste en un mvp : un programme fonctionnel minimum pour la gestion de csv  en CLI comprenant les fonctionnalités suintantes:

    - Consolider ces fichiers en une base unique.
    - Rechercher des informations rapidement (par produit, catégorie, prix, etc.).
    - Générer un rapport récapitulatif exportable.

Fonctionnalités SMART du programme

### **proposé par moi**


Consolider ces fichiers en une base unique:
- Le fichier consolidé contient toutes les lignes valides issues des fichiers d'entrée
- Le fichier consolidé est donné dans un répertoires spécifique
- Le fichier consolidé est manipulé avec la class CVS_manager
- Les fichier a consolidé sont présent dans un répertoire spécifique 
- Les fichier à consolidé sont manipulé avec la class CVS_manager
- Les erreurs sont gérer par les exception les plus adapter / des exceptions personnalisé si nécessaire
- Csv_manager dépend directement des commandes spécifier dans les CLI
- La class Commerce sera la spécification d'un commerce qui feras une utilisation de dépendances de CSV_manager
- Les class Commerce et CSV_manager utiliserons des méthode @property pour manipuler leurs attributs privées
- Rendue en CLI de la complétion de l'opération


Recherche de données dans un fichier CSV
- Utilise le query utilisateur pour trouver les éléments correspondant a leurs CLI
- les fichier consolidé seront par default tester en premier si aucun fichier consolidé ne correspond alors la query se ferras sur les fichier input si aucuns fichier input ne correspond alors une erreur est lever 
- Le programme permet d'effectuer des recherches dans un fichier CSV, avec des query par catégorie, plage de prix, ou par mot-clé.
- Gestions de erreurs avec exception personnaliser si nécessaires
- La class Commerce sera la spécification d'un commerce qui feras une utilisation de dépendances de CSV_manager
- Les class Commerce et CSV_manager utiliserons des methode @property pour manipuler leurs attributs privées
- Rendue en CLI de la complétion et du résultat de la query

Génération de rapports récapitulatifs
- Gestions de erreurs avec exception personnaliser si nécessaires
- La class Commerce sera la spécification d'un commerce qui feras une utilisation de dépendances de CSV_manager
- Les class Commerce et CSV_manager utiliserons des méthode @property pour manipuler leurs attributs privées
- Le rapport sera données dans un répertoire spécifiques !
- Sur bases du CLI et sur base du fichier CSV:
	- un fichier récapitulative et formaté pour la lisibilité sera rendue
- Rendue en CLI de la complétion


### **proposé par chatgp** sur bases de mes promptes

Fonctionnalités SMART du programme


Consolidation de fichiers CSV

    - Spécifique : Le programme permet de combiner plusieurs fichiers CSV en un seul fichier consolidé, en vérifiant la validité des données d'entrée.

    - Mesurable : Le fichier consolidé contient toutes les lignes valides issues des fichiers d'entrée, avec les colonnes unifiées. Le résultat est sauvegardé avec un nom spécifique fourni par l'utilisateur.

    - Atteignable : Cette fonctionnalité est réalisable avec la commande consolidate en ligne de commande et nécessite les noms des fichiers d'entrée.

    - Pertinent : Cette consolidation est essentielle pour regrouper des données fragmentées en un fichier unique pour une analyse plus facile.

    - Temporel : L'opération doit être terminée en moins de 5 secondes pour un total de 10 000 lignes réparties sur plusieurs fichiers.


Recherche de données dans un fichier CSV

    - Spécifique : Le programme permet d'effectuer des recherches avancées dans un fichier CSV, avec des options de filtrage par catégorie, plage de prix, ou par mot-clé.

    - Mesurable : Les résultats sont affichés dans le terminal et correspondent strictement aux critères définis par l'utilisateur (par exemple, "produits de la catégorie X avec un prix entre Y et Z").

    - Atteignable : La commande search permet de spécifier ces filtres, et les résultats sont produits directement dans la console.

    - Pertinent : Cette recherche ciblée facilite l'extraction d'informations pertinentes dans des bases de données CSV volumineuses.

    - Temporel : La recherche doit s'effectuer en moins de 3 secondes pour un fichier contenant jusqu'à 5 000 lignes.


Génération de rapports récapitulatifs

    - Spécifique : Le programme génère un rapport détaillé ou synthétique des données d'un fichier CSV, incluant des statistiques telles que le nombre de produits, la quantité totale, et la valeur monétaire totale.

    - Mesurable : Le rapport est sauvegardé dans un fichier texte nommé par l'utilisateur, avec un format clair et bien structuré.

    - Atteignable : Cette fonctionnalité est activée via la commande report, et l'option --summary permet d'ajouter une description détaillée des produits.

    - Pertinent : Les rapports aident à obtenir une vue d'ensemble claire et rapide des données commerciales.

    - Temporel : La génération du rapport doit être complétée en moins de 2 secondes pour un fichier de 2 000 lignes.


Gestion des exceptions et validation des données

    - Spécifique : Le programme intègre des mécanismes robustes pour détecter et gérer les erreurs, telles que les fichiers introuvables, les colonnes manquantes, ou les données mal formées.

    - Mesurable : Chaque erreur est capturée et renvoie un message d’erreur clair à l'utilisateur.

    - Atteignable : Ces vérifications sont intégrées dans toutes les opérations, comme la lecture, l’écriture, et le traitement des données CSV.

    - Pertinent : Ces validations garantissent la fiabilité des résultats et préviennent les erreurs de manipulation.

    - Temporel : Les messages d’erreur sont renvoyés instantanément dès la détection d’un problème.



note: voici les fonctionnalité smart proposé à chatgpt et par moi même 

# Spécificités FramWork et Pipeline CI/CD gitWorkFlow 

Ceci n'est pas un délivrable spécialement demandé aussi bien je serais bref : 
j'ai dirigé très fortement les différents prompt de chatgpt en gardant en tête mon framwork qui contiendra des test et l'automatisation partielle de mon linter FLAKE8 et l'automatisation de ces deux fonctionnalités que je souhaitais implémenter dans pipeline ci/cd totalement fonctionnel avec un artefact pour le rapport sur le rapport de test 

montrant le test coverage que voici ici présent sur github dans les artifacts de mon pipeline: 

![image](https://github.com/user-attachments/assets/ee8d7912-1951-4066-b93c-e99b03785e5a)


Et dont voici le résultat: 

![image](https://github.com/user-attachments/assets/b420ba67-b4d7-483d-8970-c0d54b187292)

---

![image](https://github.com/user-attachments/assets/d435bcd7-52a6-415c-88c9-e11b57aa1699)

ici les test et le linter sont effectuer dans un pipeline workflow cohérent (de part mes demande a chatgpt qui a générer le .yml de test)
il va part exemple sur mes demandes ne pas tester si le linter n'est pas complet ! donc pas de test si le code n'est pas au norme PEP8.

![image](https://github.com/user-attachments/assets/b574531d-1a23-4cf4-964b-1a85de30a14c)

Le frame work est plus complet que cela évidement mais le reste est du détaille en voici une liste:

gestionnaire de dépendance rudimentaire : 
"autopep8==2.3.1
black==24.10.0
click==8.1.7
coverage==7.6.9
flake8==7.1.1
iniconfig==2.0.0
mccabe==0.7.0
mypy-extensions==1.0.0
packaging==24.2
pathspec==0.12.1
platformdirs==4.3.6
pluggy==1.5.0
pycodestyle==2.12.1
pyflakes==3.2.0
pytest==8.3.4
pytest-cov==6.0.0"

mise a jour du gestionnaire avec : `pip freeze > requirements.txt`

- package black pour auto corriger les erreur PEP8 quand c'est possible 
avec `autopep8 --in-place --aggressive --recursive src tests                                  
`

Création de module personnalisée avec __init__.py et env.sh

- teste en locale avec pytest et aussie test coverage: 
exemple: `(venv) koko@koko:~/dev2_tlca$ pytest --cov=src --cov-report=htmlxdg-open htmlcov/index.html ` (comme dans le pipeline)

- .gitignore pour ignorer les fichier qui sont propre a mon environnement et n'ont pas leurs place sur github

- venv pour avoir une gestion séparer des packet de mon projet avec ceux de mon pc et que ce projet donc ne déborde pas sur l’environnement de travaille globale.

- README.md description du projet (écrit par chatgpt partiellement (il a fait la mise en page))

- Click pour la gestion des commandes CLI 

- Des logs pour maintenir un environnement avec un historique et pour aidée a réparer le programme

le fichier de logs : 
![image](https://github.com/user-attachments/assets/2b14f7db-be92-4609-b5d9-e9d7f18f0e81)

le fichier de paramétrage de nos logs :

![image](https://github.com/user-attachments/assets/8bbcf7ff-d37d-4a95-8abe-b6adee625fc7)

des logs pour les erreur et les opérations de routines:

![image](https://github.com/user-attachments/assets/f8359349-9953-4ac7-9b2f-dd5d8d43b1a3)


Voila merci pour votre attention et veuillez m'excuser si ces ajoute (volontaire de ma part n'était pas pertinent )

Veuillez trouver le code ici pour de plus amples précision : ![Version](https://img.shields.io/badge/Version-1.0-blue) ![Status](https://img.shields.io/badge/Status-Stable-green)  [lien-code](https://github.com/Ajkll/dev2_tlca_gestion_inventaire) 

ou ici pour la version interactive shell :

lien vers le code version interactive shell: https://github.com/Ajkll/dev2_interactive_version

# Tests effectuer 

Les test sont présenter dans la vidéo : mais sont présent ici pour votre lecture:

![Version](https://img.shields.io/badge/Version-1.0-blue) ![Status](https://img.shields.io/badge/Status-Stable-green) [lien-test](https://github.com/Ajkll/dev2_tlca_gestion_inventaire/tree/main/tests) 

il s'agit de test unitaire créer avec mes prompt par chatgpt! 


Résultats des tests : ![CI Status](https://github.com/Ajkll/dev2_tlca_gestion_inventaire/actions/workflows/test.yml/badge.svg) 

# Utilisation de l'IA CHATGPT et Codéiume

Pour ce projet, il était autorisé d'utiliser ChatGPT tout en gardant le contrôle sur le code, et sur ce point, j'y reviendrai : j'ai éprouvé parfois plus de difficultés que si j'avais écrit le code moi-même.

J'ai donc utilisé pour ce projet ChatGPT ainsi que Codéiume. ChatGPT est une IA qui utilise et traite le langage naturel, et Codéiume est, tout comme Copilote, une IA intégrée. Ici, elle est intégrée directement dans mon VSCode.

J'ai donc utilisé ces deux outils en prenant soin de mentionner les bonnes pratiques que j'avais pu obtenir par ChatGPT ou que je connaissais déjà. J'ai, par exemple, demandé comment respecter les normes PEP8 en restant général. Celui-ci a pu m'aider en nommant FLAKE8, et j'ai par la suite fait l'effort moi-même de l'intégrer à mon workflow. ChatGPT n'étant pas capable de le faire facilement, j'ai pris la charge, par exemple, de lui créer un fichier `src`, un répertoire `.github/workflows` et d'expliquer ce que j'attendais de lui, ce qui a permis d'arriver facilement à un résultat. J'ai également dû parfois chipoter un peu plus : ChatGPT ne voulait pas tester toutes les lignes importantes de mon code avec pytest. J'ai dû lui prompt directement les tests, par exemple : "teste le cas limite...", "ce test consiste en...", "tu devrais tester cela ainsi...", avec un prompt le délaissant de la charge de réflexion. ChatGPT a pu faire ce qu'il sait le mieux faire : générer sans réfléchir pour arriver au but souhaité.

ChatGPT n'avait pas, par lui-même, implémenté toutes les bonnes pratiques que moi, je savais importantes. J'ai, par exemple, dû lui préciser quels attributs de mes classes étaient privés et ne pouvaient donc être accédés que par la méthode associée (avec `@property`). ChatGPT n'arrive également pas très bien à faire de la programmation défensive. Il n'a pas, selon moi, réussi à rendre le code pertinent à ce niveau, notamment par l'utilisation de `try except` beaucoup trop larges. En lui précisant certaines erreurs possibles, cela s'est un peu amélioré, mais cela reste trop imprécis : dans les immenses blocs de `try`, des `except` non voulus peuvent survenir. Ce que ChatGPT tente de résoudre en rajoutant :

```

except Exception as e:
    raise DataProcessingError(f"Erreur inconnue : {e}")

```

Vous pouvez trouver ici l'un des exemples de chat que j'ai eus avec ChatGPT (ces derniers étant éparpillés entre différents comptes pour bénéficier du modèle O-4, je n'ai pas pu tous les regrouper. Cela serait trop fastidieux). Néanmoins, à votre demande, je pourrais tous les rassembler ci-dessous pour vous :


https://chatgpt.com/share/6761303c-1eb0-800d-a876-a8519d414bb3
ect...

# Vidéo de démonstration des tests unitaires et des fonctionnalité 

Finalement veuillez trouver la vidéo de démonstration de 2:40 et 1 minute environs ci-dessous : 

vidéo shell non interactive :
 - https://youtu.be/AsGnaiXXVds

vidéo shell interactive : 
 - https://www.youtube.com/watch?v=Ogfm7BpINbg

lien vers le code version interactive shell: https://github.com/Ajkll/dev2_interactive_version

# Schéma UML

- https://github.com/Ajkll/dev2_tlca_gestion_inventaire/blob/main/.drawio.png

note : ce schéma est trés simple mais il n'y a pas plus d'implication coté object si on ignores les classes Exception ou Argparse