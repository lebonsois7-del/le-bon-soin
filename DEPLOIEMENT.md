# Déploiement Le Bon Soin — Guide simple

Vous n'avez rien à coder. Suivez ces étapes dans l'ordre.

## Ce que vous avez dans ce projet

| Fichier | Rôle |
|---|---|
| `index.html` | **Le site statique** (accueil, services, boutique, panier, WhatsApp, chatbot, légal). C'est CE fichier que vous mettez sur GitHub. |
| `logo.png` | Le logo officiel (à mettre dans GitHub **à côté** de `index.html`). |
| `supabase/schema.sql` | Les tables à créer dans Supabase (pour plus tard, si vous voulez une base de données en ligne). |
| `src/` (Next.js) | L'application complète avec base PostgreSQL, admin, PDF. Pour un déploiement serveur (Netlify/Vercel/VPS) — voir plus bas. |

---

## Option A — GitHub Pages (recommandé, gratuit, 5 minutes)

1. Créez un compte sur https://github.com puis un nouveau dépôt (ex. `lebonsoin`).
2. Déposez **deux fichiers** dans le dépôt : `index.html` et `logo.png` (à la racine).
3. Allez dans **Settings → Pages**.
4. Dans « Build and deployment », choisissez **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
5. Attendez 1–2 minutes : votre site sera en ligne sur `https://VOTRE-NOM.github.io/lebonsoin/`.

C'est tout. Le site fonctionne : boutique, panier, commandes via WhatsApp, chatbot, mode sombre, pages légales.

## Option B — Supabase (base de données en ligne, pour plus tard)

Supabase n'héberge pas de site web : c'est une **base de données**. Vous en aurez besoin si un jour vous voulez que les commandes et les produits soient sauvegardés en ligne automatiquement.

1. Créez un compte sur https://supabase.com puis un **nouveau projet vide**. Le fichier est prévu pour une base vide : ne le collez pas dans un projet qui contient déjà d'autres tables.
2. Allez dans **SQL Editor → New query**.
3. Collez tout le contenu de `supabase/schema.sql` puis **Run**.
4. Résultat attendu : une ligne `Installation réussie | 27 produits | 10 services | 8 catégories | 12 tables protégées`. Les règles de sécurité (point 8) sont déjà incluses : un seul fichier suffit.

**Si vous voyez « ARRÊT — RIEN N'A ÉTÉ MODIFIÉ »** : le projet contient déjà des tables du même nom créées par autre chose (le message les liste). Rien n'a été touché. Utilisez un nouveau projet vide, ou envoyez une capture du message.

**Si vous voyez `invalid input syntax for type json`** : vous avez collé une ancienne version du fichier dans un projet qui contient déjà une table `settings`. Reprenez la dernière version de `supabase/schema.sql`.

> Pour l'instant, la version `index.html` fonctionne **sans** Supabase (commandes envoyées par WhatsApp). Supabase servira quand vous voudrez automatiser les commandes.

## Option C — Application complète (Next.js, avec admin et PDF)

Si vous voulez l'espace administrateur, les factures PDF et la base PostgreSQL :

1. Poussez tout le projet sur GitHub.
2. Sur **Netlify** (ou Vercel) : *Add new site → Import from Git*.
3. Définissez les variables d'environnement : `DATABASE_URL` et `SESSION_SECRET`.
4. Déployez. Le fichier `netlify.toml` configure tout automatiquement.

### Déploiement Netlify : ce qui est vérifié

Le projet a été testé avec l'outil officiel Netlify CLI :

