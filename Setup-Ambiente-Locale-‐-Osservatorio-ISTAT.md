# Setup Ambiente Locale - Osservatorio ISTAT

## 🎯 Prerequisiti

### Software Richiesto
- **Python 3.13.3** (versione testata e supportata)
- **Git** per clonare il repository
- **PowerShell** (su Windows) per alcuni scripts
- **Editor/IDE** (VS Code raccomandato)

### Hardware Raccomandato
- **RAM**: Minimo 8GB, raccomandato 16GB
- **Storage**: 5GB spazio libero per dati e cache
- **Connessione**: Internet stabile per API ISTAT/PowerBI

## 📥 Installazione Base

### 1. Clona il Repository
```bash
git clone https://github.com/AndreaBozzo/Osservatorio.git
cd Osservatorio
```

### 2. Crea Ambiente Virtuale
```bash
# Crea virtual environment
python -m venv venv

# Attiva ambiente
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate
```

### 3. Installa Dipendenze
```bash
# Dipendenze base
pip install -r requirements.txt

# Dipendenze sviluppo (opzionale)
pip install -r requirements-dev.txt
```

### 4. Verifica Installazione
```bash
# Test configurazione
python -c "from src.utils.config import config; print('Config OK')"

# Test base
pytest tests/unit/test_config.py -v
```

## 🔧 Configurazione Avanzata

### Variabili d'Ambiente (Opzionale)
Crea file `.env` nella root del progetto:
```env
# API Configuration
ISTAT_API_BASE_URL=http://sdmx.istat.it/SDMXWS/rest/
ISTAT_API_TIMEOUT=30

# Logging
LOG_LEVEL=INFO
ENABLE_CACHE=true

# PowerBI (se necessario)
POWERBI_CLIENT_ID=your_client_id
POWERBI_CLIENT_SECRET=your_client_secret
POWERBI_TENANT_ID=your_tenant_id

# Tableau (se necessario)
TABLEAU_SERVER_URL=your_tableau_server
TABLEAU_USERNAME=your_username
```

### Pre-commit Hooks (Sviluppatori)
```bash
# Installa pre-commit
pip install pre-commit

# Setup hooks
pre-commit install

# Test hooks
pre-commit run --all-files
```

## 🧪 Testing Setup

### Test Base
```bash
# Tutti i test
pytest

# Solo unit tests
pytest tests/unit/

# Con coverage
pytest --cov=src tests/ --cov-report=html
```

### Test CI/CD
```bash
# Test rapidi per CI
python scripts/test_ci.py --strategy quick

# Test minimali
python scripts/test_ci.py --strategy minimal

# Genera dati test
python scripts/generate_test_data.py
```

## 📊 Dashboard Setup

### Streamlit Dashboard
```bash
# Installa Streamlit (se non in requirements)
pip install streamlit==1.45.0

# Avvia dashboard
streamlit run dashboard/app.py

# Debug mode
streamlit run dashboard/app.py --logger.level=debug
```

### Verifica Dashboard
1. Apri browser su `http://localhost:8501`
2. Verifica caricamento dati ISTAT
3. Testa funzionalità base

## 🔌 Integrazione API

### Setup PowerBI
```bash
# Configurazione guidata
python scripts/setup_powerbi_azure.py

# Test connessione
python src/api/powerbi_api.py

# Test upload
python scripts/test_powerbi_upload.py
```

### Setup Tableau
```bash
# Analizza server Tableau
python src/scrapers/tableau_scraper.py

# Configura tableau_config.json se necessario
```

### Test API ISTAT
```bash
# Test connessione base
python src/api/istat_api.py

# Analizza dataflows disponibili
python src/analyzers/dataflow_analyzer.py
```

## 🛠️ Strumenti Sviluppo

### Code Quality
```bash
# Format code
black .

# Lint
flake8 .

# Sort imports
isort .

# All together
pre-commit run --all-files
```

### Debug e Logging
```bash
# Livello debug
export LOG_LEVEL=DEBUG  # Linux/Mac
set LOG_LEVEL=DEBUG     # Windows

# Log file custom
export LOG_FILE=debug.log
```

## 📁 Struttura Directory

Dopo setup completo dovresti avere:
```
Osservatorio/
├── venv/                 # Virtual environment
├── src/                  # Codice sorgente
├── tests/                # Test suite
├── data/                 # Dati e cache
│   ├── raw/
│   ├── processed/
│   └── cache/
├── scripts/              # Utility scripts
├── dashboard/            # Streamlit app
├── wiki/                 # Wiki files
└── docs/                 # Documentazione
```

## 🚨 Troubleshooting Setup

### Python Version Issues
```bash
# Verifica versione
python --version  # Deve essere 3.13.3

# Se versione diversa, usa pyenv o conda
pyenv install 3.13.3
pyenv local 3.13.3
```

### Dependency Conflicts
```bash
# Reset environment
rm -rf venv
python -m venv venv
venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

### Windows-Specific Issues
```bash
# Set UTF-8 encoding
chcp 65001
set PYTHONIOENCODING=utf-8

# PowerShell execution policy
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Memory Issues
```bash
# Increase virtual memory
# Usa Task Manager → Performance → Memory per monitorare

# Processa files in batch
python scripts/test_ci.py --strategy minimal
```

## ✅ Verifica Setup Completo

Esegui questo checklist per verificare tutto:

```bash
# 1. Python version
python --version

# 2. Dependencies
pip list | grep -E "(pandas|streamlit|pytest)"

# 3. Config test
python -c "from src.utils.config import config; print('✅ Config OK')"

# 4. API test
python -c "from src.api.istat_api import IstatAPITester; print('✅ API OK')"

# 5. Basic tests
pytest tests/unit/test_config.py tests/unit/test_logger.py -v

# 6. Dashboard test
streamlit run dashboard/app.py --server.headless=true --server.port=8502 &
curl http://localhost:8502 && echo "✅ Dashboard OK"
```

Se tutti i test passano, l'ambiente è pronto! 🎉

## 📧 Supporto

Per problemi di setup:
1. Controlla [FAQ Tecniche](FAQ-Tecniche)
2. Consulta [Troubleshooting](Troubleshooting)
3. Apri issue su GitHub con dettagli setup
