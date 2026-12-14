# 2. Example Mapping

Atelier fait sur **une grosse user story** du scénario : la confirmation d'une VP. C'est là que se rejoignent toutes les règles métier (bar, référent, match).

![Example Mapping](images/02-example-mapping.png)

## User story

> En tant que **groupe responsable VP**, je veux **confirmer une viewing party** pour un match afin que les membres sachent qu'elle aura bien lieu, dans quel bar et avec quel référent.

## Règles et exemples

### R1 · Un bar partenaire doit avoir donné son accord

- **Given** la VP KC vs G2 (LEC) est proposée et le bar « Le Spot » a donné son accord
  **When** on confirme la VP
  **Then** la VP est confirmée au Spot.
- **Given** la VP est proposée et le seul bar sollicité n'a pas encore répondu
  **When** on confirme la VP
  **Then** la confirmation est refusée : « aucun bar n'a donné son accord ».

### R2 · Le bar doit être ouvert pendant tout le créneau de diffusion

- **Given** un match BO3 qui commence à 18h (fin estimée 21h) et un bar ouvert de 17h à 2h
  **When** on enregistre son accord
  **Then** l'accord est accepté.
- **Given** un match BO5 qui commence à 21h (fin estimée 1h) et un bar qui ferme à minuit
  **When** on sollicite ce bar
  **Then** la sollicitation est refusée : « bar fermé pendant une partie du créneau ».
- **Given** un match le lundi et un bar fermé le lundi
  **When** on cherche les bars disponibles
  **Then** ce bar n'apparaît pas dans la liste.

### R3 · Un référent doit être désigné parmi les encadrants disponibles

- **Given** Léa a déclaré sa disponibilité pour la VP
  **When** on désigne Léa comme référente
  **Then** Léa est la référente de la VP.
- **Given** Tom n'a pas déclaré sa disponibilité pour la VP
  **When** on désigne Tom comme référent
  **Then** la désignation est refusée : « Tom n'est pas disponible ».
- **Given** la VP a un bar d'accord mais aucun référent
  **When** on confirme la VP
  **Then** la confirmation est refusée : « aucun référent désigné ».

### R4 · On ne confirme pas une VP dont le match a déjà commencé

- **Given** le match commence le 20/03 à 18h et nous sommes le 20/03 à 18h05
  **When** on confirme la VP
  **Then** la confirmation est refusée : « le match a déjà commencé ».

### R5 · Une VP annulée ne peut plus être confirmée

- **Given** la VP M8 vs Vitality (RL) a été annulée
  **When** on confirme la VP
  **Then** la confirmation est refusée : « VP annulée ».

## Questions en suspens

1. Faut-il un nombre minimum d'encadrants en plus du référent ?
2. Comment estimer la fin d'un match (BO1, BO3, BO5) ? Faut-il une durée moyenne par jeu ?
3. Peut-on organiser deux VP pour le même match dans deux bars différents ?
4. Un encadrant peut-il être référent de deux VP qui se chevauchent ?
5. Combien de temps avant le match faut-il avoir confirmé ?

## Lecture de l'atelier

La story compte cinq règles et au plus trois exemples par règle. Elle reste donc d'une taille raisonnable et n'a pas besoin d'être redécoupée. La règle R2 est la plus riche. Avec la question 2, elle montre que la **durée estimée d'un match** est un vrai concept métier : elle devient le value object `FormatMatch` avec `dureeEstimee()` dans la modélisation (fichier 7).
