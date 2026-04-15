# PROMPT-BATCH-BUILD.md
## Geração em Massa de Sites via batch-build.py

**Objetivo:** Executar o `batch-build.py` para gerar múltiplos sites de uma vez a partir de um arquivo CSV, realizar deploy em lote no Cloudflare Pages e configurar os domínios automaticamente.

---

## Credenciais

```
CF Account ID:        {{CF_ACCOUNT_ID}}
CF Pages Token:       {{CF_PAGES_TOKEN}}
CF DNS Token:         {{CF_DNS_TOKEN}}
GitHub Token:         {{GITHUB_TOKEN}}
GitHub Owner:         reynaldodallin
Pexels API Key:       {{PEXELS_API_KEY}}
```

---

## Pré-requisitos

- Repositório `template-master-v4` clonado com `batch-build.py` presente
- Python 3.9+ com dependências instaladas: `pip install -r requirements.txt`
- Node.js 18+ e `wrangler` CLI instalados
- Arquivo CSV preparado com os dados de todos os clientes
- Variável de ambiente `CLOUDFLARE_API_TOKEN` exportada
- Limite de taxa Pexels: 200 req/hora — respeite se o lote for grande

---

## Regra Crítica

> **NUNCA criar CSS, JS ou HTML do zero.**  
> O `batch-build.py` usa os templates existentes. Se um site do lote falhar, investigue o CSV daquele registro e reprocesse somente ele com `--only-slug`. NUNCA edite arquivos de output corrompidos — delete e reprocesse.

---

## Formato do Arquivo CSV

O arquivo CSV deve ter o seguinte cabeçalho e estrutura. Salve como `clients.csv`:

```csv
slug,nicho,domain,business_name,tagline,phone,email,address,hours,primary_color,secondary_color,hero_headline,hero_subheadline,cta_text,services,gallery_query,keywords,whatsapp,instagram
bella-vista-sp,restaurant,bellavista.fond.coffee,"Restaurante Bella Vista","Sabor autêntico","(11) 9999-8888",contato@bellavista.com,"Rua das Flores 123, SP","Ter-Dom 12h-23h","#c0392b","#2c3e50","Melhor Italiano de SP","Pratos artesanais e vinhos","Reservar Mesa","Almoço|Jantar|Eventos","italian restaurant food",restaurante italiano sp,5511999998888,@bellavistasp
smile-dental-rj,dental,smiledental.fond.coffee,"Smile Dental Clinic","Seu sorriso em boas mãos","(21) 8888-7777",contato@smile.com,"Av. Atlântica 456, RJ","Seg-Sex 8h-18h","#2980b9","#ecf0f1","Odontologia de excelência","Tratamentos modernos e indolores","Agendar Consulta","Limpeza|Ortodontia|Implantes","dental clinic modern interior",clínica odontológica rj,5521888877777,@smiledentalrj
```

**Campos obrigatórios:** `slug`, `nicho`, `domain`, `business_name`, `phone`, `email`, `address`  
**Separador de serviços:** pipe `|`  
**Codificação:** UTF-8 com BOM (para acentos)

---

## Passos Detalhados

### 1. Preparar o CSV

```bash
cd template-master-v4

# Validar o CSV antes de rodar
python3 -c "
import csv
with open('clients.csv', encoding='utf-8-sig') as f:
    reader = csv.DictReader(f)
    required = ['slug','nicho','domain','business_name','phone','email','address']
    for i, row in enumerate(reader, 1):
        for field in required:
            if not row.get(field):
                print(f'ERRO linha {i}: campo \"{field}\" vazio')
print('CSV válido!')
"
```

### 2. Exportar credenciais

```bash
export CLOUDFLARE_API_TOKEN="{{CF_PAGES_TOKEN}}"
export CLOUDFLARE_ACCOUNT_ID="{{CF_ACCOUNT_ID}}"
export GITHUB_TOKEN="{{GITHUB_TOKEN}}"
export GITHUB_OWNER="reynaldodallin"
export PEXELS_API_KEY="{{PEXELS_API_KEY}}"
```

### 3. Executar o batch-build completo

