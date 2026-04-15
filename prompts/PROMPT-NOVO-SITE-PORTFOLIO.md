# PROMPT-NOVO-SITE-PORTFOLIO.md
## Criar Novo Site de Portfolio para Cliente — Template Master V4.1

**Objetivo:** Gerar um site de portfolio profissional para um cliente usando o Template Master V4.1 com `build.py`. O template suporta ~400 placeholders, ~330 keys de configuração e 10 nichos diferentes.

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

## Nichos Disponíveis

| Nicho          | Config JSON             | Descrição                       |
|----------------|-------------------------|---------------------------------|
| `coffee`       | `configs/coffee.json`   | Cafeterias e coffee shops        |
| `dental`       | `configs/dental.json`   | Clínicas odontológicas           |
| `restaurant`   | `configs/restaurant.json` | Restaurantes                   |
| `realestate`   | `configs/realestate.json` | Imobiliárias                   |
| `lawfirm`      | `configs/lawfirm.json`  | Escritórios de advocacia         |
| `gym`          | `configs/gym.json`      | Academias e fitness              |
| `agency`       | `configs/agency.json`   | Agências criativas/marketing     |
| `hotel`        | `configs/hotel.json`    | Hotéis e pousadas                |
| `wedding`      | `configs/wedding.json`  | Casamentos e eventos             |
| `photography`  | `configs/photography.json` | Fotografia profissional        |

---

## Pré-requisitos

- Repositório `template-master-v4` clonado localmente
- Python 3.9+ com dependências: `pip install -r requirements.txt`
- Node.js 18+ e `wrangler` CLI
- Dados do cliente em mãos (nome, endereço, telefone, cores, serviços, etc.)
- Domínio ou subdomínio definido para o cliente

---

## Regra Crítica

> **NUNCA criar CSS, JS ou HTML do zero.**  
> Use exclusivamente os templates em `configs/*.json` + `build.py`.  
> Problema no build? Crie nova pasta limpa e recomece — jamais edite arquivos de template corrompidos in-place.

---

## Passos Detalhados

### 1. Clonar o Template Master V4.1

```bash
git clone https://{{GITHUB_TOKEN}}@github.com/reynaldodallin/template-master-v4.git
cd template-master-v4
pip install -r requirements.txt
```

### 2. Selecionar o nicho e copiar o config

Defina as variáveis do projeto:

```bash
NICHO="restaurant"           # escolha um dos 10 nichos
CLIENTE_SLUG="restaurante-bella-vista"
CONFIG_FILE="configs/$NICHO.json"
OUTPUT_DIR="../sites/$CLIENTE_SLUG"
```

Copie o arquivo de config para edição:

```bash
cp $CONFIG_FILE configs/${CLIENTE_SLUG}.json
```

### 3. Preencher os dados do cliente no JSON

Abra `configs/${CLIENTE_SLUG}.json` e preencha **todas** as keys. Estrutura principal:

```json
{
  "site": {
    "slug": "restaurante-bella-vista",
    "domain": "bellavista.fond.coffee",
    "lang": "pt-BR",
    "title": "Restaurante Bella Vista",
    "description": "Culinária italiana autêntica no coração de São Paulo.",
    "primary_color": "#c0392b",
    "secondary_color": "#2c3e50",
    "font_heading": "Playfair Display",
    "font_body": "Lato"
  },
  "business": {
    "name": "Restaurante Bella Vista",
    "tagline": "Sabor autêntico, experiência inesquecível",
    "phone": "+55 11 9999-8888",
    "email": "contato@bellavista.com.br",
    "address": "Rua das Flores, 123 — Jardins, São Paulo/SP",
    "hours": "Ter–Dom: 12h às 23h",
    "google_maps_embed": "URL_DO_EMBED",
    "whatsapp": "5511999998888",
    "instagram": "@bellavistasp",
    "facebook": "bellavistarestaurante"
  },
  "hero": {
    "headline": "A melhor experiência italiana de SP",
    "subheadline": "Pratos artesanais, vinhos selecionados e ambiente aconchegante",
    "cta_text": "Fazer Reserva",
    "cta_url": "#contato",
    "image_query": "italian restaurant elegant interior"
  },
  "services": [
    {"name": "Almoço", "description": "Cardápio executivo de terça a sexta", "icon": "utensils"},
    {"name": "Jantar", "description": "Menu completo com sobremesas artesanais", "icon": "moon"},
    {"name": "Eventos", "description": "Espaço privativo para até 40 pessoas", "icon": "users"}
  ],
  "gallery_query": "italian restaurant food pasta wine",
  "gallery_count": 8,
  "testimonials": [
    {"name": "Ana Paula", "text": "Melhor risoto da cidade!", "rating": 5},
    {"name": "Carlos M.", "text": "Ambiente perfeito para ocasiões especiais.", "rating": 5}
  ],
  "seo": {
    "keywords": "restaurante italiano são paulo, comida italiana jardins, jantar romântico sp",
    "og_image_query": "elegant italian restaurant entrance",
    "schema_type": "Restaurant"
  },
  "pexels_api_key": "{{PEXELS_API_KEY}}"
}
```

