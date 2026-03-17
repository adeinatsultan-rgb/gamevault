# 🎮 GameVault Pro v4

Gestionnaire de collection de jeux vidéo — application web mobile-first, zéro dépendance serveur.

![GameVault](https://img.shields.io/badge/version-4.0-00ffff?style=flat-square&labelColor=0d0620)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-00ff88?style=flat-square&labelColor=0d0620)

🔗 **Live** → https://adeinatsultan-rgb.github.io/gamevault/

---

## ✨ Fonctionnalités

- **Collection** — ajout, modification, suppression avec statut (possédé / en cours / terminé / souhaits)
- **Recherche mondiale** — 500 000+ jeux via [RAWG.io](https://rawg.io), autocomplétion + covers
- **Scanner code-barres** — caméra arrière iPhone/Android, EAN-13/UPC-A automatique
- **Plateformes** : PS5, PS4, Switch, Switch 2, Xbox Series
- **Tri & filtres** — par date, titre, année, note, plateforme
- **Import / Export** — JSON et CSV
- **PWA-ready** — installable sur l'écran d'accueil iPhone

---

## 📱 Scanner codes-barres

| Navigateur | Support |
|---|---|
| Safari iOS 17+ | ✅ Natif |
| Chrome Android | ✅ Natif |
| Chrome iOS | ✅ ZXing fallback |
| Safari iOS ≤16 | ⚠️ Ajout manuel |

---

## 🔑 Clé API RAWG (optionnel)

Sans clé, la recherche passe par un proxy CORS public.  
Pour un usage illimité : [rawg.io/apidocs](https://rawg.io/apidocs)  
Dans `index.html`, remplacer `const RAWG_KEY = ''` par ta clé.

---

## 📄 Licence MIT
