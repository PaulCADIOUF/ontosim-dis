# Requêtes des questions de compétence

Ce dossier contient une requête SPARQL pour chaque question des groupes 1 à 4 et 7 de `docs/questions_de_competence.md`, sauf Q6, dont la relation manque : 22 fichiers, de `Q01.rq` à `Q30.rq`. Elles ont servi à évaluer la version 1.3 de l'ontologie.

Elles interrogent l'ontologie, les trois applications de `src/applications/` et deux tests de `tests/` : la grippe et le diabète pour la forme du cours, la schistosomiase pour la transmission environnementale. HermiT complète d'abord le graphe par ses classements. Avec ROBOT (voir `tools/README.md`), depuis la racine du dépôt :

    mkdir -p build/requetes
    java -jar tools/lib/robot.jar merge --catalog src/applications/catalog-v001.xml \
      --input src/applications/althaus-2014-ebola.ttl \
      --input src/applications/roques-2020-covid19.ttl \
      --input src/applications/hunter-2018-measles.ttl \
      --input tests/test_forme_du_cours.ttl \
      --input tests/test_transmission_environnementale.ttl \
      reason --reasoner hermit --axiom-generators ClassAssertion --include-indirect true \
      query --queries tests/requetes/*.rq --output-dir build/requetes

ROBOT écrit une réponse par question dans `build/requetes/`, au format CSV ; une réponse vide donne un fichier vide. Si la commande `java` est plus ancienne que Java 11, il faut remplacer `java` par le chemin de Java 21 (voir `tools/README.md`).

| Requête | Réponse attendue |
|---|---|
| `Q01.rq` | 3 maladies : Ebola, 5 états ; COVID-19, 4 ; rougeole, 4 |
| `Q02.rq` | 10 transitions : 4 pour Ebola, 3 pour le COVID-19, 3 pour la rougeole |
| `Q03.rq` | l'infection est couplée dans les trois maladies ; les 7 autres transitions sont individuelles |
| `Q04.rq` | le décès, chez Ebola et chez le COVID-19 ; aucun état absorbant pour la rougeole |
| `Q05.rq` | grippe : aiguë ; diabète : chronique (tests) |
| `Q07.rq` | Ebola, COVID-19 et rougeole |
| `Q08.rq` | l'état infectieux, pour les trois infections |
| `Q09.rq` | aucune ligne |
| `Q10.rq` | 3 déterminants de la rougeole, avec p et deux durées en jours |
| `Q11.rq` | aucune ligne |
| `Q12.rq` | 13 liens : 5 et 4 compartiments, 4 états d'agent |
| `Q13.rq` | 5 modèles : 3 à compartiments pour Ebola, 1 pour le COVID-19, 1 multi-agents pour la rougeole |
| `Q14.rq` | les 5 modèles sont couplés : 4 par un taux, 1 par une interaction |
| `Q15.rq` | aucune ligne |
| `Q16.rq` | aucune ligne |
| `Q17.rq` | 5 contextes ; Schull, dans l'ouest du comté de Cork ; les hôpitaux de la France |
| `Q18.rq` | aucune ligne : aucun contexte ne déclare de climat |
| `Q19.rq` | 33 paramètres : 16 à réestimer, 12 à remplacer, 5 à recalculer |
| `Q27.rq` | la schistosomiase (test) |
| `Q28.rq` | les cercaires, état d'un réservoir (test) |
| `Q29.rq` | 3 déterminants couplés directement |
| `Q30.rq` | aucune ligne : aucune maladie ne déclare à la fois sa forme et ses déterminants |
