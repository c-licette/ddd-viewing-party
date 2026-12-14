# 7. Value objects et entities du core domain

Modélisation du bounded context **Organisation des VP**.

![Value objects et entities](images/07-value-objects-entities.png)

## Entities

Une entity a une **identité propre** et **change d'état au fil du temps**.

| Entity | Identité | Pourquoi c'est une entity | Comportements |
|---|---|---|---|
| **ViewingParty** (racine d'agrégat) | `ViewingPartyId` | Une VP passe de *proposée* à *confirmée* ou *annulée*. Son lieu et son référent changent, mais c'est toujours la même VP. | `solliciterBar`, `enregistrerReponseBar`, `enregistrerDisponibilite`, `designerReferent`, `retirerReferent`, `confirmer`, `annuler` |
| **SollicitationBar** (interne à l'agrégat) | `SollicitationId` | Une sollicitation est créée *en attente*, puis passe à *accord* ou *refus*. Deux sollicitations du même bar à des dates différentes sont distinctes. | `accepter`, `refuser` |

Les encadrants et les bars sont aussi des entities, mais dans **leurs propres contextes**. L'agrégat ne garde que leur identifiant (`EncadrantId`, `BarPartenaireId`).

## Value objects

Un value object est **immuable**, **sans identité**, et **deux VO aux mêmes valeurs sont égaux**.

| Value object | Contenu | Règles portées (validation à la création) |
|---|---|---|
| **Affiche** | `matchId`, `jeu`, `equipeA`, `equipeB`, `competition`, `debut`, `format` | Deux équipes différentes ; tous les champs sont obligatoires. |
| **CreneauDiffusion** | `debut`, `fin` | `fin` est après `debut`. Il est calculé à partir de l'affiche : `debut` + `format.dureeEstimee(jeu)`. C'est l'application du `Creneau` partagé avec *Encadrement* (shared kernel). Méthodes : `chevauche(autre)`, `aCommencé(maintenant)`. |
| **FormatMatch** | BO1, BO3, BO5 | `dureeEstimee(jeu)` : durée moyenne selon le jeu (à préciser, voir les questions de l'Example Mapping). |
| **Jeu** | LEAGUE_OF_LEGENDS, ROCKET_LEAGUE, CALL_OF_DUTY | Liste fermée des jeux suivis. |
| **StatutVP** | PROPOSEE, CONFIRMEE, ANNULEE | Transitions autorisées : PROPOSEE → CONFIRMEE, PROPOSEE → ANNULEE, CONFIRMEE → ANNULEE. |
| **ReponseBar** | EN_ATTENTE, ACCORD, REFUS | Une fois ACCORD ou REFUS, la réponse ne change plus. |
| **DisponibiliteEncadrant** | `encadrant`, `declareeLe` | Une seule déclaration par encadrant et par VP. |
| **MotifAnnulation** | `libelle` | Non vide. |
| **Identifiants** | `ViewingPartyId`, `SollicitationId`, `MatchId`, `BarPartenaireId`, `EncadrantId` | Typés séparément pour ne pas confondre un identifiant de bar et d'encadrant. |

## Invariants de l'agrégat ViewingParty

Ce sont les règles de l'Example Mapping, garanties **à l'intérieur de l'agrégat** : aucun code extérieur ne peut mettre une VP dans un état invalide.

1. **Confirmer** n'est possible que si :
   - le statut est *proposée* (R5) ;
   - au moins une sollicitation a reçu un **accord** (R1) ;
   - un **référent** est désigné (R3) ;
   - le créneau **n'a pas commencé** (R4).
2. **Un bar ne peut être sollicité** que s'il est ouvert pendant tout le créneau de diffusion (R2). L'agrégat reçoit les `HorairesOuverture` du bar et appelle `estOuvertPendant(creneau)`.
3. **Un seul accord** retenu : quand un bar donne son accord, les autres sollicitations en attente ne peuvent plus être acceptées.
4. **Le référent** doit faire partie des encadrants ayant déclaré leur disponibilité (R3).
5. **Une VP annulée** n'accepte plus aucune commande.
6. **Désistement** : si le référent se désiste alors que la VP est *confirmée*, elle reste confirmée. L'événement `ReferentDesiste` déclenche la policy « désigner un remplaçant ». *(Hotspot : faut-il plutôt repasser la VP en « proposée » ? À valider avec le groupe responsable VP.)*
