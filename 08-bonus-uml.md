# 8. Bonus : diagramme UML de la solution

![Diagramme UML](images/08-uml-bonus.png)

## Briques tactiques utilisées

| Brique | Élément | Rôle |
|---|---|---|
| **Aggregate** | `ViewingParty` (racine), avec `SollicitationBar`, `Affiche`, `CreneauDiffusion`, `DisponibiliteEncadrant` | Unité de cohérence : tous les invariants du fichier 7 sont vérifiés dans ses méthodes. On ne modifie une sollicitation qu'en passant par la VP. |
| **Aggregate** | `BarPartenaire` (contexte *Bars partenaires*), avec `HorairesOuverture` et `PlageOuverture` | Fiche d'identité du bar. `HorairesOuverture.estOuvertPendant(creneau)` gère les horaires après minuit (ex. 17h → 2h). |
| **Factory** | `ViewingPartyFactory.proposerPour(match)` | Crée une VP valide à partir d'un match du calendrier : construit l'`Affiche`, calcule le `CreneauDiffusion` avec le format, met le statut à *proposée* et émet `VPProposee`. |
| **Domain service** | `RechercheBarsOuverts.barsOuvertsPendant(creneau)` | Règle qui touche **plusieurs agrégats** `BarPartenaire` : produit le read model « bars ouverts sur le créneau du match ». |
| **Domain service** | `VerificationConflitReferent.estDejaReferentPendant(encadrant, creneau)` | Règle qui touche **plusieurs VP** : un encadrant ne peut pas être référent de deux VP qui se chevauchent (question 4 de l'Example Mapping, à confirmer). |
| **Repository** | `ViewingPartyRepository`, `BarPartenaireRepository` | Interfaces du domaine pour charger et sauvegarder un agrégat entier. L'implémentation (ORM, base de données) est hors du domaine. |
| **Anticorruption layer** | `TraducteurCalendrier` | Traduit les événements *Match programmé / reprogrammé* du contexte *Calendrier esport* en `MatchProgramme`, le seul format que connaît la factory. |
| **Domain events** | `VPProposee`, `BarSollicite`, `AccordBarEnregistre`, `RefusBarEnregistre`, `ReferentDesigne`, `ReferentDesiste`, `VPConfirmee`, `VPAnnulee` | Faits du métier publiés par l'agrégat. Ils alimentent les policies (prévenir les encadrants, solliciter un autre bar, trouver un remplaçant) et le contexte *Notifications*. |

## Exemple de déroulé dans le code

1. Le calendrier publie *Match programmé* → `TraducteurCalendrier` → `ViewingPartyFactory.proposerPour()` → `VPProposee`.
2. Le groupe responsable VP consulte `RechercheBarsOuverts` puis appelle `vp.solliciterBar(bar, horaires)` → `BarSollicite`.
3. `vp.enregistrerReponseBar(bar, ACCORD)` → `AccordBarEnregistre`.
4. `vp.designerReferent(lea)`, après vérification par `VerificationConflitReferent` → `ReferentDesigne`.
5. `vp.confirmer(maintenant)` → l'agrégat vérifie ses invariants → `VPConfirmee` → *Notifications* annonce la VP.
6. `ViewingPartyRepository.sauvegarder(vp)` persiste l'agrégat et ses événements.
