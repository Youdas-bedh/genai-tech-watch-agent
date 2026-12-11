# AI News Watch

Veille sur l'intelligence artificielle construite dans n8n. Trois agents, alimentés par Qwen 3.5 35B via Ollama, sélectionnent les articles issus de flux RSS, rédigent un bulletin en français et examinent sa fidélité aux sources avant diffusion sur Telegram.

## Fonctionnement

Les flux Hugging Face, OpenAI et arXiv sont réunis, filtrés sur les 48 dernières heures et dédupliqués. Une table n8n écarte les liens déjà diffusés avant la limite de cinq articles par source. Pour les articles restants, le workflow récupère un extrait de la publication sur les domaines autorisés ; si la lecture échoue, il utilise la description RSS disponible.

- **Research Agent** sélectionne les actualités et peut consulter une source officielle à l'aide d'un outil HTTP limité aux domaines autorisés.
- **Writer Agent** rédige le bulletin en français à partir des informations transmises.
- **Validator Agent** compare le texte aux extraits ou descriptions des articles et demande des corrections si nécessaire. Le Writer dispose de deux reprises au maximum.

Les liens du bulletin sont contrôlés par JavaScript par rapport aux sources collectées, ainsi que sa longueur. Après validation, un nœud JavaScript met en forme les actualités en HTML Telegram : titre, date, résumés, intérêt technique, sources et liens cliquables. Les caractères spéciaux sont échappés, les aperçus de liens sont désactivés et un bulletin trop long est refusé avant envoi. L'historique ne doit être alimenté qu'après confirmation de Telegram. Les contrôles et les agents réduisent le risque d'erreur, mais ne garantissent pas l'exactitude de toutes les affirmations : le Writer et le Validator travaillent sur des extraits bornés ou des descriptions RSS, qui ne remplacent pas une lecture complète.

```mermaid
flowchart LR
    HF[Hugging Face RSS] --> Collecte[Collecte et fusion]
    OA[OpenAI RSS] --> Collecte
    AX[arXiv RSS] --> Collecte
    Collecte --> Filtre[48 heures et dédoublonnage]
    Filtre --> Historique[(Historique n8n)]
    Historique --> Limite[Limite par source]
    Limite --> Extraits[Lecture des publications]
    Extraits --> Research[Research Agent]
    Research --> Sources[Contrôle des sources]
    Sources --> Writer[Writer Agent]
    Writer --> Validator[Validator Agent]
    Validator --> Verdict{Bulletin valide ?}
    Verdict -- Non, deux reprises maximum --> Writer
    Verdict -- Échec définitif --> Stop[Arrêt sans envoi]
    Verdict -- Oui --> Controle[Contrôle des liens et longueur]
    Controle --> Format[Format HTML Telegram]
    Format --> Telegram[Telegram]
    Telegram --> Historique
    Qwen[Ollama · Qwen 3.5 35B] -. modèle .-> Research
    Qwen -. modèle .-> Writer
    Qwen -. modèle .-> Validator
    HTTP[Lecture HTTP de sources autorisées] -. outil .-> Research
    Think[Outil Think] -. outil .-> Research
    Think -. outil .-> Writer
    Think -. outil .-> Validator
```

## Installation

1. Installer n8n et Ollama, puis disposer du modèle `qwen3.5:35b`.
2. Importer `veille_technologique.json` dans n8n.
3. Associer le credential Ollama à chacun des trois modèles et le credential Telegram au nœud d'envoi. Renseigner le Chat ID directement dans n8n.
4. Créer une table d'historique n8n adaptée aux champs du workflow et sélectionner cette table dans les deux nœuds Data Table.
5. Vérifier les flux, les credentials et les associations, puis effectuer un test manuel avant activation de la planification.

L'export est volontairement inactif, dépourvu de credentials et de données épinglées ; le nœud Telegram est désactivé. Il faut configurer les valeurs et réactiver ce nœud avant un test d'envoi. La planification du workflow est réglée à 17 h 24, fuseau `Europe/Paris`.

## Tests et limites

La collecte RSS réelle, la collaboration des trois agents, la détection d'une erreur factuelle introduite volontairement, la transmission de critiques et la correction ont été testées. La vérification déterministe des liens et de la longueur a également été exercée. Un bulletin de démonstration contenant deux articles réels a été accepté par Telegram et l'exécution manuelle n'a pas modifié l'historique. Une lecture du bulletin a cependant révélé des formulations trop affirmatives malgré le Validator. Les prompts ont été renforcés après ce test ; une nouvelle vérification a encore relevé une extrapolation possible. La planification reste inactive.

Le modèle peut manquer une erreur factuelle. Les agents reçoivent un extrait limité de chaque publication ou, en cas d'échec de lecture, la description RSS. Une information hors de cet extrait peut manquer de contexte. Les flux peuvent ne pas fournir assez d'articles récents pour constituer cinq actualités.

## Captures

Les captures du workflow et d'un bulletin reçu seront ajoutées après validation et masquage des informations personnelles.

## Contenu

- `veille_technologique.json` : export importable du workflow, sans secrets.
- `.gitignore` : exclusion des configurations locales et secrets.
