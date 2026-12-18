# Règles du dépôt — WarLike Networks

## Ce dépôt

L'infrastructure de numérotation et de routage de WarLike Telecom et WarLike Chat : une console statique, des Pages Functions (`functions/api/`), une base D1 (`migrations/`) et le routage des notifications push (`lib/`). Les numéros attribués sont internes (`WL-7…`) : ils ne sont pas E.164 et ne s'appellent pas depuis le réseau public.

## Avant de proposer un changement

```sh
npm test
node --check 'functions/api/[[path]].js'
node --check app.js
```

## Interdit ici

- Annoncer un numéro public, un appel ou un SMS vers l'extérieur : rien de tel n'existe à ce stade (WL-HONEST-001).
- Un secret côté client, ou dans le dépôt : clés VAPID privées, identifiants TURN, jetons. Ils vivent dans les secrets Cloudflare.
- Un compte local ou une vérification d'identité côté navigateur : l'authentification passe par la session WarLike Server, vérifiée côté serveur.
- Modifier une migration déjà appliquée : un changement de schéma est une nouvelle migration numérotée (WL-DATA-001).
- Assouplir une vérification de rôle, de quota ou de suspension de ligne pour faire passer un test.
- Un script écrit dans la page, un `onclick="…"` ou une ressource d'un autre site : la politique est `script-src 'self'`, `style-src 'self'` (WL-WEB-004).
- Journaliser le contenu d'un message, un numéro complet ou une charge de notification.

## Autorisations

- Travail sur branche dédiée ; cinq pull requests ouvertes au plus (WL-PR-005).
- Ouvrir une PR, fusionner, modifier `main`, déployer, appliquer une migration ou toucher à Cloudflare : autorisation explicite du propriétaire (WL-PR-006).

## Règles communes

Ce dépôt suit la bible de production WarLike (dépôt `WarLike-Bible-`). Quand les capacités changent, le README et la version changent dans la même PR (WL-WORK-004).
