# PROMPT-13 — BACKUP & RESTORE: Google Drive + GitHub

**Agente:** Max Computer (Perplexity Computer)
**Data de criação:** 2026-04-19
**Versão:** 1.0
**Categoria:** Engenharia — Backup / Recuperação

---

## 🎯 OBJETIVO

Realizar backup completo de qualquer projeto TechSites A.I. no Google Drive e restaurar a partir de backup quando necessário. A estrutura de pastas no GDrive é padronizada para permitir localização rápida. Cobre: repos de código, configs de sites e dados de directories.

---

## 📋 CONTEXTO E CREDENCIAIS

| Credencial | Valor |
|---|---|
| GitHub Token | `{{GITHUB_TOKEN}}` |
| GitHub Owner | `reynaldodallin` |
| CF Account ID | `{{CF_ACCOUNT_ID}}` |
| CF Pages/Workers Token | `{{CF_PAGES_TOKEN}}` |
| Email GDrive | `webbrasil.org@gmail.com` |

**Ferramenta de acesso ao GDrive:** Google Drive API via conector do Max Computer (verificar disponibilidade com `list_external_tools queries=["google","drive"]`)

### Estrutura de pastas no Google Drive

```
TechSites-Hub-Docs/
├── repos/                    ← backups de repositórios GitHub (.zip)
│   ├── dubai-coffee-rebuild_YYYYMMDD.zip
│   ├── techsites-site_YYYYMMDD.zip
│   └── template-master-directory_YYYYMMDD.zip
├── configs/                  ← arquivos de configuração JSON dos sites
│   ├── dubai-coffee-config_YYYYMMDD.json
│   └── ...
├── sites/                    ← snapshots completos de sites estáticos
│   ├── dubai.fond.coffee_YYYYMMDD/
│   └── ...
├── prompts/                  ← cópias dos prompts de engenharia
└── docs/                     ← documentação corporativa
```

---

## ⚠️ PRÉ-REQUISITOS

- [ ] Verificar se o conector Google Drive está disponível e autenticado
- [ ] Identificar o projeto a fazer backup: nome do repo, domínio, ou pasta local
- [ ] Ter espaço suficiente no GDrive (verificar quota)
- [ ] Para RESTORE: identificar a data do backup desejado

---

## 📐 PASSOS — BACKUP

### PASSO 1 — Verificar conector Google Drive

No início da tarefa, executar:
```
list_external_tools queries=["google", "drive"]
```

Se `status: CONNECTED`, prosseguir. Se `DISCONNECTED`, solicitar autenticação ao usuário antes de continuar.

### PASSO 2 — Baixar snapshot do repo GitHub como .zip

```bash
# Baixar arquivo zip do repo
REPO_NAME="NOME-DO-REPO"
DATA=$(date +%Y%m%d)

curl -L \
  -H "Authorization: token {{GITHUB_TOKEN}}" \
  -H "Accept: application/vnd.github+json" \
  "https://api.github.com/repos/reynaldodallin/$REPO_NAME/zipball/main" \
  -o "/tmp/${REPO_NAME}_${DATA}.zip"

echo "Tamanho do zip: $(du -sh /tmp/${REPO_NAME}_${DATA}.zip | cut -f1)"
```

### PASSO 3 — Fazer backup dos configs JSON (se existirem)

```bash
# Baixar arquivo de configuração do site (ex.: café data, listings data)
curl -s "https://api.github.com/repos/reynaldodallin/$REPO_NAME/contents/configs/" \
  -H "Authorization: token {{GITHUB_TOKEN}}" \
  | python3 -c "
import sys, json, base64, urllib.request

files = json.load(sys.stdin)
for f in files:
    if f['name'].endswith('.json'):
        content = json.loads(urllib.request.urlopen(
            urllib.request.Request(f['download_url'],
            headers={'Authorization': 'token {{GITHUB_TOKEN}}'})
        ).read())
        with open(f'/tmp/{f[\"name\"]}', 'w') as out:
            json.dump(content, out, indent=2)
        print(f'Baixado: {f[\"name\"]}')
"
```

### PASSO 4 — Upload para Google Drive via conector Max

Usar o conector Google Drive para criar a estrutura de pastas e fazer upload:

```
# Via ferramenta do Max:
1. Chamar list_external_tools queries=["drive","upload"]
2. describe_external_tools para o tool de upload
3. call_external_tool com:
   - file_path: /tmp/REPO_NAME_DATA.zip
   - parent_folder: "TechSites-Hub-Docs/repos"
   - file_name: "REPO_NAME_DATA.zip"
```

**Alternativamente, via Python com google-auth (se disponível no ambiente):**