> Preencha **todas** as ~330 keys disponíveis no JSON. Deixar keys vazias gera placeholders visíveis no site.

### 4. Executar o build

```bash
python3 build.py \
  --config configs/${CLIENTE_SLUG}.json \
  --output $OUTPUT_DIR \
  --fetch-images \
  --pexels-key "{{PEXELS_API_KEY}}"
```

O build irá:
- Substituir os ~400 placeholders nos templates HTML/CSS/JS
- Baixar imagens via Pexels automaticamente
- Gerar `index.html`, páginas de serviços e página de contato
- Criar `sitemap.xml` e `robots.txt`
- Minificar CSS e JS

### 5. Inspecionar o resultado do build

```bash
cd $OUTPUT_DIR
# Verificar se não há placeholders residuais
grep -r "{{" . --include="*.html" | wc -l   # Deve ser 0
grep -r "{{" . --include="*.js" | wc -l     # Deve ser 0

# Abrir preview local
python3 -m http.server 8080
# Acesse http://localhost:8080 e valide visualmente
```

### 6. Criar repositório GitHub e fazer push

```bash
cd $OUTPUT_DIR

curl -X POST \
  -H "Authorization: token {{GITHUB_TOKEN}}" \
  -H "Accept: application/vnd.github.v3+json" \
  https://api.github.com/user/repos \
  -d "{\"name\":\"$CLIENTE_SLUG\",\"private\":false}"

git init
git remote add origin https://{{GITHUB_TOKEN}}@github.com/reynaldodallin/$CLIENTE_SLUG.git
git add -A
git commit -m "feat: site $CLIENTE_SLUG — nicho $NICHO"
git push -u origin main
```

### 7. Deploy no Cloudflare Pages

```bash
export CLOUDFLARE_API_TOKEN="{{CF_PAGES_TOKEN}}"
export CLOUDFLARE_ACCOUNT_ID="{{CF_ACCOUNT_ID}}"

npx wrangler pages deploy . --project-name="$CLIENTE_SLUG"
```

### 8. Configurar domínio customizado

Siga o **PROMPT-CONFIGURAR-DOMINIO.md** para configurar o CNAME no CF DNS e vincular ao CF Pages.

---

## Resultado Esperado

- Site completo gerado em `$OUTPUT_DIR` sem placeholders visíveis
- Repositório GitHub com código-fonte versionado
- Deploy ativo em `https://$CLIENTE_SLUG.pages.dev`
- Domínio customizado funcionando com SSL
- Imagens do Pexels integradas (hero, galeria, serviços)
- SEO completo: meta tags, OG tags, JSON-LD, sitemap.xml

---

## Checklist de Validação

- [ ] JSON preenchido com todas as keys (zero campos vazios)
- [ ] `build.py` concluiu sem erros
- [ ] Zero placeholders `{{...}}` residuais nos HTMLs
- [ ] Imagens Pexels baixadas e referenciadas corretamente
- [ ] Preview local funcionando em http://localhost:8080
- [ ] `sitemap.xml` e `robots.txt` presentes
- [ ] Push GitHub confirmado
- [ ] `wrangler pages deploy` retornou `success`
- [ ] Domínio customizado com SSL ativo (verificar cadeado)
- [ ] Google PageSpeed Insights > 85 (mobile e desktop)
- [ ] JSON-LD válido em https://search.google.com/test/rich-results
