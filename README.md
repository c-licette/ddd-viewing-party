# DDD : application de gestion des viewing parties (Vox Populi Esports)

Projet fil-rouge du cours *Domain Driven Design* (Ynov Bordeaux, 2026/2027).

## Contexte métier

Vox Populi Esports est une association esport bordelaise. Elle organise des **viewing parties (VP)** : des soirées de rediffusion de matchs esport dans des bars partenaires, encadrées par des membres de l'association.

L'application doit permettre de :

- récupérer le calendrier des matchs des compétitions suivies (aujourd'hui **League of Legends, Rocket League et Call of Duty**), en ne gardant que les **équipes suivies** (aujourd'hui **Karmine Corp** et **Gentle Mates**) ;
- placer ces matchs dans un calendrier et choisir ceux à rediffuser ;
- associer à chaque VP les **encadrants VP disponibles**, dont un **référent** ;
- associer à chaque VP un **bar partenaire** ouvert sur le créneau du match.

## Scénario métier retenu

Tous les livrables portent sur **un seul scénario** : **organiser une viewing party de A à Z**, du match repéré dans le calendrier jusqu'à la VP confirmée avec un bar et un référent.

Ce que l'on sait du fonctionnement actuel de l'association :

- la décision de programmer une VP revient au **groupe responsable VP**, en fonction des disponibilités des encadrants et du bar ;
- le bar est contacté **en dehors de l'application** (téléphone, sur place) ; l'application enregistre seulement sa réponse ;
- un bar partenaire a une **fiche d'identité** avec ses jours et horaires d'ouverture (capacité, écrans, etc. viendront plus tard) ;
- les encadrants **déclarent leurs disponibilités** et **un référent** est désigné pour chaque VP ;
- si le référent se désiste, l'équipe trouve un remplaçant ;
- aucun match n'a encore été déplacé, mais la source de données peut l'annoncer.

## Livrables

| Compétence | Livrable | Fichier |
|---|---|---|
| Explorer et modéliser le domaine métier | Domain Storytelling | [01-domain-storytelling.md](01-domain-storytelling.md) |
| | Example Mapping | [02-example-mapping.md](02-example-mapping.md) |
| | Event Storming | [03-event-storming.md](03-event-storming.md) |
| Découper les frontières du métier | Bounded contexts et context distillation | [04-bounded-contexts-et-distillation.md](04-bounded-contexts-et-distillation.md) |
| | Context Mapping | [05-context-mapping.md](05-context-mapping.md) |
| Traduire le langage métier | Ubiquitous language du core domain | [06-ubiquitous-language.md](06-ubiquitous-language.md) |
| Concevoir le code | Value objects et entities du core domain | [07-value-objects-et-entities.md](07-value-objects-et-entities.md) |
| Bonus | Diagramme UML de la solution | [08-bonus-uml.md](08-bonus-uml.md) |

Les schémas sont dans le dossier [`images/`](images/).
