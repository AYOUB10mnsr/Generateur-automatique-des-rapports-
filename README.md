# PayNote — Générateur Automatique de Rapports de Réunions IA

Application full-stack d'intelligence artificielle qui transforme automatiquement des **fichiers audio/vidéo** ou des **liens YouTube** en **rapports de réunion structurés** (français, anglais, arabe), avec identification automatique des intervenants, export **PDF multilingue (support arabe RTL)**, statistiques analytiques et **assistant conversationnel RAG**.

---

## Fonctionnalités principales

- **Ingestion multimédia** : import de fichiers audio/vidéo locaux ou extraction directe depuis une URL YouTube (`yt-dlp` + `ffmpeg`).
- **Transcription multilingue** : transcription locale avec **OpenAI Whisper** (`base` ou `small`) et détection automatique de la langue (`auto`, `fr`, `en`, `ar`).
- **Diarization & Reconnaissance vocale** : séparation des tours de parole avec **pyannote.audio** (`pyannote/speaker-diarization-3.1`) et identification des intervenants enregistrés via embeddings **Resemblyzer** (similarité cosinus).
- **Synthèse structurée par LLM (avec fallback)** : génération en 4 sections (*Contexte, Points clés, Décisions, Actions*) via **Groq** (`llama-3.3-70b-versatile`) avec bascule automatique sur **Ollama** en local (`phi3:mini`).
- **Export PDF multilingue** : génération de PDF via **ReportLab**, avec prise en charge de l'arabe RTL (`arabic-reshaper` + `python-bidi`).
- **Assistant IA (RAG + Mémoire)** : recherche sémantique dans les réunions avec **ChromaDB** + `sentence-transformers/all-MiniLM-L6-v2`, routage hybride pour les questions globales SQLite et historique multi-conversations.
- **Tableau de bord & Analytics** : historique des rapports, gestion des empreintes vocales et graphiques d'activité (langues et intervenants).

---

## Architecture & Flux de bout en bout

```mermaid
flowchart LR
    UI["Frontend React (Vite)"] -->|"POST /process/file ou /youtube"| API["FastAPI (BackgroundTasks)"]
    API --> EXT["Extraction Audio (yt-dlp / ffmpeg)"]
    EXT --> STT["Transcription (Whisper)"]
    STT --> DIAR["Diarization (pyannote) + Identification (Resemblyzer)"]
    DIAR --> LLM["Synthèse LLM (Groq -> Fallback Ollama)"]
    LLM --> DB[("SQLite (app.db)")]
    LLM --> PDF["Export PDF (ReportLab)"]
    DB --> RAG[("ChromaDB (all-MiniLM-L6-v2)")]
    UI -->|"POST /rag/query"| RAG
    RAG --> LLM
```

---

## Structure du projet

```text
Generateur-automatique-des-rapports-/
├── README.md
├── .gitignore
├── backend/
│   ├── main.py                      # Pipeline CLI + ré-export de l'app FastAPI
│   ├── ai_provider.py               # Gestionnaire LLM (Groq -> Ollama fallback)
│   ├── requirements.txt             # Dépendances Python
│   ├── .env                         # Variables d'environnement (non versionné)
│   ├── app.db                       # Base SQLite (créée/migrée automatiquement)
│   ├── chroma_db/                   # Index vectoriel persistant ChromaDB
│   ├── samples/                     # Échantillons .wav pour enregistrement d'intervenants
│   ├── database/
│   │   ├── db.py                    # Moteur SQLAlchemy + migrations SQLite
│   │   └── models.py                # Modèles ORM (Speaker, Report, Segment, Conversation, Message)
│   ├── services/                    # Moteurs métier bas niveau
│   │   ├── extractor.py             # Extraction audio locale & YouTube (yt-dlp/ffmpeg)
│   │   ├── transcriber.py           # Transcription Whisper
│   │   ├── speaker.py               # Diarization pyannote + embeddings Resemblyzer
│   │   ├── prompt_builder.py        # Templates de prompts multilingues (FR/EN/AR)
│   │   ├── reporter.py              # Génération de résumé avec métriques provider
│   │   ├── exporter.py              # Génération PDF ReportLab (+ RTL arabe)
│   │   └── language_utils.py        # Normalisation/résolution de la langue
│   └── app/                         # Couche API FastAPI
│       ├── main.py                  # Instance FastAPI, lifespan, CORS, gestionnaires d'erreurs
│       ├── api/
│       │   ├── router.py            # Agrégateur des routers
│       │   └── routes/              # processing, reports, speakers, rag, conversations, analytics, settings, ai
│       ├── core/                    # config.py, logging.py, security.py
│       ├── database/                # get_db(), schémas Pydantic (schemas.py)
│       ├── services/                # report_service, speaker_service, rag_service, conversation_service
│       ├── utils/                   # audio.py, language.py, similarity.py
│       └── outputs/                 # PDF générés par l'API
└── front_end/
    └── meeting-report-app/          # Application SPA React + Vite + Tailwind CSS
        ├── package.json
        ├── vite.config.js
        └── src/
            ├── App.jsx              # Routes React Router
            ├── services/api.js      # Client HTTP Axios centralisé
            ├── contexts/            # ThemeContext, SettingsContext
            ├── hooks/               # useReports, useReportDetails, useDebounce
            └── pages/               # Home, Dashboard, Processing, ReportDetails, ReportsHistory,
                                     # SpeakerManagement, Analytics, AiSearch, Settings
```

