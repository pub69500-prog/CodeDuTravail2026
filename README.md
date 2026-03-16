# ⚖️ TravailLex 2026 — Assistant Juridique Code du Travail

Interface web complète pour consulter le Code du travail français 2026 avec un assistant IA connecté en temps réel à la jurisprudence et aux textes officiels.

![Node.js](https://img.shields.io/badge/Node.js-18+-green) ![License](https://img.shields.io/badge/license-MIT-blue)

## ✨ Fonctionnalités

- **📋 Articles** — Arborescence du Code du travail (17 articles clés), analyse IA live à chaque clic + lien direct Légifrance
- **⚖️ Jurisprudences** — 5 arrêts récents pré-chargés (Cass. soc. 2025-2026) + actualisation en temps réel via IA
- **📊 Chiffres clés** — SMIC, cotisations, plafonds 2026 avec vérification live
- **🤖 Assistant IA** — Chat juridique avec mémoire conversationnelle et web search activé
- **⛶ Plein écran** — Bouton dédié + touche F11
- **⬛ Vue double** — Panneau IA + lien Légifrance côte à côte, redimensionnable

## 🚀 Installation rapide

### Prérequis
- [Node.js](https://nodejs.org/) version 18 ou supérieure
- Une clé API Anthropic (obtenir sur [console.anthropic.com](https://console.anthropic.com/))

### 1. Cloner le dépôt

```bash
git clone https://github.com/VOTRE-USERNAME/travaillex-2026.git
cd travaillex-2026
```

### 2. Installer les dépendances

```bash
npm install
```

### 3. Configurer la clé API

```bash
cp .env.example .env
```

Éditez le fichier `.env` et remplacez `sk-ant-api03-VOTRE_CLE_ICI` par votre vraie clé :

```
ANTHROPIC_API_KEY=sk-ant-api03-xxxxxxxxxxxxxxxxxxxx
```

### 4. Lancer le serveur

```bash
npm start
```

Ouvrez votre navigateur sur **http://localhost:3000**

Appuyez sur **F11** ou le bouton **⛶** pour le plein écran.

---

## 📁 Structure du projet

```
travaillex-2026/
├── server.js          # Serveur Express + proxy API Anthropic
├── package.json       # Dépendances Node.js
├── .env.example       # Template variables d'environnement
├── .env               # ⚠️ NE PAS COMMITTER — votre clé API
├── .gitignore         # Exclut .env et node_modules
└── public/
    └── index.html     # Application complète (HTML/CSS/JS)
```

## ⚙️ Variables d'environnement

| Variable | Description | Défaut |
|---|---|---|
| `ANTHROPIC_API_KEY` | Votre clé API Anthropic (**obligatoire**) | — |
| `PORT` | Port du serveur local | `3000` |

## 🔒 Sécurité

> **⚠️ IMPORTANT** : Ne commitez **jamais** votre fichier `.env` sur GitHub. Le `.gitignore` l'exclut automatiquement, mais vérifiez toujours avant de pousser.

La clé API Anthropic est utilisée uniquement côté serveur (Node.js). Elle n'est jamais exposée dans le code HTML envoyé au navigateur.

## 🛠️ Développement

Pour le rechargement automatique lors des modifications :

```bash
npm run dev
```

## 📋 Sources juridiques utilisées

L'assistant IA interroge en temps réel :
- [Légifrance](https://legifrance.gouv.fr) — Textes officiels du Code du travail
- [Cour de cassation](https://www.courdecassation.fr) — Jurisprudences
- [Ministère du Travail](https://travail-emploi.gouv.fr) — Actualités et chiffres
- [BOSS](https://boss.gouv.fr) — Cotisations sociales

## 📄 Avertissement légal

Cet outil est fourni **à titre informatif uniquement**. Il ne constitue pas un avis juridique. Pour toute question, consultez un juriste qualifié ou le texte consolidé officiel sur [Légifrance](https://legifrance.gouv.fr).

## 📝 Licence

MIT
