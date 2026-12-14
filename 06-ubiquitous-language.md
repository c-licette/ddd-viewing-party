# 6. Ubiquitous language

Le vocabulaire ci-dessous est celui du **groupe responsable VP**. Il est repris **à l'identique dans le code** du core domain : une classe `ViewingParty`, une méthode `confirmer()`, un événement `VPConfirmee`… sans traduction anglaise ni technique.

## Core domain : Organisation des VP

### Concepts

| Terme | Définition | Dans le code |
|---|---|---|
| **Viewing Party (VP)** | Soirée de rediffusion d'**un** match esport dans **un** bar partenaire, encadrée par des membres de l'association. | `ViewingParty` (agrégat) |
| **Affiche** | Ce qu'on rediffuse : le jeu, les deux équipes, la compétition, l'heure de début et le format. C'est une copie figée du match du calendrier. | `Affiche` (value object) |
| **Format** | Nombre de manches du match : BO1, BO3, BO5. Sert à estimer la durée. | `FormatMatch` |
| **Créneau de diffusion** | Période entre le début du match et sa fin estimée. Le bar doit être ouvert sur tout ce créneau. | `CreneauDiffusion` |
| **Groupe responsable VP** | Les membres de l'association qui décident des VP : proposer, solliciter, désigner, confirmer, annuler. | rôle |
| **Bar partenaire** | Bar avec lequel l'association a un partenariat et qui peut accueillir une VP. | `BarPartenaireId` (référence) |
| **Sollicitation** | Demande d'accueil faite à un bar pour une VP. Le contact a lieu hors application ; on enregistre la sollicitation puis la réponse. | `SollicitationBar` (entity) |
| **Accord / Refus** | Réponse du bar à une sollicitation. Tant qu'il n'a pas répondu, elle est *en attente*. | `ReponseBar` |
| **Lieu retenu** | Le bar qui a donné son accord. Une VP n'a qu'un seul lieu retenu. | dérivé des sollicitations |
| **Encadrant VP** | Membre de l'association qui peut encadrer une VP. | `EncadrantId` (référence) |
| **Disponibilité** | Déclaration d'un encadrant indiquant qu'il peut être présent à une VP donnée. | `DisponibiliteEncadrant` |
| **Référent** | L'encadrant disponible désigné comme responsable de la VP pendant la soirée. Il y en a un seul par VP. | `referent` |
| **Désistement** | Le référent annonce qu'il ne pourra pas être présent. La VP n'a alors plus de référent jusqu'à son remplacement. | `retirerReferent()` |

### Cycle de vie d'une VP

| Statut | Signification |
|---|---|
| **Proposée** | Le groupe responsable VP a choisi le match. On cherche un bar et un référent. |
| **Confirmée** | Un bar a donné son accord, un référent est désigné : la VP aura lieu. |
| **Annulée** | La VP n'aura pas lieu (aucun bar, match annulé…). C'est un état définitif. |

### Verbes métier (commandes) et faits (événements)

| Verbe métier | Méthode | Événement produit |
|---|---|---|
| Proposer une VP | `ViewingPartyFactory.proposerPour()` | `VPProposee` |
| Solliciter un bar | `solliciterBar()` | `BarSollicite` |
| Enregistrer la réponse du bar | `enregistrerReponseBar()` | `AccordBarEnregistre` / `RefusBarEnregistre` |
| Enregistrer une disponibilité | `enregistrerDisponibilite()` | |
| Désigner le référent | `designerReferent()` | `ReferentDesigne` |
| Se désister (référent) | `retirerReferent()` | `ReferentDesiste` |
| Confirmer la VP | `confirmer()` | `VPConfirmee` |
| Annuler la VP | `annuler()` | `VPAnnulee` |

### Mots à éviter dans ce contexte

| À éviter | Pourquoi | À utiliser |
|---|---|---|
| « Événement », « soirée » | Trop vague ; « événement » se confond avec les domain events. | **Viewing Party** ou **VP** |
| « Réservation » | Le bar n'est pas réservé via l'app : il donne un accord après un contact hors app. | **Sollicitation**, **Accord** |
| « Match » pour parler de la VP | Le match appartient au calendrier ; la VP le rediffuse. | **Affiche** |
| « Bénévole », « staff » | Pas le vocabulaire de l'association. | **Encadrant VP** |
| « Valider » | Ambigu (valider une dispo ? un bar ?). | **Confirmer** (la VP) |

## Même mot, autre sens dans les contextes voisins

| Terme | Calendrier esport | Encadrement | Bars partenaires |
|---|---|---|---|
| **Match** | Rencontre complète synchronisée depuis le fournisseur (compétition, phase, statut, score). | | |
| **Équipe suivie** | Équipe dont on importe les matchs (KC, M8). | | |
| **Disponibilité** | | Déclaration faite par un membre. | On parle d'**horaires d'ouverture**, pas de disponibilité. |
| **Encadrant** | | Membre avec son profil (pseudo, contact). | |
| **Bar** | | | Fiche d'identité : nom, adresse, jours et horaires d'ouverture. |
