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
- Sélection des cinq actualités les plus pertinentes.
- Collaboration entre trois agents IA spécialisés.
- Validation factuelle et boucle de correction automatique.
- Génération d'un bulletin structuré en français.
- Diffusion sur Telegram.
- Déclenchement manuel ou planifié.

## Architecture

```mermaid
flowchart TD
    HF["Hugging Face"] --> C["Collecte RSS"]
    OA["OpenAI"] --> C
    AX["arXiv"] --> C

    C --> F["Filtrage sur 48 h et dédoublonnage"]
    F --> H["Consultation de l'historique"]
    H --> L["Limite par source"]
    L --> E["Lecture et extraction des publications"]

    subgraph AGENTS["Système multi-agents"]
        R["Research Agent"] --> S["Contrôle des sources"]
        S --> W["Writer Agent"]
        W --> V["Validator Agent"]

        Q["Ollama · Qwen 3.5 35B"]
        Q -.-> R
        Q -.-> W
        Q -.-> V

        HTTP["Outil HTTP"] -.-> R
        T["Outil Think"] -.-> R
        T -.-> W
        T -.-> V
    end

    E --> R
    V --> D{"Bulletin valide ?"}

    D -->|Oui| B["Contrôle des liens et de la longueur"]
    D -->|Non| K{"Reprises disponibles ?"}
    K -->|Oui| W
    K -->|Non| X["Arrêt sans diffusion"]

    B --> HTML["Formatage HTML"]
    HTML --> TG["Telegram"]
    TG --> CF["Confirmation de l'envoi"]
    CF --> DB[("Historique en production")]

    classDef source fill:#475569,color:#ffffff,stroke:#64748b
    classDef agent fill:#285d60,color:#ffffff,stroke:#458479
    classDef model fill:#7054a0,color:#ffffff,stroke:#9276bd
    classDef decision fill:#a87935,color:#ffffff,stroke:#c49a59
    classDef output fill:#237fa8,color:#ffffff,stroke:#56a3c6
    classDef failure fill:#a64b4b,color:#ffffff,stroke:#c76a6a

    class HF,OA,AX source
    class R,W,V agent
    class Q,HTTP,T model
    class D,K decision
    class TG,DB output
    class X failure
```

## Les trois agents

| Agent | Responsabilité | Outils |
|---|---|---|
| Research Agent | Analyse et sélection des publications pertinentes | HTTP, Think |
| Writer Agent | Rédaction et synthèse des actualités en français | Think |
| Validator Agent | Vérification factuelle et identification des erreurs | Think |

Les trois agents utilisent le modèle **Qwen 3.5 35B**, exécuté avec Ollama sur une instance GPU RunPod.

### Research Agent

Analyse les articles collectés, identifie les sujets pertinents et sélectionne les actualités à transmettre au Writer Agent.

Il peut consulter les publications originales grâce à un outil HTTP limité aux domaines autorisés.

### Writer Agent

Génère un bulletin structuré en français à partir des informations sélectionnées.

Chaque actualité contient un titre, un résumé, une explication de son intérêt technique, la source et un lien vers la publication originale.

### Validator Agent

Compare les informations générées aux extraits des publications sources afin d'identifier les erreurs factuelles, les incohérences et les extrapolations.

En cas d'erreur, les remarques sont transmises au Writer Agent pour correction. Cette boucle est limitée à deux reprises.

Si le bulletin n'est pas validé, sa diffusion est annulée.

## Workflow n8n

Les vues ci-dessous proviennent d’une exécution de test réalisée avant la réorganisation du canvas. Sur cette exécution, le nœud Telegram était désactivé.

**Collecte et préparation des sources**

![Collecte RSS, préparation des articles et Research Agent](screenshots/workflow-collecte.png)

**Rédaction, validation et boucle de correction**

![Writer Agent, Validator Agent et boucle de correction](screenshots/workflow-agents-validation.png)

**Contrôle et préparation de la diffusion**

![Validation du bulletin et nœud Telegram désactivé lors du test](screenshots/workflow-diffusion-test.png)

Le workflow est organisé autour de trois étapes :

1. Collecte, filtrage et préparation des publications.
2. Recherche, rédaction et validation par les agents IA.
3. Formatage, diffusion Telegram et mise à jour de l'historique.