- **Compilation** (`netlify build --offline") : réussit, avec ou sans `DATABASE_URL`.
- **Démarrage** (`netlify dev") : le site répond correctement avec une base configurée.
- **Sans base configurée** : le site démarre et affiche un message clair au lieu de planter (erreur 500).

Pour que le site fonctionne complètement sur Netlify :

1. Créez votre base Supabase (voir « Option B » : collez `supabase/schema.sql`).
2. Dans Netlify : **Site settings → Environment variables**, ajoutez :
   - `DATABASE_URL` : l'adresse de connexion Supabase (bouton « Connect » → « Transaction pooler », remplacez `[YOUR-DATABASE-PASSWORD]`).
   - `SESSION_SECRET` : une longue suite de caractères au hasard (au moins 16).
   - `NODE_ENV` : `production`.
3. Redéployez. Le fichier `netlify.toml` contient déjà la bonne configuration.

### Brancher le site sur Supabase

Le site se connecte à sa base par une seule variable, `DATABASE_URL`. Pour utiliser Supabase :

1. Installez la base dans un projet Supabase vide (voir « Option B » : coller `supabase/schema.sql`).
2. Dans Supabase, touchez **Connect** en haut du projet, puis choisissez **Transaction pooler** si le site est hébergé sur Netlify ou Vercel (ou **Session pooler** pour un serveur classique). Copiez l'adresse et remplacez `[YOUR-DATABASE-PASSWORD]` par le mot de passe de votre base.
3. Chez l'hébergeur du site, mettez cette adresse dans la variable `DATABASE_URL`, et une longue suite de caractères au hasard (au moins 16) dans `SESSION_SECRET` : c'est la clé qui signe les connexions. Si elle est vide, le site en dérive une de l'adresse de la base plutôt que d'utiliser une valeur connue ; la définir vous-même reste préférable.
4. Redéployez. La connexion est chiffrée automatiquement quand l'adresse est celle de Supabase.

Pour aller plus loin (facultatif) : téléchargez le certificat racine dans Supabase (réglages de la base) et collez son contenu dans la variable `DATABASE_CA_CERT`. Le site vérifie alors aussi qu'il parle bien au serveur de Supabase.

Ce branchement a été testé sur une base locale chiffrée de la même façon, pas encore sur un vrai projet Supabase.

### Ouvrir le tableau de bord administrateur

- Il n'y a **aucun lien « Admin »** dans le menu ni en bas de page.
- Première façon d'entrer : ouvrez la page **« Mon compte »**, connectez-vous avec le compte administrateur, puis touchez le bouton **« Tableau de bord Administrateur »**. Ce bouton n'existe pas pour les clients.
- Deuxième façon : tapez l'adresse `https://votre-site/admin`. Sans connexion, vous êtes renvoyé(e) vers la connexion de « Mon compte », puis ramené(e) au tableau de bord.
- Première connexion : identifiant `admin@lebonsoin.td`, mot de passe `admin123` (accès de départ, connus de tous).
- Un compte créé avec l'onglet « Inscription » est toujours un compte **client** : il n'ouvre pas le tableau de bord. Pour utiliser votre propre adresse comme identifiant administrateur, connectez-vous d'abord avec les accès de départ, puis passez par « Mes accès » (voir ci-dessous).
- La connexion fonctionne aussi quand le navigateur ne peut pas enregistrer de cookie (site affiché dans une fenêtre intégrée à une autre page, comme un aperçu) : le site utilise alors un jeton de secours, valable 24 heures. Le message « Connexion réussie » ne s'affiche que si la connexion tient réellement.
- Tout de suite après : bouton **« 🔑 Mes accès »** en haut du tableau de bord → choisissez votre identifiant et votre mot de passe. Les accès de départ cessent alors de fonctionner, et les appareils encore connectés avec l'ancien mot de passe sont déconnectés.
- Si vous oubliez votre mot de passe, il n'y a pas de récupération automatique par e-mail : il faut le réinitialiser dans la base de données.

Dans le tableau de bord :

- **Produits (Boutique)** : ajouter un produit (nom, catégorie, prix en FCFA, stock, description, photo envoyée depuis l'appareil ou lien), puis dans la liste : « Modifier », « Mettre en rupture » / « Rendre disponible », « Supprimer ». Un produit mis en rupture reste visible dans la boutique mais ne peut plus être commandé ; sa quantité en stock est conservée.
- **Services & Tarifs** : ajouter une prestation, modifier son prix, la supprimer.
- **Commandes** : voir les commandes et changer leur statut ; la page « Suivi de commande » du client suit automatiquement.

### Vérification des adresses e-mail à la création d'un compte

Le site sait demander à chaque nouveau client de confirmer son adresse (lien reçu par e-mail) avant que son compte fonctionne. Cette vérification est **inactive tant qu'aucun service d'envoi d'e-mails n'est branché** : un site ne peut pas envoyer d'e-mails tout seul. L'état est affiché dans l'administration → « Paramètres du site ».

Pour l'activer, avec le service Brevo (offre gratuite : 300 e-mails par jour, sans carte bancaire, d'après la documentation de Brevo) :

1. Créez un compte sur https://www.brevo.com.
2. Dans Brevo, enregistrez et vérifiez votre adresse d'expéditeur (Paramètres → Expéditeurs).
3. Dans Brevo : Paramètres → SMTP & API → Clés API → « Générer une nouvelle clé API ». Copiez la clé (elle commence par `xkeysib-`). Ne la partagez avec personne et ne la mettez jamais dans le code du site.
4. Chez l'hébergeur du site, ajoutez ces trois variables d'environnement :
   - `BREVO_API_KEY` : la clé copiée ;
   - `EMAIL_FROM` : votre adresse d'expéditeur vérifiée dans Brevo ;
   - `SITE_URL` : l'adresse publique du site, par exemple `https://lebonsoin.td`.
5. Redéployez le site. Dans l'administration → « Paramètres du site », l'encadré doit indiquer « Vérification des adresses e-mail : active ». S'il manque un réglage, son nom y est affiché.

Une fois active :

- un nouveau compte ne fonctionne qu'après avoir ouvert le lien reçu (valable 24 heures, utilisable une seule fois) ;
- les comptes créés avant l'activation devront confirmer leur adresse à leur prochaine connexion (bouton « Renvoyer l'e-mail de confirmation ») ;
- le compte administrateur n'est pas concerné.

