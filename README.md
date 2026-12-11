# AI News Watch

Workflow n8n de veille IA. Il collecte les flux RSS Hugging Face, OpenAI et arXiv, filtre les articles recents et utilise Qwen via Ollama pour preparer un briefing francais.

## Etat du projet

La collecte et la generation ont ete testees. Le controle des liens et la structure d historique sont en cours de validation. Aucun envoi Telegram de bout en bout n est revendique.

## Configuration

Importer le workflow dans n8n, configurer le credential Ollama et le credential Telegram, renseigner le Chat ID et reconfigurer la table d historique. Ne pas ajouter de credentials ou de donnees personnelles a Git.

La planification est configuree a 17 h 24, fuseau Europe/Paris. Le workflow est inactif et le noeud Telegram desactive dans cet export. Les resumes doivent etre verifies a partir des sources avant diffusion.