Les contrôles JavaScript complètent le travail des agents en vérifiant les liens, la longueur du bulletin et les conditions de diffusion.

## Démonstration

Le bulletin est généré au format HTML et diffusé sur Telegram, avec une présentation adaptée à la lecture sur mobile.

Le bulletin de démonstration reçu sur Telegram est présenté en trois captures :

<p align="center">
  <img src="screenshots/bulletin-01.png" width="450" alt="Début du bulletin Telegram : actualités 1 et 2">
</p>

<details>
<summary>Voir la suite du bulletin</summary>

<p align="center">
  <img src="screenshots/bulletin-02.png" width="450" alt="Suite du bulletin Telegram : actualités 3 et 4">
  <img src="screenshots/bulletin-03.png" width="450" alt="Fin du bulletin Telegram : actualité 5">
</p>

</details>

### Extrait d'un bulletin généré le 11 décembre 2026

**VEILLE IA QUOTIDIENNE**

*5 actualités à retenir aujourd'hui*

---

**🤖 01 | Quand l'échange d'agents améliore-t-il les résultats ?**

Les auteurs rapportent une étude sur la valeur de la communication entre agents pour résoudre des tâches plus complexes ou plus rapidement.

**💡 Pourquoi c'est important ?**

L'objectif est de déterminer si le partage d'informations permet de résoudre des problèmes plus difficiles ou plus vite sans augmenter le temps de coordination.

Hugging Face · 11 décembre 2026

[Lire l'article ↗](https://huggingface.co/blog/training-swarms-part-2)

---

**📰 02 | Copie en flux à l'échelle pétaoctet vers Hugging Face**

Les auteurs rapportent la présentation de hf-s3ream, un outil permettant de copier des données d'Amazon S3 vers les buckets Hugging Face via HFJobs.

**💡 Pourquoi c'est important ?**

La méthode permet de transférer rapidement de grands ensembles de données sans passer par le réseau local ni l'ordinateur de l'utilisateur.

Hugging Face · 11 décembre 2026

[Lire l'article ↗](https://huggingface.co/blog/hf-s3ream)

---

*AI News Watch · Research / Writer / Validator*

Extrait d'un bulletin réel produit par le workflow.

## Technologies utilisées

| Technologie | Utilisation |
|---|---|
| n8n | Orchestration des agents et automatisation |
| Ollama | Exécution locale du LLM |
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

Disposer d'une installation fonctionnelle de n8n et d'Ollama.

```bash
ollama pull qwen3.5:35b
```

### 3. Importer le workflow

Importer le fichier `veille_technologique.json` dans n8n.

### 4. Configurer les services

- Associer les credentials Ollama aux trois modèles.
- Configurer le bot Telegram et renseigner le Chat ID.
- Créer la table d'historique et l'associer aux nœuds Data Table.
- Réactiver le nœud Telegram.

### 5. Exécuter le workflow

Lancer une exécution manuelle depuis n8n.

La planification est configurée pour une exécution quotidienne à 17h24, dans le fuseau horaire `Europe/Paris`.

L'export est volontairement inactif et ne contient aucun credential ni donnée épinglée. La planification doit être activée après vérification de la configuration.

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

Un test contrôlé a notamment consisté à introduire une valeur incorrecte de 90 % dans un résumé alors que la source indiquait 10 %.

Le Validator Agent a détecté cette contradiction, transmis ses remarques au Writer Agent, puis accepté la version corrigée.

## Limites

- La validation par un LLM réduit le risque d'erreur sans garantir une exactitude factuelle absolue.
- Les agents travaillent sur des extraits bornés ou des descriptions RSS, et non systématiquement sur l'intégralité des publications.
- Le nombre d'actualités dépend des publications disponibles au cours des 48 dernières heures.
- Les temps d'exécution dépendent des ressources GPU et du nombre de corrections nécessaires.
- La planification quotidienne reste inactive dans l'attente d'une validation suffisante pour une diffusion sans supervision.

## Organisation du dépôt

```text
genai-tech-watch-agent/
├── README.md
├── veille_technologique.json
├── screenshots/
└── .gitignore
```

## Auteur

**Youdas Bedhouche**

Projet personnel consacré à l'IA agentique, à l'orchestration de LLM et à l'automatisation de workflows.

[Profil GitHub](https://github.com/Youdas-bedh)
