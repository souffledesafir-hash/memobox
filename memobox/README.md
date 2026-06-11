# ✦ MémoBox — Guide de déploiement

## Fichiers de la plateforme

| Fichier | Rôle |
|---|---|
| `index.html` | Site vitrine + formulaire de commande |
| `event.html` | Page invité (scan QR code → déposer vidéo/texte/photo) |
| `gallery.html` | Page destinataire (voir tous les messages) |
| `admin.html` | Dashboard admin (toi) |
| `style.css` | Design global |

---

## 🚀 Mise en ligne GRATUITE sur Vercel (15 minutes)

### Étape 1 — Créer un compte GitHub
1. Va sur https://github.com et crée un compte gratuit
2. Clique sur "New repository"
3. Nomme-le `memobox`
4. Mets-le en Public
5. Uploade tous les fichiers HTML et CSS

### Étape 2 — Déployer sur Vercel
1. Va sur https://vercel.com
2. Connecte-toi avec ton compte GitHub
3. Clique "Import Project" → sélectionne `memobox`
4. Clique "Deploy"
5. En 2 minutes ton site est en ligne sur : `memobox.vercel.app`

### Étape 3 — Ton propre domaine (optionnel)
- Achète `memobox.fr` sur OVH (~12€/an)
- Dans Vercel : Settings → Domains → ajoute `memobox.fr`

---

## 🔗 Comment fonctionne les liens

Chaque événement a un identifiant unique (slug) que tu crées dans l'admin.

**Exemple pour Yacine & Sarah :**
- Slug : `yacine-sarah`
- Lien invités (dans le QR code) : `memobox.fr/event.html?id=yacine-sarah`
- Lien destinataire (galerie) : `memobox.fr/gallery.html?id=yacine-sarah`
- Code secret galerie : `ys2025` (tu le choisis)

---

## 📱 Générer le QR code pour le sac

1. Va sur **me-qr.com** (gratuit)
2. Colle l'URL invités : `https://memobox.vercel.app/event.html?id=yacine-sarah`
3. Personnalise les couleurs (marine + or MémoBox)
4. Télécharge en PNG haute résolution
5. Imprime sur sticker ou directement sur le sac

---

## 🔐 Mots de passe par défaut

- **Admin dashboard** : `memobox2025` (à changer !)
- **Galerie démo** : `1234`
- **Galerie Yacine & Sarah** : `ys2025`

---

## 📦 Ajouter un nouvel événement

1. Connecte-toi sur `ton-site.fr/admin.html`
2. Clique "Nouvel événement"
3. Remplis le formulaire (nom, date, slug, code secret, email client)
4. Copie le lien invités → génère le QR code → imprime sur le sac
5. Envoie le lien galerie + code secret au destinataire par email

---

## 🔮 Évolutions futures (Année 2)

Pour activer le vrai stockage vidéo, il faudra :

1. Créer un compte Firebase (Google) — gratuit jusqu'à 10GB
2. Ajouter le fichier `firebase-config.js` fourni séparément
3. Les vidéos seront stockées dans Firebase Storage
4. Les données dans Firestore (base de données temps réel)

Coût Firebase : **0 €** jusqu'à ~1000 vidéos/mois, puis ~$25/mois.

---

## 💡 Tarifs recommandés

| Gamme | Prix vente | Coût estimé | Marge |
|---|---|---|---|
| Essentiel | 25 € | 10,50 € | 58% |
| Prestige | 38 € | 15 € | 61% |
| Émotion | 32 € | 11 € | 66% |
| Pack famille (x5) | 110 € | 40,50 € | 63% |

---

*MémoBox © 2025 — Créé avec ✦ par Claude pour Nissrine*