```bash
python3 batch-build.py \
  --csv clients.csv \
  --output-dir ../batch-output \
  --fetch-images \
  --pexels-key "$PEXELS_API_KEY" \
  --deploy \
  --github-push \
  --github-token "$GITHUB_TOKEN" \
  --github-owner "$GITHUB_OWNER" \
  --cf-token "$CLOUDFLARE_API_TOKEN" \
  --cf-account "$CLOUDFLARE_ACCOUNT_ID" \
  --log batch-build.log
```

**Flags disponíveis:**

| Flag | Descrição |
|------|-----------|
| `--csv FILE` | Arquivo CSV de entrada |
| `--output-dir DIR` | Diretório raiz para os sites gerados |
| `--fetch-images` | Buscar imagens via Pexels automaticamente |
| `--pexels-key KEY` | API key do Pexels |
| `--deploy` | Deploy automático no CF Pages após build |
| `--github-push` | Criar repo e push no GitHub após build |
| `--only-slug SLUG` | Processar apenas um site específico (retry) |
| `--skip-existing` | Pular slugs já deployados |
| `--dry-run` | Executar sem deploy (apenas gerar arquivos) |
| `--log FILE` | Salvar log detalhado em arquivo |
| `--workers N` | Paralelismo (padrão: 3, máx: 5) |

### 4. Monitorar o progresso

```bash
# Em outro terminal, acompanhe o log em tempo real
tail -f batch-build.log | grep -E "(SUCCESS|ERROR|BUILDING|DEPLOYING)"
```

### 5. Verificar resultados

```bash
# Resumo após o batch
python3 batch-build.py --csv clients.csv --report

# Ou manualmente:
grep "SUCCESS" batch-build.log | wc -l   # sites com sucesso
grep "ERROR" batch-build.log             # listar erros
```

### 6. Reprocessar sites com falha

```bash
# Obter lista de slugs com erro
grep "ERROR" batch-build.log | awk '{print $3}' > failed.txt

# Reprocessar cada um individualmente
while IFS= read -r slug; do
  echo "Reprocessando: $slug"
  python3 batch-build.py \
    --csv clients.csv \
    --only-slug "$slug" \
    --fetch-images \
    --pexels-key "$PEXELS_API_KEY" \
    --deploy \
    --github-push \
    --github-token "$GITHUB_TOKEN" \
    --github-owner "$GITHUB_OWNER" \
    --cf-token "$CLOUDFLARE_API_TOKEN" \
    --cf-account "$CLOUDFLARE_ACCOUNT_ID"
done < failed.txt
```

### 7. Configurar DNS em lote

Para cada site deployado, configure o CNAME conforme **PROMPT-CONFIGURAR-DOMINIO.md**.  
O `batch-build.py` com flag `--configure-dns` faz isso automaticamente se o domínio for um subdomínio dos domínios coringa:

```bash
python3 batch-build.py \
  --csv clients.csv \
  --configure-dns \
  --cf-dns-token "{{CF_DNS_TOKEN}}" \
  --cf-account "$CLOUDFLARE_ACCOUNT_ID"
```

---

## Domínios Coringa Disponíveis

```
fond.coffee     ama.cafe     places.guide
ht.tips         hho.expert   saas.tips     waas.tips
```

---

## Resultado Esperado

- Todos os sites do CSV gerados em `../batch-output/<slug>/`
- Repositórios GitHub criados para cada slug
- Deploys ativos em `https://<slug>.pages.dev`
- Log com 100% de entradas `SUCCESS`
- Domínios customizados com DNS propagado

---

## Checklist de Validação

- [ ] CSV validado sem campos obrigatórios vazios
- [ ] Credenciais exportadas como variáveis de ambiente
- [ ] `batch-build.log` mostra zero linhas `ERROR`
- [ ] Contagem de `SUCCESS` = número de linhas no CSV
- [ ] Cada `../batch-output/<slug>/` contém `index.html` e assets
- [ ] Zero placeholders `{{...}}` residuais (amostragem aleatória de 3 sites)
- [ ] Repositórios GitHub visíveis em `github.com/reynaldodallin`
- [ ] Deploys CF Pages visíveis no dashboard Cloudflare
- [ ] DNS propagado para domínios coringa (`dig <slug>.fond.coffee`)
- [ ] SSL ativo em todos os domínios customizados
