# Immobilia — Pilotage Agile et automatisation

Projet P4 réalisé dans le cadre de la formation **Chef de projet No-Code & IA avec OpenClassrooms**.

Ce projet prolonge le MVP Immobilia en organisant les évolutions du produit et en automatisant la communication des nouveautés aux agents de l'agence.

[Consulter le projet précédent — Immobilia MVP (P3)](https://github.com/Maan625/immobilia-no-code-mvp)

## Objectifs

- Structurer et prioriser les besoins dans un Product Backlog.
- Préparer un Sprint Backlog avec un objectif de Sprint et une Definition of Done.
- Générer une note de version à partir des tickets terminés et l'envoyer par email.

## Livrables

| Livrable | Accès |
| --- | --- |
| Product Backlog et Sprint Backlog | [Consulter sur Airtable](https://airtable.com/appXqASYRf3BApFDC/shrYMvJGqNOm0T9tp) |
| Capture du workflow n8n | [Ouvrir le PDF](docs/workflow-n8n.pdf) |
| Capture de l'email de release note reçu | [Ouvrir le PDF](docs/email-release-note.pdf) |

## Organisation Agile

Le travail porte sur les besoins des trois profils d'Immobilia — agents, clients et directrice. Les User Stories sont accompagnées de critères d'acceptation, d'une priorisation MoSCoW et d'une estimation T-shirt.

Le Product Backlog rassemble les fonctionnalités du MVP et les évolutions prévues. Le Sprint Backlog sélectionne le travail à réaliser pour atteindre l'objectif du Sprint.

## Automatisation des notes de version

| Étape | Rôle |
| --- | --- |
| Formulaire n8n | Saisir le numéro de release et l'adresse email du destinataire. |
| Airtable — Search records | Récupérer les tickets de la release choisie ayant le statut « Terminé ». |
| Code in JavaScript | Regrouper les User Stories et leurs descriptions techniques dans un seul texte. |
| Basic LLM Chain + OpenRouter Chat Model | Rédiger une note de version à partir des informations des tickets. |
| Gmail — Send a message | Envoyer la note à l'adresse indiquée dans le formulaire. |

Le workflow a été testé avec **trois tickets fictifs de la release 2**, réunis dans un email portant la mention **[TEST]**. La capture de l'email reçu documente le résultat de cette démonstration.

### Environnement de démonstration

n8n fonctionne **en local** sur l'ordinateur. Airtable, OpenRouter et Gmail nécessitent une connexion Internet et leurs connexions configurées dans n8n.

Le dépôt contient les livrables de présentation. Le workflow est documenté par une capture PDF.

## Compétences mobilisées

- Rédaction de User Stories et de critères d'acceptation.
- Priorisation et estimation du Product Backlog.
- Planification d'un Sprint et définition des critères de qualité.
- Automatisation avec n8n et intégration de services.
- Préparation de données en JavaScript.
- Rédaction de consignes pour un modèle de langage.
- Test du parcours complet jusqu'à la réception de l'email.

**Auteur — Maan AL ALI**
