# 4. Bounded contexts et context distillation

## Découpage en bounded contexts

Chaque bounded context a ses propres règles, son propre vocabulaire et correspond à **un sous-domaine** (1 bounded context = 1 subdomain).

| Bounded context | Responsabilité | Ce qu'il ne fait pas |
|---|---|---|
| **Organisation des VP** | Proposer une VP pour un match, solliciter des bars, enregistrer leurs réponses, désigner le référent, confirmer ou annuler. Il garantit les règles de l'Example Mapping. | Il ne connaît ni les détails des compétitions ni les fiches complètes des bars et des membres. |
| **Calendrier esport** | Gérer les équipes et les jeux suivis, synchroniser les matchs avec le fournisseur externe, publier les matchs programmés ou reprogrammés. | Il ne sait pas ce qu'est une VP. |
| **Encadrement** | Gérer les encadrants VP et leurs déclarations de disponibilité. | Il ne décide pas qui est référent (c'est une décision d'organisation). |
| **Bars partenaires** | Gérer la fiche d'identité de chaque bar : nom, adresse, jours et horaires d'ouverture (plus tard capacité, écrans…). | Il ne sait pas si un bar a été sollicité pour une VP. |
| **Données esport** | Fournir les calendriers des compétitions (service externe, type API PandaScore ou Liquipedia). | Rien de spécifique à l'association. |
| **Notifications** | Prévenir les encadrants et les membres (Discord, e-mail). | Il ne décide pas quand prévenir : il réagit aux événements. |
| **Identité & accès** | Connexion des membres et rôles (groupe responsable VP, encadrant). | |

### Pourquoi ces frontières ?

Le constat du cours se vérifie : **un même mot n'a pas le même sens partout.**

- **Match** : dans *Calendrier esport*, c'est une rencontre complète (compétition, phase, score, statut, format). Dans *Organisation des VP*, seule compte l'**affiche** : qui joue, quand et dans quel format. C'est une copie figée au moment où la VP est proposée.
- **Disponibilité** : dans *Encadrement*, c'est la déclaration d'un membre. Dans *Bars partenaires*, on parle d'**horaires d'ouverture**. Dans *Organisation des VP*, c'est la condition pour pouvoir être désigné référent.
- **Encadrant** : dans *Encadrement*, c'est un membre avec son profil. Dans *Organisation des VP*, ce n'est qu'un identifiant qui s'est déclaré disponible, et éventuellement le **référent**.

## Context distillation

![Context distillation](images/04-context-distillation.png)

| Sous-domaine | Type | Justification | Effort et ressources |
|---|---|---|---|
| **Organisation des VP** | **Core domain** | C'est la raison d'être de l'application : faire coïncider un match, un bar ouvert et des encadrants disponibles. Aucun outil du marché ne le fait pour l'association. Les règles sont nombreuses et vont évoluer (minimum d'encadrants, conflits, reprogrammation). | Budget élevé · métier expérimenté (groupe responsable VP) · développeur senior |
| **Calendrier esport** | Supporting | Indispensable et propre à l'asso (équipes et jeux suivis), mais simple : un filtre et une synchronisation. | Budget modéré · développeur intermédiaire ou junior |
| **Encadrement** | Supporting | Propre à l'asso mais simple : une liste de membres et leurs déclarations. | Budget modéré |
| **Bars partenaires** | Supporting | Une fiche d'identité avec des horaires : peu de règles, mais le seul calcul utile (« ouvert pendant le créneau ? ») est spécifique. | Budget modéré |
| **Données esport** | Generic | Problème déjà résolu par des fournisseurs spécialisés : on achète ou on consomme une API. | Budget faible · partenaire externe |
| **Notifications** | Generic | Envoi de messages : bot Discord, service d'e-mail. | Budget faible · solution du marché |
| **Identité & accès** | Generic | Authentification standard (OAuth Discord, Keycloak…). | Budget faible · solution du marché |
