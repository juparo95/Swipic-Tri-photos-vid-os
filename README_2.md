# 📸 Swipic

**Trie tes photos et vidéos comme sur Tinder.** Glisse à gauche pour supprimer, à droite pour garder, et libère de la place sur ton téléphone Android en quelques minutes.

---

## ✨ Fonctionnalités

### Le tri
- 👈 **Glisser à gauche** (ou bouton ✕) : le média est supprimé du téléphone
- 👉 **Glisser à droite** (ou bouton ♥) : le média reste dans la mémoire du téléphone et n'est plus proposé
- ↶ **Annuler** : récupère le dernier média trié (en mode corbeille)
- Deux onglets : **📷 Photos** et **🎬 Vidéos**

### Les photos
- 🔍 **Zoom** : pince avec deux doigts, ou tape 2 fois
- 🖼️ **Pleine qualité** : les photos s'affichent dans leur résolution d'origine

### Les vidéos
- ▶️ La lecture démarre **seulement quand tu appuies sur Play**
- ⏱️ **Barre de progression** pour avancer ou reculer
- ⏪ **Tape 2 fois à gauche** : recule de 5 secondes
- ⏩ **Tape 2 fois à droite** : avance de 5 secondes
- 🔊 / 🔇 **Son activable ou désactivable**, ton choix est retenu

### La récompense
- 🎆 **Feu d'artifice** à chaque Go libéré (1 Go, 2 Go, 3 Go…)
- 📊 Compteur des médias restants et de l'espace libéré au total

---

## ⚙️ Réglages

| Réglage | Effet |
|---|---|
| 🗑 Mode de suppression | **Corbeille** : récupérable pendant 30 jours, le bouton Annuler fonctionne (par défaut). **Définitive** : la place est libérée tout de suite, sans retour possible |
| 🔊 Son des vidéos | Active ou coupe le son |
| ↕ Ordre | Les plus récentes ou les plus anciennes d'abord |
| ↺ Revoir les médias gardés | Fait réapparaître les médias déjà gardés |
| ⚡ Suppression sans confirmation | Autorise « Gestion des médias » pour ne plus devoir confirmer chaque suppression |
| 🎆 Voir le feu d'artifice | Pour le plaisir 😄 |

---

## 📲 Installation

1. Ouvre l'onglet **Releases** de ce dépôt
2. Télécharge **Swipic.apk** dans la dernière version
3. Ouvre le fichier et autorise l'installation depuis cette source
4. Lance l'appli et choisis **« Tout autoriser »** pour l'accès aux photos et vidéos

> 💡 Conseil : active **⚡ Gestion des médias** depuis le bandeau de l'appli. Sans ça, Android demande une confirmation à chaque suppression.

---

## 🔄 Mettre à jour l'appli

L'appli entière est contenue dans un seul fichier : `.github/workflows/build.yml`.

1. Remplace ce fichier par la nouvelle version (**Add file → Upload files** dans le dossier `.github/workflows`)
2. GitHub fabrique automatiquement l'APK (onglet **Actions**, environ 5 minutes)
3. Télécharge le nouveau **Swipic.apk** dans **Releases** et installe-le par-dessus l'ancien. Le fichier **Swipic-PlayStore.aab** sert à la Google Play Console

---

## 📋 Configuration requise

- Android **11 ou plus récent**
- Accès aux photos et vidéos

---

## 🔒 Confidentialité

Swipic fonctionne **100 % sur ton téléphone**. Aucune photo, aucune vidéo et aucune donnée n'est envoyée sur Internet.

---

## 📝 Versions

| Version | Nouveautés |
|---|---|
| **1.2** | Nouveau nom Swipic, compatible Android 16, fichier .aab pour le Play Store |
| **1.1** | Zoom sur les photos, pleine qualité, barre de progression vidéo, double-tap ±5 s, réglage du son, feu d'artifice à chaque Go libéré, nouveau logo |
| **1.0** | Première version : tri façon Tinder des photos et vidéos, corbeille, annulation |

---

Créé par **Jeffrey Nicitra** 🇧🇪
