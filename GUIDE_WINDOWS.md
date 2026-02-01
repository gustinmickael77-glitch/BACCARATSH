# Guide d'Installation - Baccarat Strategy Helper (Windows)

## 📋 Prérequis

Avant de commencer, installez ces outils sur votre PC Windows :

### 1. Node.js + pnpm
- Téléchargez Node.js depuis : https://nodejs.org/ (version LTS)
- Installez-le normalement
- Ouvrez PowerShell ou CMD et vérifiez :
  ```
  node --version
  npm --version
  ```

### 2. Rust (pour Tauri)
- Téléchargez depuis : https://rustup.rs/
- Lancez le fichier `.exe` téléchargé
- Appuyez sur `1` et `Entrée` pour l'installation par défaut
- Fermez et rouvrez PowerShell/CMD
- Vérifiez :
  ```
  rustc --version
  cargo --version
  ```

### 3. Visual Studio Build Tools (optionnel mais recommandé)
- Si vous avez des erreurs de compilation, installez :
  https://visualstudio.microsoft.com/visual-cpp-build-tools/

---

## 🚀 Générer l'Installateur .msi

### Étape 1 : Téléchargez le projet
- Téléchargez le dossier `baccarat-helper` complet

### Étape 2 : Ouvrez PowerShell dans le dossier
- Clic droit dans le dossier → "Ouvrir PowerShell ici"
- Ou : `cd C:\chemin\vers\baccarat-helper`

### Étape 3 : Installez les dépendances
```powershell
pnpm install
```

### Étape 4 : Générez l'installateur
```powershell
pnpm tauri-build
```

⏳ **Cela prendra 5-10 minutes** la première fois (compilation Rust)

### Étape 5 : Trouvez l'installateur
Une fois terminé, l'installateur `.msi` se trouve ici :
```
baccarat-helper\src-tauri\target\release\bundle\msi\
```

Cherchez le fichier : `Baccarat Strategy Helper_0.1.0_x64_en-US.msi`

---

## 💾 Installer l'Application

1. Double-cliquez sur le fichier `.msi`
2. Suivez l'assistant d'installation
3. L'application s'installe dans `C:\Program Files\`
4. Un raccourci apparaît sur le Bureau et dans le Menu Démarrer

---

## 🎯 Utiliser l'Application

- Lancez l'application depuis le Bureau ou le Menu Démarrer
- L'interface est identique à la version web
- Toutes les fonctionnalités fonctionnent normalement

---

## ❓ Dépannage

### Erreur "Rust not found"
- Réinstallez Rust depuis https://rustup.rs/
- Fermez et rouvrez PowerShell après l'installation

### Erreur "pnpm not found"
- Installez pnpm globalement :
  ```powershell
  npm install -g pnpm
  ```

### La compilation prend très longtemps
- C'est normal la première fois (compilation Rust)
- Les fois suivantes seront plus rapides

### L'installateur ne se génère pas
- Vérifiez que vous avez Rust et Visual C++ Build Tools installés
- Relancez la commande `pnpm tauri-build`

---

## 📦 Distribuer l'Application

Une fois l'installateur `.msi` généré :

1. **Partagez le fichier `.msi`** avec vos clients
2. Ils le téléchargent et double-cliquent dessus
3. L'application s'installe automatiquement
4. Aucune configuration supplémentaire n'est nécessaire

---

## 🔒 Prochaines Étapes (Clé de Licence)

Pour ajouter une clé de licence plus tard :
- Contactez le développeur
- Une version sécurisée sera créée avec authentification

---

**Questions ?** Consultez la documentation Tauri : https://tauri.app/
