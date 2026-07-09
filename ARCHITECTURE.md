# 🏗️ Scriptterra - System Architecture

## Frontend Architecture

### Verzeichnisstruktur

```
frontend/src/
├── components/
│   ├── common/          # Wiederverwendbare Komponenten
│   ├── layout/          # Layout-Komponenten (Sidebar, Header)
│   ├── script-generator/ # Script Generator Komponenten
│   ├── image-generator/  # Image Generator Komponenten
│   ├── dashboard/       # Dashboard Komponenten
│   └── auth/            # Auth Komponenten (Login, Register)
├── pages/               # Seitenschichten
├── hooks/               # Custom React Hooks
├── contexts/            # React Contexts (Auth, Theme, etc.)
├── types/               # TypeScript Typdefinitionen
├── utils/               # Utility Funktionen
├── api/                 # API Client & Requests
└── styles/              # Global Styles
```

### Komponenten-Hierarchie

```
App
├── AuthContext Provider
├── ThemeContext Provider
├── Layout
│   ├── Sidebar
│   │   ├── ChatList
│   │   ├── ProjectList
│   │   └── Menu
│   ├── MainContent
│   │   ├── ChatInterface
│   │   ├── ScriptGenerator (oder)
│   │   └── ImageGenerator
│   └── CodeEditor
│       ├── SyntaxHighlighter
│       ├── CodePreview
│       └── ActionButtons
└── Footer
```

## Backend Architecture

### REST API Endpunkte

#### Authentication
```
POST   /api/auth/register      - Benutzer registrieren
POST   /api/auth/login         - Benutzer anmelden
POST   /api/auth/logout        - Benutzer abmelden
GET    /api/auth/me            - Aktuelle Benutzer Infos
POST   /api/auth/refresh       - Token erneuern
```

#### Scripts
```
GET    /api/scripts            - Alle Scripts abrufen
POST   /api/scripts            - Neues Script erstellen
GET    /api/scripts/:id        - Script Details
PUT    /api/scripts/:id        - Script aktualisieren
DELETE /api/scripts/:id        - Script löschen
GET    /api/scripts/:id/history - Script Versionsverlauf
```

#### Script Generator
```
POST   /api/ai/generate-script - Script generieren
POST   /api/ai/fix-script      - Script Fehler beheben
POST   /api/ai/explain-script  - Script erklären
POST   /api/ai/optimize-script - Script optimieren
POST   /api/ai/continue-script - Script fortsetzen
```

#### Images
```
GET    /api/images            - Alle Bilder abrufen
POST   /api/images            - Neues Bild erstellen
GET    /api/images/:id        - Bild Details
DELETE /api/images/:id        - Bild löschen
```

#### Image Generator
```
POST   /api/ai/generate-image - Bild generieren
```

#### Projects
```
GET    /api/projects          - Alle Projekte
POST   /api/projects          - Neues Projekt
GET    /api/projects/:id      - Projekt Details
PUT    /api/projects/:id      - Projekt aktualisieren
DELETE /api/projects/:id      - Projekt löschen
```

#### Dashboard
```
GET    /api/dashboard/stats   - Nutzungsstatistiken
GET    /api/dashboard/recent  - Letzte Aktivitäten
```

#### API Keys
```
GET    /api/api-keys          - API-Keys auflisten
POST   /api/api-keys          - Neuen Key generieren
DELETE /api/api-keys/:id      - Key löschen
```

#### Roblox Studio Plugin Integration
```
GET    /api/plugin/auth       - Plugin Authentifizierung
POST   /api/plugin/generate   - Script über Plugin generieren
POST   /api/plugin/analyze    - Script analysieren
POST   /api/plugin/sync       - Projekt synchronisieren
```

## Database Schema

### users
```sql
id SERIAL PRIMARY KEY
email VARCHAR(255) UNIQUE NOT NULL
username VARCHAR(100) UNIQUE NOT NULL
password_hash VARCHAR(255) NOT NULL
full_name VARCHAR(255)
avatar_url TEXT
bio TEXT
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```

### scripts
```sql
id SERIAL PRIMARY KEY
user_id INT NOT NULL REFERENCES users(id)
project_id INT REFERENCES projects(id)
title VARCHAR(255) NOT NULL
description TEXT
content TEXT NOT NULL
script_type VARCHAR(50) -- GUI, Inventory, etc.
language VARCHAR(20) -- lua, etc.
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
is_favorite BOOLEAN DEFAULT FALSE
is_archived BOOLEAN DEFAULT FALSE
```

### script_versions
```sql
id SERIAL PRIMARY KEY
script_id INT NOT NULL REFERENCES scripts(id)
content TEXT NOT NULL
version_number INT NOT NULL
change_description TEXT
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```

### images
```sql
id SERIAL PRIMARY KEY
user_id INT NOT NULL REFERENCES users(id)
project_id INT REFERENCES projects(id)
title VARCHAR(255) NOT NULL
description TEXT
image_url TEXT NOT NULL
image_type VARCHAR(50) -- UI, Icon, Logo, etc.
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
is_favorite BOOLEAN DEFAULT FALSE
```

### projects
```sql
id SERIAL PRIMARY KEY
user_id INT NOT NULL REFERENCES users(id)
name VARCHAR(255) NOT NULL
description TEXT
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
is_archived BOOLEAN DEFAULT FALSE
```

### api_keys
```sql
id SERIAL PRIMARY KEY
user_id INT NOT NULL REFERENCES users(id)
key_hash VARCHAR(255) NOT NULL UNIQUE
name VARCHAR(255) NOT NULL
last_used TIMESTAMP
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
is_active BOOLEAN DEFAULT TRUE
```

### chat_history
```sql
id SERIAL PRIMARY KEY
user_id INT NOT NULL REFERENCES users(id)
project_id INT REFERENCES projects(id)
message_text TEXT NOT NULL
role VARCHAR(20) -- user, assistant
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```

## Authentication Flow

```
1. User Registration
   ├─ POST /api/auth/register
   ├─ Hash password
   ├─ Create user in database
   └─ Return JWT token

2. User Login
   ├─ POST /api/auth/login
   ├─ Validate credentials
   ├─ Generate JWT token
   └─ Return token + user data

3. Authenticated Requests
   ├─ Include JWT in Authorization header
   ├─ Middleware validates token
   └─ Request proceeds if valid

4. Token Refresh
   ├─ POST /api/auth/refresh
   ├─ Validate refresh token
   └─ Issue new access token
```

## Security Measures

- ✅ JWT Authentication
- ✅ Password Hashing (bcrypt)
- ✅ CORS Configuration
- ✅ Rate Limiting
- ✅ Input Validation
- ✅ SQL Injection Prevention (Prepared Statements)
- ✅ HTTPS (in production)
- ✅ Environment Variables für Secrets

## Deployment

### Docker Setup
```bash
docker-compose up
```

### Environment Variables
```
# Backend
NODE_ENV=production
PORT=5000
DATABASE_URL=postgresql://...
JWT_SECRET=...
JWT_EXPIRES_IN=7d

# Frontend
REACT_APP_API_URL=https://api.scriptterra.com
```

## Skalierungsstrategie

- Stateless Backend für horizontales Scaling
- Database Connection Pooling
- CDN für Static Assets
- Redis für Caching (zukünftig)
- Message Queue für async Tasks (zukünftig)
