# Oumar Ba — Portfolio Website

Site portfolio personnel bilingue (FR/EN) — Service Designer & HCD Consultant.

## 🚀 Déploiement sur Vercel

### Option 1 — Via l'interface Vercel (recommandé)

1. Créez un compte sur [vercel.com](https://vercel.com) (gratuit)
2. Allez sur [vercel.com/new](https://vercel.com/new)
3. Choisissez **"Import Project"** → **"Deploy without Git"** (glisser-déposer)
4. Glissez le dossier `oumar-ba-site/` sur la zone de dépôt
5. Cliquez **Deploy**
6. Votre site sera en ligne en ~30 secondes sur une URL du type `oumar-ba-xxxx.vercel.app`

### Option 2 — Via Vercel CLI

```bash
# Installer Vercel CLI
npm install -g vercel

# Dans le dossier du projet
cd oumar-ba-site
vercel

# Suivre les instructions (connexion, nom du projet)
# Pour le domaine personnalisé :
vercel --prod
```

### Option 3 — Via GitHub + Vercel (auto-deploy)

1. Créez un repo GitHub et uploadez les fichiers
2. Connectez le repo à Vercel
3. Chaque push = déploiement automatique

## 🌐 Domaine personnalisé

Dans le dashboard Vercel → Settings → Domains, ajoutez votre domaine.
Ex: `oumarba.com` ou `codesigncenter.com`

## 📁 Fichiers

- `index.html` — Site complet (bilingue FR/EN)
- `Oumar_Ba_CV_2025.pdf` — CV 3 pages
- `vercel.json` — Configuration Vercel

## 🔄 Mise à jour

Pour mettre à jour le site, re-déployez via Vercel CLI ou glissez-déposez à nouveau.
