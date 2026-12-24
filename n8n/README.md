# n8n Workflows — SOC Monitoring

Template versionné issu de l'instance n8n (`http://soc-snapshot-http:8080/snapshot.json`).

## Fichier
- `workflows/soc-readonly-snapshot-telegram.json` : polling périodique du snapshot SOC, détection d'alerte (`load1m > 2.0` ou `prometheus:1` absent), anti-spam avec cooldown de 30 minutes (`firing`, `reminder`, `resolved`) via `$getWorkflowStaticData('global')`, envoi Telegram.

## Réimportation
1. Importer le JSON dans n8n.
2. Rattacher le credential **Telegram account 2** sur le nœud *Send a text message*.
3. Remplacer `<TELEGRAM_CHAT_ID>` par l'identifiant cible et adapter `<SOC_HOST>` si besoin.
4. Vérifier que le workflow est en **Published** avant de quitter l'éditeur.
