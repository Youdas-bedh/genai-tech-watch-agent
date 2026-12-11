# AI News Watch

Système multi-agents de recherche, de synthèse et de validation des actualités IA, avec diffusion sur Telegram via n8n, Ollama et Qwen.

## Présentation

AI News Watch automatise la recherche et l'analyse des dernières avancées en IA à partir de publications techniques et scientifiques.

Le système repose sur trois agents spécialisés qui collaborent pour sélectionner les actualités pertinentes, rédiger un bulletin en français et vérifier la fidélité des informations aux sources avant leur diffusion sur Telegram.

## Fonctionnalités

- Collecte automatique des publications de Hugging Face, OpenAI et arXiv.
- Filtrage des publications sur les 48 dernières heures.
- Dédoublonnage et historique des articles diffusés.
- Consultation des publications originales via HTTP.
- Sélection de cinq actualités pertinentes au maximum.
- Orchestration de trois agents IA spécialisés.
- Validation factuelle et boucle de correction automatique.
- Génération d'un bulletin structuré en français.
- Diffusion sur Telegram.
- Déclenchement manuel ou planifié.

## Architecture

<p align="center">
  <img src="screenshots/architecture.svg" width="100%" alt="Architecture multi-agents AI News Watch">
</p>

Le workflow est organisé autour de trois étapes : la préparation des publications, l'orchestration des agents IA, puis la validation et la diffusion du bulletin.

<details>
<summary><b>Voir le workflow n8n complet</b></summary>

### Collecte et préparation des sources

![Collecte RSS et préparation des articles](screenshots/workflow-collecte.png)

### Orchestration multi-agents

![Writer Agent, Validator Agent et boucle de correction](screenshots/workflow-agents-validation.png)

### Validation et diffusion