```python
# /tmp/gdrive_upload.py
from google.oauth2 import service_account
from googleapiclient.discovery import build
from googleapiclient.http import MediaFileUpload
import os

# Autenticar via credenciais do conector Max
# (usar token OAuth já configurado no ambiente)
SCOPES = ['https://www.googleapis.com/auth/drive']
service = build('drive', 'v3', credentials=CREDENTIALS)

def get_or_create_folder(service, folder_name, parent_id=None):
    query = f"name='{folder_name}' and mimeType='application/vnd.google-apps.folder' and trashed=false"
    if parent_id:
        query += f" and '{parent_id}' in parents"
    results = service.files().list(q=query, fields='files(id, name)').execute()
    items = results.get('files', [])
    if items:
        return items[0]['id']
    metadata = {'name': folder_name, 'mimeType': 'application/vnd.google-apps.folder'}
    if parent_id:
        metadata['parents'] = [parent_id]
    folder = service.files().create(body=metadata, fields='id').execute()
    return folder['id']

def upload_file(service, file_path, folder_id, file_name):
    media = MediaFileUpload(file_path, resumable=True)
    metadata = {'name': file_name, 'parents': [folder_id]}
    file = service.files().create(body=metadata, media_body=media, fields='id').execute()
    return file['id']

# Criar estrutura e fazer upload
root_id = get_or_create_folder(service, 'TechSites-Hub-Docs')
repos_id = get_or_create_folder(service, 'repos', root_id)
file_id = upload_file(service, '/tmp/REPO_NAME_DATA.zip', repos_id, 'REPO_NAME_DATA.zip')
print(f'Upload concluído. File ID: {file_id}')
```

### PASSO 5 — Registrar backup no índice

```bash
# Atualizar índice de backups local
echo "$(date '+%Y-%m-%d %H:%M') | REPO: $REPO_NAME | ARQUIVO: ${REPO_NAME}_${DATA}.zip | GDRIVE: TechSites-Hub-Docs/repos/" \
  >> /home/user/workspace/hub-docs/logs/backups.log
```

---

## 📐 PASSOS — RESTORE

### PASSO 1 — Localizar o backup no Google Drive

Via conector Max:
```
list_external_tools queries=["drive","search"]
call_external_tool: buscar arquivo em "TechSites-Hub-Docs/repos/" com nome contendo REPO_NAME
```

Anotar o `file_id` do arquivo desejado.

### PASSO 2 — Baixar o backup do GDrive

```bash
# Via API Google Drive (substituir FILE_ID)
curl -L \
  "https://www.googleapis.com/drive/v3/files/FILE_ID?alt=media" \
  -H "Authorization: Bearer ACCESS_TOKEN" \
  -o "/tmp/REPO_NAME_restore.zip"

unzip /tmp/REPO_NAME_restore.zip -d /tmp/REPO_NAME_restore/
```

### PASSO 3 — Criar novo repo para o restore (NUNCA sobrescrever o original)

```bash
DATA_RESTORE=$(date +%Y%m%d)

# Criar repo no GitHub com sufixo -restore
curl -s -X POST https://api.github.com/user/repos \
  -H "Authorization: token {{GITHUB_TOKEN}}" \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"${REPO_NAME}-restore-${DATA_RESTORE}\",\"private\":false}"

cd /tmp/REPO_NAME_restore/
git init
git remote add origin https://{{GITHUB_TOKEN}}@github.com/reynaldodallin/${REPO_NAME}-restore-${DATA_RESTORE}.git
git add -A
git commit -m "restore: backup de $DATA"
git push -u origin main
```

### PASSO 4 — Deploy do restore no CF Pages

```bash
export CLOUDFLARE_API_TOKEN={{CF_PAGES_TOKEN}}
export CLOUDFLARE_ACCOUNT_ID={{CF_ACCOUNT_ID}}

npx wrangler pages deploy /tmp/REPO_NAME_restore/ \
  --project-name="${REPO_NAME}-restore-${DATA_RESTORE}" \
  --branch=main
```

Testar em `${REPO_NAME}-restore-${DATA_RESTORE}.pages.dev` antes de qualquer swap de DNS.

---

## ✅ RESULTADO ESPERADO

**Backup:**
- Arquivo `.zip` do repo no GDrive em `TechSites-Hub-Docs/repos/`
- Configs JSON em `TechSites-Hub-Docs/configs/`
- Log de backup atualizado

**Restore:**
- Repo de restore criado no GitHub (com sufixo `-restore-YYYYMMDD`)
- Site restaurado funcionando em URL de preview do CF Pages
- Original intacto

---

## 🔎 CHECKLIST DE VALIDAÇÃO

**Backup:**
- [ ] Arquivo zip baixado do GitHub com sucesso (verificar tamanho > 0)
- [ ] Upload no GDrive confirmado (verificar file_id retornado)
- [ ] Arquivo visível na pasta `TechSites-Hub-Docs/repos/` no GDrive
- [ ] Log de backup registrado

**Restore:**
- [ ] Arquivo baixado do GDrive com sucesso
- [ ] Conteúdo do zip íntegro (verificar com `unzip -t`)
- [ ] Repo de restore criado no GitHub
- [ ] Deploy no CF Pages bem-sucedido
- [ ] Site funcionando na URL de preview
- [ ] Repo original **não modificado**
