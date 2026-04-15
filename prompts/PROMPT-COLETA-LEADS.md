# PROMPT-COLETA-LEADS.md
## Coletar e Enriquecer Leads via Múltiplos Canais

**Objetivo:** Coletar leads de estabelecimentos/empresas via Google Places API, busca manual e (no Brasil) via CNPJ/Receita Federal, enriquecer os dados e formatá-los para CRM. Integração com TechProspect (techprospect.saas.tips).

---

## Credenciais

```
GitHub Token:         {{GITHUB_TOKEN}}
GitHub Owner:         reynaldodallin
TechProspect URL:     https://techprospect.saas.tips
```

> **Nota:** Google Places API exige chave própria do cliente. Solicite antes de iniciar.

---

## Pré-requisitos

- Python 3.9+ com: `pip install requests pandas openpyxl`
- Chave Google Places API (do cliente ou conta TechSites)
- CNPJ dos estabelecimentos alvo (para enriquecimento Brasil)
- Definir variáveis:
  ```bash
  NICHO="restaurante"
  CIDADE="São Paulo"
  ESTADO="SP"
  META_LEADS=50          # quantidade mínima de leads
  OUTPUT_FILE="leads_${NICHO}_${CIDADE}.csv"
  ```

---

## Canais de Coleta

### Canal 1: Google Places API (recomendado para volume)

```python
# google_places_collector.py
import requests, json, time, csv

GOOGLE_PLACES_KEY = "SUA_CHAVE_AQUI"  # solicitar ao cliente
NICHO = "restaurante"
CIDADE = "São Paulo"

def buscar_places(query, page_token=None):
    url = "https://maps.googleapis.com/maps/api/place/textsearch/json"
    params = {
        "query": f"{query} em {CIDADE}",
        "language": "pt-BR",
        "key": GOOGLE_PLACES_KEY
    }
    if page_token:
        params["pagetoken"] = page_token
    return requests.get(url, params=params).json()

def detalhar_place(place_id):
    url = "https://maps.googleapis.com/maps/api/place/details/json"
    params = {
        "place_id": place_id,
        "fields": "name,formatted_phone_number,formatted_address,website,rating,user_ratings_total,opening_hours,geometry",
        "language": "pt-BR",
        "key": GOOGLE_PLACES_KEY
    }
    return requests.get(url, params=params).json().get("result", {})

leads = []
next_token = None

while len(leads) < int(META_LEADS):
    data = buscar_places(NICHO, next_token)
    for place in data.get("results", []):
        detail = detalhar_place(place["place_id"])
        lead = {
            "nome": detail.get("name", ""),
            "telefone": detail.get("formatted_phone_number", ""),
            "endereco": detail.get("formatted_address", ""),
            "website": detail.get("website", ""),
            "nota": detail.get("rating", ""),
            "total_avaliacoes": detail.get("user_ratings_total", ""),
            "lat": detail.get("geometry", {}).get("location", {}).get("lat", ""),
            "lng": detail.get("geometry", {}).get("location", {}).get("lng", ""),
            "horario": "; ".join(detail.get("opening_hours", {}).get("weekday_text", [])),
            "google_maps_url": f"https://maps.google.com/?place_id={place['place_id']}",
            "place_id": place["place_id"]
        }
        leads.append(lead)
        time.sleep(0.1)  # respeitar rate limit
    next_token = data.get("next_page_token")
    if not next_token:
        break
    time.sleep(2)  # aguardar token ficar ativo

with open("leads_brutos.csv", "w", newline="", encoding="utf-8-sig") as f:
    writer = csv.DictWriter(f, fieldnames=leads[0].keys())
    writer.writeheader()
    writer.writerows(leads)

print(f"Leads coletados: {len(leads)}")
```

```bash
python3 google_places_collector.py
```

---

### Canal 2: Enriquecimento via CNPJ (Brasil)

Para estabelecimentos brasileiros, enriquecer com dados da Receita Federal:

