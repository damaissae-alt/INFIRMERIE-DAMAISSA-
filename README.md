# 📱 MediCare — Guide d'installation PWA

## Fichiers à déployer ensemble

Mettez ces 5 fichiers dans le **même dossier** sur votre serveur ou hébergeur :

```
📁 medicare/
├── infirmerie.html     ← Application principale
├── manifest.json       ← Configuration PWA
├── service-worker.js   ← Cache & mode hors ligne
├── icon-192.png        ← Icône app (petite)
└── icon-512.png        ← Icône app (grande)
```

---

## ☁️ Option 1 — Netlify (le plus simple, gratuit)

1. Aller sur **https://app.netlify.com**
2. Créer un compte gratuit
3. Glisser-déposer le dossier `medicare/` dans la zone prévue
4. Netlify génère une URL du type `https://medicare-xxxx.netlify.app`
5. Partagez cette URL à vos agents et patients ✅

---

## ☁️ Option 2 — GitHub Pages (gratuit)

1. Créer un compte sur **https://github.com**
2. Nouveau dépôt → nommer le `medicare`
3. Uploader les 5 fichiers
4. Paramètres → Pages → Source : `main` → `/root`
5. URL générée : `https://votrecompte.github.io/medicare`

---

## 📲 Comment les utilisateurs installent l'app

### Sur Android (Chrome) :
> Une bannière apparaît automatiquement en bas de l'écran  
> → Appuyer sur **"Installer"**  
> L'icône MediCare apparaît sur l'écran d'accueil 🎉

### Sur iPhone / iPad (Safari) :
> 1. Ouvrir l'URL dans **Safari** (pas Chrome)  
> 2. Appuyer sur le bouton **Partager** (carré avec flèche)  
> 3. Défiler → **"Sur l'écran d'accueil"**  
> 4. Confirmer → L'icône MediCare apparaît ✅

---

## ✅ L'application fonctionne aussi :
- **Hors ligne** (après la première visite, grâce au Service Worker)
- **Sans App Store** (pas besoin d'Apple ou Google)
- **Sur tous les appareils** : téléphone, tablette, ordinateur

---

*Généré par MediCare PWA Builder*
