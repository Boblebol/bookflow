<div align="center">

# 📚 BookFlow Studio

**Bibliographic CLI to audit, standardize naming, and enrich metadata across ePub & PDF libraries.**

*Dublin Core & Calibre OPF · Scene release parser · Open Library SQLite cache · Safe `--dry-run` by default.*

<br />

[![CI](https://github.com/Boblebol/bookflow/actions/workflows/ci.yml/badge.svg)](https://github.com/Boblebol/bookflow/actions/workflows/ci.yml)
[![Branch Guard](https://github.com/Boblebol/bookflow/actions/workflows/branch-guard.yml/badge.svg)](https://github.com/Boblebol/bookflow/actions/workflows/branch-guard.yml)
[![Release](https://img.shields.io/github/v/release/Boblebol/bookflow?style=flat-square&color=f59e0b)](https://github.com/Boblebol/bookflow/releases)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776ab?style=flat-square)](#quickstart-under-30-seconds)
[![CLI: Typer & Rich](https://img.shields.io/badge/CLI-Typer_%26_Rich-0ea5e9?style=flat-square)](#commands)
[![License: MIT](https://img.shields.io/badge/license-MIT-6366f1?style=flat-square)](./LICENSE)

<br />

**[✨ Pourquoi BookFlow ?](#-pourquoi-bookflow-)** · **[🏷️ Nommage](#-convention-de-nommage)** · **[⚡ Démarrage 30s](#-démarrage-rapide-en-30-secondes)** · **[🛠️ Commandes](#-commandes)** · **[🏗️ Architecture](#-architecture)**

</div>

---

## ✨ Pourquoi BookFlow ?

Dans les bibliothèques d'e-books volumineuses (packs de 6 000+ ePubs, archives de romans), les fichiers souffrent de noms de releases scene illisibles (`Bernard.Minier.2020.Le.Commandant.Servaz.T6.La.Vallee.FRENCH.Epub-NoGRP.epub`), de métadonnées Dublin Core corrompues et d'absence d'indexation des séries pour liseuses (Kobo, Kindle, Apple Books). **BookFlow Studio** nettoie, enrichit et classe tout en un pipeline sécurisé.

| Pilier | Ce que vous obtenez |
| :--- | :--- |
| **🔍 Double Extraction** | Combine les métadonnées internes (Dublin Core, Calibre OPF, EPUB3, PDF) et un parseur heuristique de noms de releases scene (tomes `T1`/`T01`/`Tome 6`, années, groupes). |
| **🏛️ Enrichissement Open Library** | Interroge l'API Open Library (Search & Works) avec cache SQLite local et tolérance aux pannes réseau. |
| **🏷️ Nommage Propre & Liseuses** | Génère des noms lisibles préservant accents et apostrophes, et réécrit atomiquement les métadonnées internes (`--write-metadata`). |
| **🛡️ Sécurité `--dry-run`** | Mode simulation Rich par défaut — aucun fichier n'est déplacé ou modifié sans `--execute`. |

---

## 🏷️ Convention de Nommage

BookFlow applique par défaut le style `standard` (recommandé pour Finder, Kobo, Kindle et Calibre) :

| Type | Format | Exemples |
| :--- | :--- | :--- |
| **Avec Série & Tome** | `Prénom Nom - Série T01 - Titre.epub` | `Bernard Minier - Le Commandant Servaz T06 - La Vallée.epub`<br/>`Isaac Asimov - Fondation T01 - Fondation.epub` |
| **One-shot** | `Prénom Nom - Titre.epub` | `Alain Damasio - La Horde du Contrevent.epub`<br/>`Bruce Benamran - L'Ultime Expérience.epub` |
| **Styles alternatifs** | `--naming-style bracket` · `posix` | `Prénom Nom - [Série 01] - Titre.epub` · `Nom_Série_01_Titre.epub` |

---

## ⚡ Démarrage Rapide (en 30 Secondes)

**Prérequis :** Python `3.11+` et [`uv`](https://docs.astral.sh/uv/) (recommandé).

```bash
# 1. Cloner et installer le CLI globalement via uv tool
git clone https://github.com/Boblebol/bookflow.git
cd bookflow
uv tool install --editable .

# 2. Auditer une bibliothèque
bookflow scan "/Volumes/WD_BLACK/Media/books"

# 3. Lancer la suite de tests
uv run pytest -v
```

---

## 🛠️ Commandes

| Commande | Usage |
| :--- | :--- |
| `bookflow scan <DIR>` | Audite un répertoire, liste les formats, séries et métadonnées manquantes |
| `bookflow inspect <FILE>` | Extrait les métadonnées internes, simule Open Library et affiche le nom calculé |
| `bookflow organize <DIR>` | Simule (`--dry-run`) ou exécute (`--execute`) le classement et l'écriture de métadonnées |
| `bookflow lookup <TITLE>` | Interroge directement l'API Open Library (`--author "..."`) |

```bash
# Simulation sécurisée (aucune modification)
bookflow organize "/Volumes/WD_BLACK/Media/books/Sans soleil 2T"

# Rangement physique + réécriture atomique des métadonnées internes
bookflow organize "/source/books" --target "/clean/books" --execute

# Options clés : --mode copy|move · --structure hierarchical|flat · --no-enrich · --no-write-metadata
```

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A["📁 Fichier Source (EPUB / PDF)"] --> B["🔍 Phase 1 : Extraction Interne<br/>(Dublin Core, Calibre OPF, EPUB3)"]
    A --> C["🧩 Phase 2 : Parseur Heuristique<br/>(Tags scene, T1/Tome, Année)"]
    B --> D["⚖️ Fusion & Arbitrage Métadonnées"]
    C --> D
    D --> E{"🌐 Métadonnées Complètes ?"}
    E -- "Non / --enrich" --> F["🏛️ API Open Library<br/>(Search & Works, Cache SQLite)"]
    E -- "Oui" --> G["✨ Normalisation Stricte"]
    F --> G
    G --> H["🏷️ Prénom Nom - Série T01 - Titre.epub"]
    H --> I{"🛡️ Mode d'Exécution"}
    I -- "--dry-run" --> J["📋 Rapport Prévisualisation Rich"]
    I -- "--execute" --> K["🚀 Déplacement / Copie<br/>+ Écriture Métadonnées"]
```

---

## 📖 Documentation

- **[`CHANGELOG.md`](./CHANGELOG.md)** — Historique complet des versions (Keep a Changelog / SemVer).
- **[`CONTRIBUTING.md`](./CONTRIBUTING.md)** — Guide de contribution et conventions de commits.
- **[`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md)** — Charte de la communauté.

---

## 🏆 Contributors

<!-- CONTRIBDEX:START -->
<p align="center">
  <a href="https://github.com/Boblebol"><img src="./.contribdex/chibi/boblebol.svg" width="84" alt="Boblebol (PRISM · 114 pts)" /></a>
</p>
<p align="center"><sub><a href="https://github.com/Boblebol">@Boblebol</a></sub></p>
<!-- CONTRIBDEX:END -->

---

## ⚖️ Licence & Crédits

- **Licence :** Distribué sous licence [**MIT**](./LICENSE).
- **Auteur :** Développé par [Alexandre Enouf (`@Boblebol`)](https://github.com/Boblebol) · [Portfolio](https://alexandre-enouf.fr).
