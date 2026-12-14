# 5. Context Mapping

![Context Map](images/05-context-map.png)

**U** = upstream : son modèle s'impose à l'autre contexte. **D** = downstream : il dépend du modèle de l'autre.

| Relation | Type | Pourquoi ce choix |
|---|---|---|
| Données esport → Calendrier esport | **Open-Host Service / Published Language** (U) · **Anticorruption Layer** (D) | Le fournisseur expose une API publique documentée qu'on ne contrôle pas. Le *Calendrier esport* la traduit dans son propre modèle (`Match`, `Equipe`, `Jeu`). Si on change de fournisseur, seule la couche de traduction change. |
| Calendrier esport → Organisation des VP | **Customer / Supplier** | Le calendrier fournit les matchs, l'organisation les consomme. L'organisation (customer) peut demander des évolutions au calendrier (supplier), par exemple publier un événement *Match reprogrammé*. Elle reçoit les événements *Match programmé / reprogrammé* et les transforme en `Affiche` (voir la couche de traduction `TraducteurCalendrier` dans l'UML). |
| Bars partenaires → Organisation des VP | **Conformist** | Le modèle des bars est très simple (jours et horaires). L'organisation l'utilise tel quel pour vérifier qu'un bar est ouvert pendant le créneau. Une couche de traduction n'apporterait rien. |
| Organisation des VP ↔ Encadrement | **Partnership** + **Shared Kernel** | Les deux contextes évoluent ensemble : une règle sur les encadrants (minimum par VP, conflits d'horaires) touche les deux. Ils partagent un petit noyau commun, le value object `Créneau` (début et fin), utilisé pour les VP comme pour les disponibilités. |
| Organisation des VP → Notifications | **Published Language** (U) · **Conformist** (D) | L'organisation publie ses domain events (*VP proposée*, *VP confirmée*, *Référent désisté*…) dans un format documenté. Le service de notifications s'y conforme et décide seulement du canal. |
| Identité & accès → Organisation des VP, Encadrement | **Open-Host Service** (U) · **Conformist** (D) | Service générique standard : les autres contextes utilisent son identifiant de membre et ses rôles sans les adapter. |

## Relations écartées

- **Separate Ways** entre *Bars partenaires* et *Calendrier esport* : ces deux contextes n'ont aucune raison de communiquer.
- **Big Ball of Mud** : c'est ce que le découpage cherche à éviter. Un seul modèle « Match » partagé partout mélangerait les données de compétition et les données d'organisation.
