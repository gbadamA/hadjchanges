# Déploiement HadjChanges — plan gratuit

Ordre à respecter : les services externes **avant** Render, car Render demande
leurs valeurs à la création. Chaque étape dit ce qui casse si on la saute.

---

## 1. La base de données — Neon

Créer un compte sur [neon.tech](https://neon.tech), puis un projet en région
**Europe (Frankfurt)** — la même que l'API sur Render, pour éviter un
aller-retour réseau sur chaque requête.

> **Pourquoi pas le PostgreSQL de Render ?** Son offre gratuite **expire à
> 90 jours et détruit la base**. C'est ce qui a mis PREVENTIX 360 hors service.
> Neon suspend après inactivité mais **ne supprime pas**. Même coût : zéro.
>
> **Pourquoi pas Supabase ?** Le compte existe, mais son offre gratuite plafonne
> à **2 projets actifs** et les deux places sont prises (`systemcollaboratif`,
> `preventix-360`). Neon a son propre quota, indépendant.

### ⚠️ DEUX chaînes de connexion, pas une

Neon en fournit deux, et les confondre empêche l'API de démarrer :

| Variable | Chaîne à copier | Usage |
|---|---|---|
| `DATABASE_URL` | hôte **avec** `-pooler` | requêtes de l'application |
| `DIRECT_URL` | hôte **sans** `-pooler` | migrations uniquement |

Ajouter `?sslmode=require` aux deux — Neon refuse les connexions en clair.

`prisma migrate deploy` crée des verrous consultatifs que pgBouncer, le pooleur
de Neon, ne sait pas relayer. Comme les migrations tournent **au démarrage du
conteneur**, une `DIRECT_URL` poolée ou absente ne donne pas une erreur de
migration : **l'API ne démarre pas du tout**.

Les migrations s'appliquent ensuite seules au premier démarrage
(`api/Dockerfile`), il n'y a rien à lancer à la main.

## 2. Le stockage des fichiers — Cloudflare R2 (10 Go gratuits)

Créer un bucket et une clé d'accès. Noter : endpoint, région, nom du bucket,
clé, secret.

> **Ce n'est pas optionnel.** Le disque d'un conteneur Render est **éphémère** :
> il est remis à zéro à chaque redéploiement *et* à chaque réveil après veille.
> Sans stockage externe, les **pièces d'identité et les reçus de paiement
> déposés par les clients disparaissent**. Ce sont des pièces de conformité
> KYC/LCB-FT : leur perte n'est pas un désagrément, c'est un manquement.

## 3. Le courriel — Mailtrap

Récupérer hôte, port, identifiant et mot de passe dans l'interface Mailtrap.

> ### ⚠️ Sandbox ou Live : ce n'est pas le même serveur
>
> | Serveur | Comportement |
> |---|---|
> | `sandbox.smtp.mailtrap.io` (port 2525) | **Capture** les messages dans une boîte de test. **Rien n'est livré.** |
> | `live.smtp.mailtrap.io` (port 587) | Envoie réellement aux destinataires. |
>
> Le sandbox est parfait pour vérifier le rendu des courriels avant ouverture au
> public. Mais le laisser en production donne l'illusion que tout fonctionne —
> l'API signale l'envoi comme réussi — alors qu'**aucun client ne reçoit rien**.
> Le domaine d'envoi doit être vérifié chez Mailtrap pour utiliser le Live.

Sans relais, les notifications par courriel échouent silencieusement ; l'API
démarre quand même.

## 4. Hébergement — VPS (option retenue)

Tout est dans `deploy/`. Sur le VPS, une fois Docker et le dépôt en place :

```bash
cd deploy
cp .env.example .env
nano .env          # domaines, Neon, JWT, R2, Mailtrap
docker compose up -d --build
```

### ⚠️ Un nom de domaine est OBLIGATOIRE

Let's Encrypt ne certifie pas une adresse IP. Sans domaine, l'API resterait en
`http`, et l'application mobile **refuserait de s'y connecter** : le trafic en
clair y est désormais interdit, et c'est voulu.

Faire pointer **deux enregistrements A** vers l'IP du VPS **avant** le premier
démarrage — Caddy demande les certificats immédiatement, et Let's Encrypt limite
à 5 échecs par heure et par domaine. Un DNS pas encore propagé peut donc vous
bloquer une heure.

| Enregistrement | Cible |
|---|---|
| `api.hadjchanges.ci` | IP du VPS |
| `admin.hadjchanges.ci` | IP du VPS |

### Ce que fait le montage

- **Caddy** termine le TLS, obtient et **renouvelle seul** les certificats. Rien
  à surveiller — un certificat expiré coupe l'application mobile sans le moindre
  message côté serveur.
- **L'API et le tableau de bord n'exposent aucun port** vers l'extérieur : ils ne
  sont joignables que par Caddy. Publier le 3061 contournerait le TLS.
- Les certificats sont dans un **volume** : sans lui, chaque redémarrage en
  redemanderait de nouveaux.
- Les WebSockets du suivi temps réel passent sans configuration particulière.

### Derrière le proxy partagé du VPS FITYA (montage en service)

Le VPS Contabo `13.140.134.153` héberge plusieurs projets derrière **un seul**
Caddy (`/opt/proxy`, réseau Docker externe `web`). Le Caddy de ce compose
(profil `caddy`) n'y est donc **pas** démarré : il prendrait les ports 80/443.

- Code dans `/opt/apps/hadjchanges`, secrets dans `deploy/.env` (droits 600).
- Site déclaré dans `/opt/proxy/sites/hadjchanges.caddy`, qui vise
  `hadjchanges-api:3061` et `hadjchanges-admin:3060` — les **noms de
  conteneur**, uniques, et non `api` / `admin`, qu'un autre projet du même
  réseau pourrait aussi porter.
- `https://hadjchanges.fityalogisticgroup.com` (tableau de bord) et
  `https://api-hadjchanges.fityalogisticgroup.com` (API).
- Démonstration : `PAYMENT_DEMO=true`, stockage `local` sur le volume `uploads`.
- Sauvegarde de la base chaque nuit à 2 h (crontab de `deploy`). ⚠️ Le volume
  `uploads` (pièces KYC) n'est pas encore sauvegardé, et rien ne sort de la machine.

Mise à jour du code : renvoyer `api/ admin/ deploy/` dans `/opt/apps/hadjchanges`,
puis `docker compose up -d --build api admin`.

### Générer les deux secrets JWT

```bash
openssl rand -base64 48
```

Deux valeurs **différentes**. Réutiliser la même pour l'accès et le
rafraîchissement permettrait de forger un jeton d'accès à partir d'un jeton de
rafraîchissement.

### Après le premier démarrage

```bash
docker compose logs -f api      # les migrations s'appliquent au lancement
curl https://api.hadjchanges.ci/api/health
```

> **Le VPS n'a pas de veille**, contrairement au plan gratuit de Render : pas de
> réveil à 50 secondes, et les WebSockets restent ouverts. En contrepartie, les
> **sauvegardes vous incombent** — la base est chez Neon, qui les gère, mais si
> vous basculez un jour vers un PostgreSQL local au VPS, plus personne ne les
> fera à votre place.

---

## 4 bis. Render (option abandonnée, conservée pour mémoire)

1. **New → Blueprint**, pointer le dépôt `gbadamA/hadjchanges`, branche à
   déployer. Render lit `render.yaml` et crée les deux services.
2. Renseigner les variables marquées `sync: false` (elles sont volontairement
   absentes du dépôt) :

   | Variable | Source |
   |---|---|
   | `DATABASE_URL`, `DIRECT_URL` | étape 1 — **deux chaînes différentes** |
   | `S3_ENDPOINT`, `S3_REGION`, `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` | étape 2 |
   | `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | étape 3 |
   | `WHATSAPP_*`, `TWILIO_*` | facultatif — l'API démarre sans |

   `JWT_ACCESS_SECRET` et `JWT_REFRESH_SECRET` sont générés par Render.
   `CORS_ORIGINS` et `NEXT_PUBLIC_API_URL` se remplissent tout seuls, les deux
   services se référençant mutuellement.

3. Créer le premier compte administrateur (le seed n'est pas rejoué en
   production).

## 5. Le mobile, une fois l'API en ligne

Trois gestes, dans cet ordre :

1. `mobile/.env` → `EXPO_PUBLIC_API_URL="https://<api>.onrender.com"`.
2. **Retirer** `usesCleartextTraffic` de `app.json` (plugin
   `expo-build-properties`) : il n'existait que pour joindre une API en `http://`
   sur le réseau local. Le laisser affaiblirait l'application sans raison.
3. `npx expo prebuild --platform android --clean`, puis reconstruire l'APK.

L'APK ne dépendra alors plus de l'IP Wi-Fi du poste.

---

## Ce que le plan gratuit impose de savoir

| Fait | Conséquence visible |
|---|---|
| Le service **s'endort** après ~15 min sans trafic | La première requête suivante prend ~50 s. Ce n'est pas une panne. |
| La veille **coupe les WebSockets** | Le mobile se reconnecte seul et **recharge ses données** (`useTransactionUpdates`), sans quoi un statut changé pendant la veille resterait affiché périmé — en ayant l'air à jour. |
| Le disque est **éphémère** | Voir étape 2. |
| 750 h/mois d'exécution | Suffisant pour deux services qui dorment la nuit. |

## Vérifié avant livraison

- Image API : construite, et **démarre** — elle échoue proprement sur `P1001`
  quand la base est injoignable, ce qui prouve que les migrations tournent bien
  *avant* le serveur.
- Image tableau de bord : construite (340 Mo), sortie `standalone` fonctionnelle.
- Polices **embarquées** (`next/font/local`) : plus aucun appel à Google Fonts
  pendant la construction. Un incident chez eux faisait échouer le déploiement —
  c'est arrivé pendant la préparation (`NextFontError`, `ETIMEDOUT`).
- Normalisation du schéma d'URL : Render expose les hôtes **sans** `https://`.
  Sans complétion, le tableau de bord aurait appelé sa propre origine et
  **aucune** origine CORS n'aurait correspondu. Testé sur 9 cas.

## Deux fichiers Caddy, a ne pas confondre

| Fichier | Role |
|---|---|
| `deploy/hadjchanges.caddy` | **Ce qui tourne.** Copie de reference de `/opt/proxy/sites/hadjchanges.caddy`, le proxy partage du VPS FITYA. Versionnee ici depuis le 2026-12-03 : jusque-la elle n'existait QUE sur le serveur. |
| `deploy/Caddyfile` | Repli pour un hebergement **autonome**, ou HadjChanges porterait son propre Caddy. Monte par le service `caddy` du compose, derriere `profiles: ["caddy"]` : il ne demarre pas sur le VPS. |

Les deux divergent volontairement : sur le proxy partage, les conteneurs sont
joints par leur nom unique (`hadjchanges-api`, pas `api`, sinon collision sur le
reseau `web`) et chaque site ecrit son journal (`import journal`).

Apres avoir modifie `deploy/hadjchanges.caddy` : `scp` vers `/opt/proxy/sites/`,
puis `docker exec caddy caddy validate --config /etc/caddy/Caddyfile --adapter
caddyfile` avant `caddy reload` — une configuration invalide n'est alors pas
appliquee.