À savoir : si l'expéditeur est une adresse gratuite (gmail.com, yahoo.com…), Brevo la remplace par une adresse à lui dans les messages envoyés, et les e-mails arrivent plus souvent en courrier indésirable. Une adresse sur votre propre nom de domaine donne de meilleurs résultats. Avec l'offre gratuite, les messages portent la mention « Sent with Brevo ».

### Photos téléversées (produits, logo, bannière)

Les photos envoyées depuis le tableau de bord sont enregistrées **dans la base de données**. Elles suivent donc la base partout, y compris avec Supabase et un hébergement comme Netlify : rien n'est écrit sur le disque du serveur. Chaque photo est limitée à 5 Mo ; préférez des photos légères, car la place dans la base n'est pas illimitée. On peut aussi indiquer simplement l'adresse (lien) d'une image.

---

## Espace propriétaire (ajouter ses produits soi-même)

Dans la version `index.html`, le propriétaire peut ajouter ses produits (crèmes, savons, autres) sans coder :

1. En bas de page, cliquez sur **« 🔐 Espace propriétaire »**.
2. Entrez le code propriétaire : **`lbs2026`** (à changer dans le fichier `index.html`, ligne `OWNER_PIN`).
3. Remplissez le formulaire : nom, catégorie (Crèmes, Savons, Produits naturels, Soins du corps, Soins du visage, Cheveux, Autres), prix en FCFA, stock, photo (fichier ou URL).
4. Cliquez **« 💾 Enregistrer le produit »** : il apparaît **immédiatement** dans la boutique, avec le bouton « Ajouter au panier ».
5. Vous pouvez **modifier** ou **supprimer** chaque produit depuis la liste, **exporter** une sauvegarde JSON, puis **verrouiller** l'espace.

⚠️ Les produits ajoutés sont enregistrés **sur l'appareil du propriétaire** (navigateur). Pour les retrouver sur un autre téléphone/ordinateur, utilisez « Exporter mes produits » et réimportez-les — ou utilisez l'application complète (Option C) avec l'espace administrateur.

## Sécurité (points 1 à 8 de l'audit)

1. **Authentification serveur** : l'application Next.js (`/admin`) utilise déjà une authentification côté serveur (session httpOnly, mot de passe haché). Pour la version statique, le code propriétaire est un verrou local — pour une vraie sécurité serveur, utilisez l'application complète ou **Supabase Auth / Netlify Identity**.
2. **Accès masqué** : le lien public « Espace propriétaire » a été **retiré** du pied de page. L'espace ne s'ouvre que via l'adresse directe `…/index.html#proprietaire`.
3. **En-têtes de sécurité** : le fichier `public/_headers` (CSP, X-Frame-Options, anti-MIME-sniffing) est actif sur Netlify.
4. **Nettoyage des formulaires** : les champs « Écrivez-nous » et « Remboursement » sont nettoyés automatiquement (caractères spéciaux retirés) avant l'envoi WhatsApp, et côté serveur dans l'application.
5. **Anti-spam** : champ invisible (honeypot) sur les formulaires — les robots sont bloqués silencieusement.
6. **Nom de domaine** : achetez `lebonsoin.td` (ou `.com`) chez un registrar, puis dans Netlify → Domain management → Add domain. Remplacez l'adresse temporaire pour éviter le phishing.
7. **Double authentification (2FA)** : activez-la sur **WhatsApp Business** (Paramètres → Compte → Vérification en deux étapes, PIN à 6 chiffres), **Netlify** et **GitHub** (Settings → Security → 2FA).
8. **Base de données** : les règles **Row Level Security** sont **déjà incluses dans `supabase/schema.sql`** (section 9). Dans un projet Supabase vide, ce seul fichier suffit. Le fichier `supabase/securite-rls.sql` sert uniquement à réappliquer ces règles sur une base déjà installée avec `schema.sql` ; il refuse de s'appliquer à d'autres tables. Le public peut seulement lire le catalogue ; il ne peut rien modifier et ne voit ni les clients ni les commandes. La clé `service_role` et l'adresse `DATABASE_URL` ne doivent **jamais** être mises dans le code du site.

**Logo** : modifiable à tout moment — dans l'application (`/admin` → Paramètres) ou dans la version statique (Espace propriétaire → « 🖼️ Logo du site »).

## Après la mise en ligne

- Testez sur votre téléphone : boutique → panier → « Commander via WhatsApp ».
- Partagez le lien du site sur TikTok, Facebook et Instagram.
- Pour changer un prix ou une photo : dites-le nous, nous mettons à jour `index.html` (ou utilisez l'admin de l'Option C).