```python
# enriquecer_cnpj.py
import requests, time, csv

def consultar_cnpj(cnpj):
    """Consulta API pública da Receita Federal (sem chave)"""
    cnpj_limpo = ''.join(filter(str.isdigit, cnpj))
    url = f"https://brasilapi.com.br/api/cnpj/v1/{cnpj_limpo}"
    try:
        r = requests.get(url, timeout=10)
        if r.status_code == 200:
            return r.json()
        return {"erro": f"Status {r.status_code}"}
    except Exception as e:
        return {"erro": str(e)}

def formatar_lead_cnpj(dados):
    return {
        "nome": dados.get("razao_social", ""),
        "nome_fantasia": dados.get("nome_fantasia", ""),
        "cnpj": dados.get("cnpj", ""),
        "situacao": dados.get("descricao_situacao_cadastral", ""),
        "telefone": dados.get("ddd_telefone_1", "") + dados.get("telefone_1", ""),
        "email": dados.get("email", ""),
        "endereco": f"{dados.get('logradouro','')} {dados.get('numero','')} — {dados.get('municipio','')}/{dados.get('uf','')}",
        "cep": dados.get("cep", ""),
        "atividade": dados.get("cnae_fiscal_descricao", ""),
        "abertura": dados.get("data_inicio_atividade", ""),
        "porte": dados.get("porte", "")
    }

# Ler lista de CNPJs (coluna "cnpj" em cnpjs.csv)
cnpjs = []
with open("cnpjs.csv", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    cnpjs = [row["cnpj"] for row in reader]

leads_enriquecidos = []
for i, cnpj in enumerate(cnpjs, 1):
    print(f"[{i}/{len(cnpjs)}] Consultando CNPJ: {cnpj}")
    dados = consultar_cnpj(cnpj)
    if "erro" not in dados:
        leads_enriquecidos.append(formatar_lead_cnpj(dados))
    time.sleep(0.3)  # respeitar rate limit BrasilAPI

with open("leads_cnpj.csv", "w", newline="", encoding="utf-8-sig") as f:
    if leads_enriquecidos:
        writer = csv.DictWriter(f, fieldnames=leads_enriquecidos[0].keys())
        writer.writeheader()
        writer.writerows(leads_enriquecidos)

print(f"Leads enriquecidos: {len(leads_enriquecidos)}")
```

```bash
python3 enriquecer_cnpj.py
```

---

### Canal 3: Coleta Manual + Padronização

Para leads coletados manualmente (planilha, indicações, etc.):

```python
# padronizar_leads.py
import pandas as pd
import re

df = pd.read_csv("leads_manuais.csv", encoding="utf-8-sig")

# Padronizar telefone para formato internacional
def normalizar_telefone(tel):
    if not tel or pd.isna(tel):
        return ""
    digitos = re.sub(r'\D', '', str(tel))
    if len(digitos) == 11:
        return f"+55 ({digitos[:2]}) {digitos[2:7]}-{digitos[7:]}"
    return tel

df["telefone"] = df["telefone"].apply(normalizar_telefone)

# Garantir campos obrigatórios
campos = ["nome", "telefone", "email", "endereco", "cidade", "estado", "website", "nicho", "nota"]
for campo in campos:
    if campo not in df.columns:
        df[campo] = ""

df.to_csv("leads_padronizados.csv", index=False, encoding="utf-8-sig")
print(f"Total padronizado: {len(df)}")
```

---

## Enviar para TechProspect (CRM)

```python
# enviar_techprospect.py
import requests, csv, json

TECHPROSPECT_URL = "https://techprospect.saas.tips"

with open("leads_padronizados.csv", encoding="utf-8-sig") as f:
    leads = list(csv.DictReader(f))

for lead in leads:
    resp = requests.post(
        f"{TECHPROSPECT_URL}/api/leads",
        json=lead,
        headers={"Content-Type": "application/json"},
        timeout=15
    )
    status = "OK" if resp.status_code in [200, 201] else f"ERRO {resp.status_code}"
    print(f"{lead.get('nome','?')}: {status}")
```

---

## Resultado Esperado

- Arquivo `leads_padronizados.csv` com mínimo `$META_LEADS` registros
- Campos obrigatórios preenchidos: nome, telefone, endereço
- Leads sem website identificados como oportunidades de prospecção
- Dados sincronizados no TechProspect

---

## Checklist de Validação

- [ ] `leads_brutos.csv` gerado com pelo menos `$META_LEADS` registros
- [ ] Zero campos obrigatórios vazios (nome, telefone, endereço)
- [ ] Telefones no formato `+55 (XX) XXXXX-XXXX`
- [ ] Duplicatas removidas (verificar por nome + telefone)
- [ ] CNPJs com situação "ATIVA" (filtrar inativos)
- [ ] Leads com `website=""` marcados como "sem site" (oportunidade)
- [ ] Arquivo final em UTF-8 com BOM para compatibilidade Excel
- [ ] Envio para TechProspect sem erros 4xx/5xx
- [ ] Contagem de leads no TechProspect confere com o CSV
