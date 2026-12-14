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

1. Créez un compte sur https://supabase.com puis un nouveau projet.
2. Allez dans **SQL Editor → New query**.
3. Collez tout le contenu de `supabase/schema.sql` puis **Run**.
4. Vos tables (produits, commandes, clients, agences, paiements…) sont créées.

> Pour l'instant, la version `index.html` fonctionne **sans** Supabase (commandes envoyées par WhatsApp). Supabase servira quand vous voudrez automatiser les commandes.

## Option C — Application complète (Next.js, avec admin et PDF)

Si vous voulez l'espace administrateur, les factures PDF et la base PostgreSQL :

1. Poussez tout le projet sur GitHub.
2. Sur **Netlify** (ou Vercel) : *Add new site → Import from Git*.
3. Définissez les variables d'environnement : `DATABASE_URL` et `SESSION_SECRET`.
4. Déployez. Le fichier `netlify.toml` configure tout automatiquement.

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
8. **Base de données** : les règles **Row Level Security** sont dans le fichier **`supabase/securite-rls.sql`**. Si vos tables existent déjà dans Supabase, collez **uniquement ce fichier** dans SQL Editor → New query → Run. Résultat attendu : 11 lignes avec `protection_active = true`. Le public peut seulement lire le catalogue ; il ne peut rien modifier et ne voit ni les clients ni les commandes. La clé `service_role` et l'adresse `DATABASE_URL` ne doivent **jamais** être mises dans le code du site.

**Logo** : modifiable à tout moment — dans l'application (`/admin` → Paramètres) ou dans la version statique (Espace propriétaire → « 🖼️ Logo du site »).

## Après la mise en ligne

- Testez sur votre téléphone : boutique → panier → « Commander via WhatsApp ».
- Partagez le lien du site sur TikTok, Facebook et Instagram.
- Pour changer un prix ou une photo : dites-le nous, nous mettons à jour `index.html` (ou utilisez l'admin de l'Option C).
