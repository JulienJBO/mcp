# Analyse du projet AWS Step Functions Tool MCP Server

## 🎯 Objectif du projet

Ce projet est un **serveur MCP (Model Context Protocol)** qui permet aux modèles d'IA (comme les LLMs) d'exécuter des workflows AWS Step Functions comme s'il s'agissait d'outils natifs, sans modifier le code des state machines existantes.

**En résumé** : Il transforme vos state machines Step Functions en outils utilisables par l'IA.

## 🏗️ Architecture et fonctionnement

### Le concept de "pont"
```
Modèle IA ↔ Client MCP ↔ Serveur MCP ↔ State Machine ↔ Services AWS
```

Le serveur agit comme un **pont** entre :
- Les modèles d'IA qui veulent exécuter des actions
- Les workflows Step Functions qui orchestrent des opérations AWS complexes

### Flux de fonctionnement

1. **Découverte des state machines** (au démarrage)
   - Liste toutes les state machines AWS
   - Filtre selon les critères configurés (préfixe, liste, tags)
   - Récupère les descriptions et schémas d'entrée
   - Enregistre chaque state machine comme un "outil" MCP

2. **Exécution d'un workflow** (à la demande)
   - Le modèle IA appelle l'outil correspondant
   - Le serveur invoque la state machine avec les paramètres
   - Gère l'exécution selon le type :
     - **STANDARD** : asynchrone avec polling (pour workflows longs)
     - **EXPRESS** : synchrone (pour workflows rapides)
   - Retourne le résultat au modèle

## 🔑 Fonctionnalités principales

### 1. Filtrage des state machines
Trois méthodes combinables :
- **Par préfixe** : `STATE_MACHINE_PREFIX=prod-`
- **Par liste** : `STATE_MACHINE_LIST=workflow1,workflow2`
- **Par tags** : `STATE_MACHINE_TAG_KEY=env` + `STATE_MACHINE_TAG_VALUE=production`

### 2. Documentation enrichie
Le serveur génère automatiquement une documentation complète en combinant :
- La description de la state machine
- Le champ `Comment` de la définition
- Le schéma JSON depuis EventBridge Schema Registry (si configuré)

### 3. Gestion des deux types de workflows
- **Standard** : polling avec `describe_execution` jusqu'à complétion
- **Express** : exécution synchrone avec `start_sync_execution`

### 4. Sécurité
- Authentification IAM pour invoquer les state machines
- Séparation des permissions : le serveur invoque, les state machines accèdent aux ressources
- Pas d'accès direct du modèle aux services AWS

## 📦 Structure du code

```
server.py (fichier principal ~450 lignes)
├── Configuration (variables d'environnement)
├── validate_state_machine_name() - Filtre par nom
├── sanitize_tool_name() - Nettoie les noms pour MCP
├── format_state_machine_response() - Formate les résultats
├── invoke_standard_state_machine_impl() - Exécution asynchrone
├── invoke_express_state_machine_impl() - Exécution synchrone
├── get_schema_from_registry() - Récupère les schémas
├── create_state_machine_tool() - Crée un outil MCP
├── get_schema_arn_from_state_machine_arn() - Lit les tags
├── filter_state_machines_by_tag() - Filtre par tags
├── register_state_machines() - Enregistre tous les outils
└── main() - Point d'entrée
```

## 🔧 Configuration typique

```json
{
  "command": "uvx",
  "args": ["awslabs.stepfunctions-tool-mcp-server@latest"],
  "env": {
    "AWS_PROFILE": "production",
    "AWS_REGION": "eu-west-1",
    "STATE_MACHINE_PREFIX": "ai-",
    "STATE_MACHINE_TAG_KEY": "mcp-enabled",
    "STATE_MACHINE_TAG_VALUE": "true",
    "STATE_MACHINE_INPUT_SCHEMA_ARN_TAG_KEY": "input-schema"
  }
}
```

## 💡 Cas d'usage

- **Automatisation** : L'IA peut déclencher des workflows complexes (déploiements, traitements de données)
- **Orchestration** : Coordonner plusieurs services AWS via Step Functions
- **Intégration** : Connecter des workflows existants à des agents IA sans refactoring

## 🎓 Points clés pour vos collègues

1. **Pas de modification de code** : Les state machines existantes fonctionnent telles quelles
2. **Sécurité par design** : IAM contrôle qui peut invoquer quoi
3. **Documentation automatique** : Le serveur génère la doc pour l'IA
4. **Flexible** : Supporte Standard et Express workflows
5. **Production-ready** : Tests unitaires, Docker, gestion d'erreurs

Le projet est mature (v0.1.14), bien testé (16 fichiers de tests), et suit les bonnes pratiques AWS Labs.

## 🛠️ Développement local

### Configuration depuis les sources

Pour développer ou tester le serveur MCP depuis les sources locales :

1. **Prérequis**
   - `uv` installé ([installation](https://docs.astral.sh/uv/getting-started/installation/))
   - Python 3.10+ (via `uv python install 3.10`)
   - Credentials AWS configurés

2. **Préparation de l'environnement**
   ```bash
   cd src/stepfunctions-tool-mcp-server
   uv venv && uv sync --all-groups
   ```

3. **Configuration du client MCP**
   
   Éditer votre fichier de configuration MCP (ex: `~/.aws/amazonq/mcp.json` pour Amazon Q CLI) :

   ```json
   {
     "mcpServers": {
       "awslabs.stepfunctions-tool-mcp-server": {
         "command": "uv",
         "args": [
           "--directory",
           "/chemin/absolu/vers/stepfunctions-tool-mcp-server/awslabs/stepfunctions_tool_mcp_server",
           "run",
           "server.py"
         ],
         "env": {
           "FASTMCP_LOG_LEVEL": "ERROR",
           "AWS_REGION": "eu-west-1",
           "STATE_MACHINE_PREFIX": "votre-prefixe",
           "STATE_MACHINE_INPUT_SCHEMA_ARN_TAG_KEY": "votre-tag-schema"
         }
       }
     }
   }
   ```

   **Note** : `uv` gère automatiquement l'environnement virtuel, pas besoin de l'activer manuellement.

4. **Test avec MCP Inspector**
   ```bash
   npx @modelcontextprotocol/inspector \
     uv \
     --directory /chemin/absolu/vers/stepfunctions_tool_mcp_server \
     run \
     server.py
   ```

5. **Lancer les tests**
   ```bash
   cd src/stepfunctions-tool-mcp-server
   uv run --frozen pytest --cov --cov-branch --cov-report=term-missing
   ```

### Variables d'environnement disponibles

| Variable | Description | Exemple |
|----------|-------------|---------|
| `AWS_PROFILE` | Profil AWS à utiliser | `production` |
| `AWS_REGION` | Région AWS | `eu-west-1` |
| `STATE_MACHINE_PREFIX` | Préfixe des state machines | `ai-tools-` |
| `STATE_MACHINE_LIST` | Liste de state machines | `workflow1,workflow2` |
| `STATE_MACHINE_TAG_KEY` | Clé de tag pour filtrage | `environment` |
| `STATE_MACHINE_TAG_VALUE` | Valeur de tag pour filtrage | `production` |
| `STATE_MACHINE_INPUT_SCHEMA_ARN_TAG_KEY` | Tag contenant l'ARN du schéma | `input-schema-arn` |
| `FASTMCP_LOG_LEVEL` | Niveau de log | `ERROR`, `INFO`, `DEBUG` |