![Contrôle du bulletin et préparation de l'envoi Telegram](screenshots/workflow-diffusion-test.png)

*Captures réalisées lors d'une exécution de test avec le nœud Telegram désactivé, avant la réorganisation du canvas.*

</details>

## Système multi-agents

Les trois agents utilisent le modèle **Qwen 3.5 35B**, exécuté avec Ollama sur une instance GPU RunPod. Chaque agent possède son propre rôle, ses instructions et ses outils.

| Agent | Responsabilité | Outils |
|---|---|---|
| Research Agent | Analyse et sélection des publications pertinentes | HTTP, Think |
| Writer Agent | Rédaction et synthèse des actualités en français | Think |
| Validator Agent | Vérification factuelle et identification des erreurs | Think |

### Research Agent

Analyse les articles collectés et sélectionne les actualités présentant un intérêt technique.

Il dispose d'un outil HTTP permettant de consulter les publications originales sur les domaines autorisés lorsque les informations disponibles sont insuffisantes.

### Writer Agent

Génère un bulletin structuré en français à partir des informations transmises par le Research Agent.

Chaque actualité contient un titre, un résumé, une explication de son intérêt technique, sa date de publication, sa source et un lien vers l'article original.

### Validator Agent

Compare les résumés aux informations sources pour identifier les erreurs factuelles, les incohérences et les extrapolations.

Lorsqu'une erreur est détectée, les remarques sont transmises au Writer Agent pour correction. Cette boucle est limitée à deux reprises.

Si le bulletin n'est pas validé, sa diffusion est annulée.

### Contrôles déterministes

Des traitements JavaScript complètent le travail des agents :

- Vérification des liens par rapport aux sources collectées.
- Contrôle de la longueur du bulletin.
- Formatage HTML compatible avec Telegram.
- Échappement des caractères spéciaux.
- Mise à jour de l'historique en production uniquement après confirmation de l'envoi.

## Démonstration

Le bulletin est diffusé sur Telegram dans un format structuré, adapté à la lecture sur mobile.

L'exemple suivant correspond à un bulletin de cinq actualités généré le 11 décembre 2026.

<p align="center">
  <img src="screenshots/bulletin-01.png" width="450" alt="Bulletin AI News Watch reçu sur Telegram">
</p>

<details>
<summary><b>Voir la suite du bulletin</b></summary>

<p align="center">
  <img src="screenshots/bulletin-02.png" width="450" alt="Suite du bulletin Telegram">
</p>

<p align="center">
  <img src="screenshots/bulletin-03.png" width="450" alt="Fin du bulletin Telegram">
</p>

</details>

## Technologies utilisées

| Technologie | Utilisation |
|---|---|
| n8n | Orchestration des workflows et des agents IA |
| Ollama | Exécution locale du modèle de langage |
| Qwen 3.5 35B | Recherche, rédaction et validation |
| JavaScript | Traitement des données et contrôles déterministes |
| RSS | Collecte des publications |
| HTTP | Consultation des sources originales |
| n8n Data Tables | Historique et dédoublonnage |
| Telegram Bot API | Diffusion des bulletins |
| RunPod | Déploiement sur GPU |
| Linux | Environnement d'exécution |

## Installation et configuration

### 1. Cloner le dépôt

```bash
git clone https://github.com/Youdas-bedh/genai-tech-watch-agent.git
cd genai-tech-watch-agent
```

### 2. Installer le modèle

Disposer d'une installation fonctionnelle de n8n et d'Ollama, ainsi que des ressources nécessaires à l'exécution du modèle.

```bash
ollama pull qwen3.5:35b
```

### 3. Importer le workflow

Importer le fichier [`veille_technologique.json`](veille_technologique.json) dans n8n.

### 4. Configurer les services

**Ollama**

Associer les credentials Ollama aux trois modèles utilisés par les agents.

**Telegram**

Créer un bot avec BotFather, configurer ses credentials dans n8n et renseigner le Chat ID du destinataire.

**Historique**

Créer la table d'historique avec les champs utilisés dans le workflow, puis l'associer aux deux nœuds Data Table.

### 5. Exécuter le workflow

Réactiver le nœud Telegram après configuration et lancer une exécution manuelle.

Le déclenchement planifié est configuré pour une exécution quotidienne à 17h24, dans le fuseau horaire `Europe/Paris`.

L'export est volontairement inactif et ne contient aucun credential ni donnée épinglée. La planification doit être activée après vérification du fonctionnement.

## Tests réalisés

| Scénario | Résultat observé |
|---|---|
| Collecte de publications RSS réelles | Fonctionnelle |
| Collaboration entre les trois agents | Testée |
| Détection d'une erreur factuelle volontaire | Réussie sur le scénario testé |
| Correction automatique du résumé | Réussie sur le scénario testé |
| Limitation des tentatives de correction | Vérifiée |
| Contrôle des liens et de la longueur | Testé |
| Diffusion Telegram | Testée |
| Exécution manuelle sans modification de l'historique | Vérifiée |

Un test contrôlé a consisté à introduire une valeur incorrecte de 90 % dans un résumé alors que la source indiquait 10 %.

Le Validator Agent a détecté cette contradiction et transmis ses remarques au Writer Agent, qui a produit une version corrigée. Le Validator a ensuite accepté le résultat.

## Limites

- La validation par un LLM réduit le risque d'erreur sans garantir une exactitude factuelle absolue.
- Les agents travaillent sur des extraits de publications ou des descriptions RSS lorsque le contenu original est inaccessible.
- Le nombre d'actualités dépend des publications disponibles au cours des 48 dernières heures.
- Le temps d'exécution dépend des ressources GPU et du nombre de corrections nécessaires.
- La planification quotidienne reste inactive dans l'attente d'une validation suffisante pour une diffusion sans supervision.

## Organisation du dépôt

```text
genai-tech-watch-agent/
├── README.md
├── veille_technologique.json
├── screenshots/
│   ├── architecture.svg
│   ├── workflow-collecte.png
│   ├── workflow-agents-validation.png
│   ├── workflow-diffusion-test.png
│   ├── bulletin-01.png
│   ├── bulletin-02.png
│   └── bulletin-03.png
└── .gitignore
```

## Auteur

**Youdas Bedhouche**

Projet personnel consacré à l'IA agentique, à l'orchestration de LLM et à l'automatisation de workflows.

[Profil GitHub](https://github.com/Youdas-bedh)
