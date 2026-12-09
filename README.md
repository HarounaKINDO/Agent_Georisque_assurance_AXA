# Agent IA géorisque inondation

**Projet d'option 3A — AXA GBS × École Centrale Casablanca — Projet A (groupe G1)**
Novembre 2026 – mars 2027

Un agent d'IA qui prépare la **revue des sites à assurer au Maroc** face au risque d'inondation. Pour chaque site, il trouve la localisation, collecte des données sur l'exposition, gère les cas difficiles (adresse ambiguë, données manquantes) et propose une **priorité justifiée par ses sources**. Le souscripteur garde la décision.

> **Statut : baseline v1.** L'agent fonctionne de bout en bout, mais trois éléments sont encore **simulés** (voir [Limites](#limites-actuelles)). Les résultats ne représentent pas le risque réel.

---

## Sommaire

- [Le problème](#le-problème)
- [Comment fonctionne l'agent](#comment-fonctionne-lagent)
- [Démarrage rapide (Google Colab)](#démarrage-rapide-google-colab)
- [Structure du dépôt](#structure-du-dépôt)
- [Sources de données](#sources-de-données)
- [Résultats et évaluation](#résultats-et-évaluation)
- [Limites actuelles](#limites-actuelles)
- [Feuille de route](#feuille-de-route)
- [Contribuer](#contribuer)
- [Équipe](#équipe)

---

## Le problème

Quand une entreprise demande à être assurée, elle envoie la liste de ses sites (usines, entrepôts, bureaux). Pour chaque site, le **souscripteur** doit aujourd'hui, à la main :

1. **Localiser** le site à partir d'une adresse souvent imprécise ;
2. **Retrouver** son exposition dans les cartes d'aléa inondation ;
3. **Justifier** sa priorité selon les consignes de revue internes.

Sur un portefeuille de plusieurs dizaines de sites, c'est long, alors que seuls quelques-uns méritent une analyse approfondie.

## Comment fonctionne l'agent

L'agent est un modèle de langage (**Qwen3 8B**, via Ollama) qui **appelle des outils** en boucle : à chaque étape, il décide s'il a besoin d'une donnée, d'une précision humaine, ou s'il peut conclure.

```
Portefeuille de sites
        │
        ▼
┌──────────────────────┐      ┌─────────────────────────────────────┐
│   Agent (Qwen3 8B)   │ ───► │ Outils                              │
│   boucle d'appels    │ ◄─── │  géocodage · terrain · cours d'eau  │
│   d'outils           │      │  débits · aléa · carte d'aléa       │
└──────────┬───────────┘      │  question au souscripteur           │
           │                  └─────────────────────────────────────┘
           ▼
  Moteur de règles (déterministe)  →  priorité + motif + sources
           │
           ▼
  Revue priorisée · carte · registre de preuves · métriques
```

**Choix de conception : un système hybride.**

| Qui décide | Quoi |
|---|---|
| Le **LLM** | Quels outils appeler, dans quel ordre, quand poser une question, comment rédiger le motif |
| Le **code** | La **priorité finale**, calculée par un moteur de règles fixe (R1 à R8) |

Ainsi, une même situation donne toujours la même priorité, et chaque décision peut être expliquée.

**Niveaux de priorité :** `Approfondie` · `À vérifier` · `En attente` · `Standard`

Trois principes, issus du cahier des charges AXA :
- une localisation non confirmée **bloque** l'analyse (`En attente`) ;
- des sources contradictoires donnent `À vérifier` ;
- l'**absence de données** ne donne **jamais** `Standard` : « rien trouvé » ne veut pas dire « peu exposé ».

## Démarrage rapide (Google Colab)

Le modèle demande trop de mémoire pour la plupart de nos PC (8 Go de RAM). On l'exécute donc sur **Google Colab**, qui fournit gratuitement un GPU.

1. Ouvrir [Google Colab](https://colab.research.google.com) → **Fichier → Importer un notebook** → choisir `notebooks/agent_georisque_baseline_colab.ipynb`.
   *(Ou, une fois le dépôt public : **Fichier → Ouvrir → GitHub** et coller l'URL du dépôt.)*
2. Activer le GPU : **Exécution → Modifier le type d'exécution → GPU T4**.
3. **Exécution → Tout exécuter.**

La partie 2 du notebook installe tout automatiquement : Ollama, le modèle `qwen3:8b` (~5 Go) et les cours d'eau du Maroc (OpenStreetMap). Compter 5 à 10 minutes d'installation, puis 30 secondes à 2 minutes par site.

> **Session temporaire :** Colab efface tout à la fin de la session. Pour garder les résultats, téléchargez le zip proposé en partie 10, ou mettez `UTILISER_DRIVE = True` en partie 2.1.

### Exécution en local (optionnel)

Possible avec au moins 16 Go de RAM :

```bash
# 1. Installer Ollama : https://ollama.com/download
ollama pull qwen3:4b-instruct        # ou qwen3:8b si la machine le permet

# 2. Environnement Python
python -m venv .venv
source .venv/bin/activate            # Windows : .venv\Scripts\Activate.ps1
pip install -r requirements.txt

# 3. Ouvrir le notebook local
jupyter notebook notebooks/agent_georisque_baseline_qwen.ipynb
```

Utilisez un modèle **Instruct** : `qwen3:4b` télécharge la version « Thinking », qui réfléchit longuement avant chaque action et rend l'agent très lent.

## Structure du dépôt

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── agent_georisque_baseline_colab.ipynb   # baseline v1 — version de référence (Colab, GPU)
│   └── agent_georisque_baseline_qwen.ipynb    # même baseline, exécution locale
├── docs/
│   └── note_de_cadrage.pdf                    # note de cadrage du projet
├── donnees/                                   # non versionné (voir .gitignore)
│   └── ...                                    # cours d'eau OpenStreetMap, téléchargés par le notebook
└── resultats/
    └── baseline_v1/                           # résultats de référence de la baseline
        ├── revue_sites.csv
        ├── preuves.json
        ├── metriques_baseline.json
        └── carte.html
```

## Sources de données

| Donnée | Statut | Source | Licence |
|---|---|---|---|
| Géocodage | Réel | [Nominatim](https://nominatim.org) (OpenStreetMap) | ODbL |
| Terrain (altitude) | Réel | [Open-Meteo Elevation](https://open-meteo.com/en/docs/elevation-api) — Copernicus DEM 90 m | CC BY 4.0 |
| Cours d'eau et oueds | Réel | [Geofabrik](https://download.geofabrik.de/africa/morocco.html) (OpenStreetMap) ; API Overpass en secours | ODbL |
| Débits de rivière | Réel | [Open-Meteo Flood API](https://open-meteo.com/en/docs/flood-api) — Copernicus GloFAS | CC BY 4.0 |
| Aléa national | Réel | [ThinkHazard!](https://thinkhazard.org) — Banque mondiale / GFDRR | — |
| Carte d'aléa inondation | **Simulé** | À remplacer par JRC GloFAS v2.1 via Google Earth Engine | — |
| Consignes de revue | **Simulé** | À fournir par AXA | — |
| Liste de référence | **Simulé** | À fournir par AXA | — |

Les services publics gratuits ont des règles d'usage (par exemple 1 requête par seconde pour Nominatim). Le notebook les respecte : merci de ne pas les retirer.

## Résultats et évaluation

L'agent est évalué sur les trois critères fixés par AXA :

| Critère | Mesure |
|---|---|
| **Temps** | Durée de préparation de la revue, par site et au total |
| **Couverture** | Part des sites prioritaires de la référence retrouvés par l'agent |
| **Traçabilité** | Part des recommandations reliées à leurs preuves et à leurs sources |

Chaque exécution écrit ses scores dans `resultats/metriques_baseline.json`, avec le modèle utilisé et la date. **Toute nouvelle version doit être comparée à ces chiffres.**

> Tant que la liste de référence est simulée, les scores de couverture et de concordance servent seulement à vérifier que l'agent se comporte comme prévu, pas à mesurer sa qualité réelle.

## Limites actuelles

| Limite | Piste |
|---|---|
| Carte d'aléa simulée | JRC GloFAS v2.1 et WRI Aqueduct via Google Earth Engine |
| Consignes et référence simulées | Les obtenir auprès d'AXA |
| Un site à la fois ; l'attente d'une réponse humaine bloque tout | LangGraph : mise en pause d'un site et reprise |
| Registre de preuves en dictionnaire Python | Graphe de connaissances (Neo4j) |
| Pas d'écran de revue | Application Streamlit |
| Crues soudaines repérées seulement par le terrain | Indice HAND (MERIT Hydro), historique d'inondations Sentinel-1 |
| Données publiques imprécises (terrain à 90 m, oueds absents d'OSM) | Croiser les sources, afficher les incertitudes |
| AlphaEarth non testé | Comparer les classements avec et sans ces données |

## Feuille de route

- [x] **Déc. 2026** — Cadrage et baseline v1
- [ ] **Janv. 2027** — Données réelles : carte JRC, consignes AXA, portefeuille réaliste
- [ ] **Févr. 2027** — Architecture cible : LangGraph, graphe de connaissances, écran de revue
- [ ] **Mars 2027** — Évaluation face à la référence AXA, test d'AlphaEarth, démo finale

## Contribuer

1. Créez une branche par sujet : `git checkout -b feature/carte-jrc`
2. **Avant de committer un notebook, videz les sorties** (*Modifier → Effacer toutes les sorties* dans Colab) pour garder des diffs lisibles.
3. Ne committez jamais de clé API, de token ni de données AXA non anonymisées.
4. Ouvrez une *pull request* et demandez une relecture à un membre du groupe.
5. Si vous modifiez l'agent, relancez l'évaluation et indiquez dans la PR l'évolution des métriques par rapport à la baseline.

## Équipe

| Membre | Rôle |
|---|---|
| Aya Elmansouri | [rôle] |
| Douae Farchakhi | [rôle] |
| Nguia Rahal | [rôle] |
| Harouna Kindo | [rôle] |
| Oussama Chebaicheb | [rôle] |

**Partenaire :** AXA Global Business Services
**Encadrement :** [nom de l'encadrant], École Centrale Casablanca

---

*Projet académique. Les sites, valeurs assurées et zones inondables utilisés dans la baseline sont fictifs et ne représentent aucun client ni aucun risque réel.*
