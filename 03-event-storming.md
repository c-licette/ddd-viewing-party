# 3. Event Storming

Niveau **Process Level** sur le scénario « organiser une viewing party ».

![Event Storming](images/03-event-storming.png)

## Déroulé de l'atelier

1. **Événements en vrac**, au participe passé : bar partenaire référencé, équipe suivie, match programmé, VP proposée, disponibilité déclarée, bar sollicité, accord du bar enregistré, référent désigné, VP confirmée…
2. **Remise dans l'ordre chronologique** (de gauche à droite sur le tableau).
3. **Ajout des commandes et des acteurs** qui les déclenchent.
4. **Enrichissement** avec les read models, les policies et les hotspots.
5. **Délimitation des bounded contexts** (bandeaux en pointillés).

## Légende

| Couleur | Concept | Exemple |
|---|---|---|
| Orange | Événement : fait passé qui change l'état du système | *VP confirmée* |
| Bleu | Commande : décision qui produit un événement | *Confirmer la VP* |
| Jaune | Acteur : personne qui prend la décision | *Groupe responsable VP* |
| Rose | Système externe | *Fournisseur de données esport* |
| Jaune pâle | Agrégat qui reçoit la commande | *ViewingParty* |
| Vert | Read model : info nécessaire pour décider | *Bars ouverts sur le créneau du match* |
| Violet | Policy : réaction automatique à un événement | *Quand un bar refuse : solliciter un autre bar* |
| Rouge | Hotspot : question ou problème ouvert | *Faut-il un minimum d'encadrants ?* |

## Policies identifiées

| Quand… | alors… |
|---|---|
| chaque nuit | synchroniser le calendrier avec le fournisseur de données |
| une VP est proposée | prévenir les encadrants pour qu'ils déclarent leur disponibilité |
| un bar refuse | solliciter un autre bar partenaire |
| le référent se désiste | désigner un remplaçant parmi les encadrants disponibles |

## Hotspots

| Hotspot | Pourquoi c'est important |
|---|---|
| Capacité, écrans, son des bars | Hors scope aujourd'hui, mais la fiche bar devra pouvoir s'enrichir. |
| Match reprogrammé | Jamais arrivé, mais le fournisseur peut l'envoyer. Il faut décider quoi faire d'une VP déjà confirmée. |
| Canal pour prévenir les encadrants | Discord ? Notification dans l'app ? Cela relève d'un sous-domaine générique. |
| Contact du bar hors application | L'app ne trace que la réponse : pas d'historique des échanges. |
| Nombre minimum d'encadrants | Règle à valider avec le groupe responsable VP. |
| Annonce aux membres | Canal et délai à définir après confirmation. |
| Motifs d'annulation | Aucun bar, match annulé, pas de référent… liste à figer. |

## Bounded contexts qui en ressortent

Les bandeaux du tableau font apparaître quatre zones métier : **Bars partenaires**, **Calendrier esport**, **Organisation des VP** et **Encadrement**. Les hotspots en font apparaître deux autres, techniques et génériques : **Notifications** et **Identité & accès**. Le découpage est détaillé dans le fichier suivant.