---

## Stack technologique

| Couche | Technologies |
| :--- | :--- |
| **Backend API** | Python, FastAPI, Uvicorn, Pydantic v2, `python-multipart` |
| **Base de données** | SQLite + SQLAlchemy ORM |
| **Audio & STT** | OpenAI Whisper (local), `yt-dlp`, `ffmpeg`, `soundfile`, `torch`, `numpy` |
| **Voix & Diarization** | `pyannote.audio` (`speaker-diarization-3.1`), `Resemblyzer` |
| **LLM & RAG** | Groq API (`llama-3.3-70b-versatile` via SDK `openai`), Ollama (`phi3:mini`), ChromaDB, `sentence-transformers` (`all-MiniLM-L6-v2`) |
| **Export PDF** | ReportLab, `arabic-reshaper`, `python-bidi` |
| **Frontend** | React 19, Vite 8, React Router v7, Tailwind CSS, Axios, Framer Motion, Recharts, Lucide Icons, Sonner |

---

## Prérequis

Avant de lancer le projet, assurez-vous d'avoir :

1. **Python 3.10+** et **Node.js 18+** (avec `npm`).
2. **FFmpeg** installé et disponible dans le `PATH` système (`ffmpeg -version`).
3. Une **clé API Groq** ([console.groq.com](https://console.groq.com/)).
4. Un **token Hugging Face** ayant accepté les conditions d'utilisation du modèle [`pyannote/speaker-diarization-3.1`](https://huggingface.co/pyannote/speaker-diarization-3.1).
5. *(Optionnel)* **Ollama** installé en local avec le modèle `phi3:mini` (`ollama pull phi3:mini`) pour le fallback hors-ligne.

---

## Installation et lancement

### 1. Cloner le dépôt
```powershell
git clone -b interface-clean https://github.com/AYOUB10mnsr/Generateur-automatique-des-rapports-.git
cd Generateur-automatique-des-rapports-
```

### 2. Configurer et lancer le Backend (Terminal 1)
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install openai openai-whisper torch soundfile
```

> *Sous Linux/macOS, activez l'environnement avec `source .venv/bin/activate`.*

Créez ensuite un fichier `backend/.env` (ce fichier est ignoré par Git et ne doit jamais être commité) :

```env
# Obligatoires
GROQ_API_KEY=votre_cle_groq
HUGGINGFACE_TOKEN=votre_token_huggingface

# Optionnelles (valeurs par défaut)
WHISPER_MODEL=base
LLM_MODEL=llama-3.3-70b-versatile
LLM_BASE_URL=https://api.groq.com/openai/v1
GROQ_TIMEOUT_SECONDS=30
GROQ_MAX_RETRIES=1
OLLAMA_HOST=http://127.0.0.1:11434
OLLAMA_TIMEOUT_SECONDS=45
SPEAKER_MATCH_THRESHOLD=0.70
DEFAULT_REPORT_LANGUAGE=auto
```

Lancez le serveur FastAPI :
```powershell
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

- API disponible sur : `http://127.0.0.1:8000`
- Documentation interactive Swagger : `http://127.0.0.1:8000/docs`

### 3. Configurer et lancer le Frontend (Terminal 2)
```powershell
cd front_end/meeting-report-app
npm install
npm run dev
```

- Interface accessible sur : `http://localhost:5173`
- Par défaut, le frontend pointe vers `http://127.0.0.1:8000` (modifiable via `VITE_API_URL` dans un fichier `.env` frontend).

### 4. Utilisation en ligne de commande (optionnel)
Le fichier `backend/main.py` permet également de lancer le pipeline sans interface web :
```powershell
cd backend
python main.py "chemin/vers/audio.wav" --lang fr
python main.py "https://www.youtube.com/watch?v=..." --lang auto
python main.py --test-db
```

---

## Modèle de données

### Base relationnelle SQLite (`backend/app.db`)
- **`speakers`** : `id`, `name` (unique), `embedding` (BLOB `float32` Resemblyzer), `created_at`.
- **`reports`** : `id`, `source`, `summary`, `transcription`, `report_language`, `status` (`processing` | `completed` | `error`), `step`, `error_message`, `pdf_path`, `provider_used`, `llm_generation_ms`, `created_at`.
- **`segments`** : `id`, `report_id` (FK), `speaker_name`, `start`, `end`, `text`.
- **`conversations`** : `id`, `report_id` (FK), `title`, `created_at`.
- **`messages`** : `id`, `conversation_id` (FK), `role` (`user` | `assistant`), `content`, `created_at`.

### Base vectorielle ChromaDB (`backend/chroma_db/`)
- Collection **`meeting_chunks`** : indexe automatiquement après chaque rapport les segments fusionnés, le résumé, les phrases de décisions et la transcription découpée, avec métadonnées (`report_id`, `speaker`, `timestamp`, `content_type`).

---

## Référence des endpoints API

### Système & IA
| Méthode | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Vérifie que l'API répond (`{"status": "ok"}`) |
| `GET` | `/ai/health` | Vérifie la disponibilité de Groq et Ollama |

### Traitement audio / vidéo
| Méthode | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/process/file` | Upload `multipart/form-data` (`file`, `lang`) et lance le pipeline en arrière-plan |
| `POST` | `/process/youtube` | Soumet un lien YouTube (`url`, `lang`) et lance le pipeline en arrière-plan |

### Rapports
| Méthode | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/reports` | Liste tous les rapports avec compteurs de segments et speakers |
| `GET` | `/reports/{report_id}` | Détail complet d'un rapport (résumé, transcription, segments) |
| `GET` | `/reports/{report_id}/status` | Statut et étape courante du pipeline (`processing` / `completed` / `error`) |
| `GET` | `/reports/{report_id}/pdf` | Génère et télécharge le PDF (`409` si encore en cours de traitement) |
| `DELETE` | `/reports/{report_id}` | Supprime un rapport et ses segments/conversations en SQLite |

### Intervenants (Speakers)
| Méthode | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/speakers` | Liste les intervenants enregistrés |
| `POST` | `/speakers/register` | Enregistre un intervenant (`name`, `file` audio) |
| `PATCH` | `/speakers/{speaker_id}` | Renomme un intervenant (`{"name": "..."}`) |
| `POST` | `/speakers/{speaker_id}/samples` | Met à jour l'empreinte vocale avec un nouvel extrait (`file`) |
| `DELETE` | `/speakers/{speaker_id}` | Supprime un intervenant |

### RAG, Conversations, Analytics & Paramètres
| Méthode | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/rag/query` | Pose une question sur une réunion (ou globale) avec mémoire optionnelle (`conversation_id`) |
| `GET` | `/rag/debug/{report_id}` | Retourne les chunks retrouvés et scores de similarité ChromaDB |
| `POST` | `/conversations` | Crée une conversation liée à un rapport (`{"report_id": int}`) |
| `GET` | `/reports/{report_id}/conversations` | Liste les conversations d'un rapport |
| `GET` | `/conversations/{conversation_id}/messages` | Liste les messages d'une conversation |
| `GET` | `/analytics` | Statistiques globales (rapports, segments, langues, top 10 intervenants) |
| `GET` / `PUT` | `/settings` | Lit ou met à jour les paramètres runtime (langue, seuil speaker, modèle LLM) |

---

## Limites connues & pistes d'amélioration

- **Exécution asynchrone** : le pipeline utilise `FastAPI BackgroundTasks` (mono-processus). En production, migrer vers **Celery + Redis** avec workers dédiés.
- **Suivi temps réel UI** : `ProcessingPage.jsx` utilise actuellement une progression simulée au lieu d'interroger `GET /reports/{id}/status`.
- **Sécurité** : aucune authentification (JWT/API Key) n'est encore activée et CORS autorise `*` par défaut.
- **Base de données & synchronisation** : SQLite limite la concurrence en écriture ; la suppression d'un rapport ne purge pas encore les vecteurs ChromaDB ni les PDF sur disque.
- **Embeddings & PDF arabe** : `all-MiniLM-L6-v2` est optimisé pour l'anglais (préférer un modèle multilingue pour FR/AR) et l'export PDF arabe cherche les polices sous `C:/Windows/Fonts/` (embarquer une police `.ttf` dédiée pour Linux/Docker).
- **Paramètres** : `SettingsPage.jsx` sauvegarde dans `localStorage` et n'est pas encore reliée aux endpoints `GET/PUT /settings`.


