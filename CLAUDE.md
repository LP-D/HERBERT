# HERBERT

Moteur local en Python (bibliothèque standard et pydantic v2, pytest pour les tests) qui encadre l'usage de Claude Code sur des projets
personnels : hooks de sécurité, tâches, preuves de changement, orchestration headless. Projet en français.

## Où chercher

- `engine.py` : point d'entrée ; commandes dans `app/cli/main.py`.
- `app/policy/` : commandes et chemins autorisés. `app/state_machine/` : états des tâches. `app/database/` : SQLite.
- `app/headless_orchestrator.py`, `app/claude_headless.py` : appels à `claude` en headless.
- `app/push_classifier.py` : classement AUTO / MANUAL_REQUIRED d'un diff.
- `docs/DECISIONS.md` : raison de chaque choix. Chercher la section utile avant de proposer un changement de périmètre.

## Commandes

    python -m pytest tests/unit/test_X.py -q    # pendant le travail
    python -m pytest tests/ -q                  # avant un commit (plusieurs minutes)
    python scripts/verify_security.py           # après toute modification des hooks ou de la politique
    python engine.py doctor --security

## Règles

- **Le push est humain** : `engine sync push` est la seule commande qui pousse. N'en ajouter aucune autre, même indirecte.
- **Politique de sécurité** : `app/policy/command_policy.py` est la seule source. Ne jamais ajouter à la main une règle dans
  `.claude/settings.json` ou `.claude/hooks/pre_tool_use.py` ; un test refuse toute divergence. Les hooks bloquent l'écriture de
  `settings.json` : demander à l'utilisateur au lieu de contourner.
- **Dans le doute, MANUAL_REQUIRED** : aucun critère ne bascule vers AUTO par défaut.
- **Headless** : nombre d'itérations plafonné par `config/system.yaml`, modèle toujours explicite, jamais de tentative silencieuse.
- **Base** : tout changement de schéma passe par une nouvelle migration numérotée dans `migrations/`. Ne pas modifier une migration existante.
- **Aucune dépendance ajoutée** : `config/system.yaml` est lu par un parseur maison à un seul niveau d'imbrication.
- **Tests isolés** : utiliser les fixtures de `conftest.py`, jamais `data/herbert.db`.
- Une session = un projet : ne pas modifier un autre projet depuis une session ouverte ici.
