# 1. Domain Storytelling

**Scope** : organiser une viewing party de A à Z (« happy path »).
**Granularité** : grain moyen, sans détail technique.
**Point de vue** : situation cible, avec l'application.

![Domain Storytelling](images/01-domain-storytelling.png)

## Le récit

| # | Acteur | Activité | Work object | Vers |
|---|---|---|---|---|
| 1 | Groupe responsable VP | suit des | Équipes suivies (KC, M8 sur LoL, RL, COD) | |
| 2 | Calendrier esport (source externe) | envoie les matchs des équipes suivies dans le | Calendrier des matchs | |
| 3 | Groupe responsable VP | choisit un match dans le | Calendrier des matchs | |
| 4 | Groupe responsable VP | propose une | Viewing Party (proposée) | |
| 5 | Encadrant VP | déclare sa disponibilité pour la | Viewing Party | |
| 6 | Groupe responsable VP | consulte la | Fiche bar partenaire (jours et horaires) | |
| 7 | Groupe responsable VP | envoie une | Demande d'accueil (hors application) | au Gérant du bar |
| 8 | Gérant du bar partenaire | donne son | Accord du bar | au Groupe responsable VP |
| 9 | Groupe responsable VP | enregistre l'accord sur la | Viewing Party (lieu retenu) | |
| 10 | Groupe responsable VP | désigne un | Référent (un encadrant disponible) | |
| 11 | Groupe responsable VP | confirme la | Viewing Party (confirmée) | |

## Règles de la notation respectées

- **Chaque acteur n'apparaît qu'une fois.** Le groupe responsable VP réalise plusieurs activités : toutes ses flèches partent du même pictogramme.
- **Les work objects sont répétés** à chaque action qui les touche. La Viewing Party apparaît trois fois, à trois états différents.
- **Aucun conditionnel.** Le refus d'un bar et le désistement du référent sont des scénarios à part. Ils sont traités dans l'Event Storming (policies « solliciter un autre bar » et « désigner un remplaçant »).

## Ce que le récit fait ressortir

- **Deux sources d'information externes** : le fournisseur des matchs (un système) et le gérant du bar (une personne contactée hors application).
- **Le cœur du métier se situe entre les étapes 4 et 11.** C'est l'assemblage d'un match, d'un bar ouvert et d'encadrants disponibles. Cela annonce le core domain *Organisation des VP*.
- **Des frontières naturelles** apparaissent : le calendrier (étapes 1 à 3), les encadrants (étape 5) et les bars (étape 6). Elles préfigurent les bounded contexts du fichier 4.
