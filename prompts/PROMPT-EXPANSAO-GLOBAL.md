# PROMPT-09 — EXPANSÃO GLOBAL: Nova Cidade/País no Directory

**Agente:** Max Computer (Perplexity Computer)
**Data de criação:** 2026-04-19
**Versão:** 1.0
**Categoria:** Engenharia — Directory

---

## 🎯 OBJETIVO

Clonar o directory `dubai.fond.coffee` e adaptá-lo para uma nova cidade/país, realizando i18n completo: tradução de textos, adaptação de moeda, formato de endereço, coordenadas de mapa, imagens regionais e ajustes culturais. Resultado: novo directory funcional em domínio `cidade.dominio`.

**Exemplos de resultado esperado:**
- `tokyo.places.guide` — Guia de locais em Tóquio, Japão
- `paris.ama.cafe` — Directory de cafés em Paris, França
- `bali.ht.tips` — Guia de hotéis em Bali, Indonésia

---

## 📋 CONTEXTO E CREDENCIAIS

| Credencial | Valor |
|---|---|
| CF Account ID | `{{CF_ACCOUNT_ID}}` |
| CF Pages/Workers Token | `{{CF_PAGES_TOKEN}}` |
| CF DNS Token | `{{CF_DNS_TOKEN}}` |
| GitHub Token | `{{GITHUB_TOKEN}}` |
| GitHub Owner | `reynaldodallin` |
| Pexels API Key | `{{PEXELS_API_KEY}}` |

**Repo de origem:** `reynaldodallin/dubai-coffee-rebuild`
**Template base:** `dubai-coffee-rebuild.pages.dev`

### Domínios coringa disponíveis
| Domínio | Nicho sugerido |
|---|---|
| `fond.coffee` | Cafeterias |
| `ama.cafe` | Cafés / Restaurantes |
| `places.guide` | Guia local genérico |
| `ht.tips` | Hotéis / Turismo |
| `hho.expert` | Saúde / Wellness |

---

## ⚠️ PRÉ-REQUISITOS

- [ ] Definir: `CIDADE` (ex.: tokyo), `PAIS` (ex.: Japan), `DOMINIO` (ex.: places.guide), `NICHO` (ex.: restaurants), `IDIOMA_ALVO` (ex.: en/pt/fr/ja)
- [ ] Definir nome do novo projeto CF Pages (ex.: `tokyo-places`)
- [ ] Definir nome do novo repo GitHub (ex.: `tokyo-places-rebuild`)
- [ ] Ter pelo menos 15–25 listings coletados (nome, endereço, lat/lng, categoria, telefone, site)
- [ ] Conhecer a moeda local (ex.: JPY, EUR, BRL) e o formato de endereço do país
- [ ] **NUNCA editar o repo de origem `dubai-coffee-rebuild` diretamente**

---

## 📐 PASSOS DETALHADOS

### PASSO 1 — Clonar o repo de origem localmente

```bash
# Clonar repo base
git clone https://{{GITHUB_TOKEN}}@github.com/reynaldodallin/dubai-coffee-rebuild.git CIDADE-NICHO-rebuild
cd CIDADE-NICHO-rebuild

# Remover remote de origem para não sobrescrever acidentalmente
git remote remove origin
```

### PASSO 2 — Criar novo repo GitHub

```bash
# Criar repo vazio no GitHub
curl -s -X POST https://api.github.com/user/repos \
  -H "Authorization: token {{GITHUB_TOKEN}}" \
  -H "Content-Type: application/json" \
  -d '{"name":"CIDADE-NICHO-rebuild","private":false,"description":"Directory CIDADE - NICHO | TechSites A.I."}'

# Adicionar novo remote e fazer push inicial
git remote add origin https://{{GITHUB_TOKEN}}@github.com/reynaldodallin/CIDADE-NICHO-rebuild.git
git push -u origin main
```

### PASSO 3 — Coletar dados locais dos listings

Montar o arquivo `cafes-data.js` (ou `listings-data.js`) com os dados da nova cidade. Cada objeto deve conter:

```javascript
const LISTINGS_DATA = [
  {
    id: 1,
    name: "Nome do Local",
    slug: "nome-do-local",
    address: "123 Street Name, Bairro, CIDADE",           // formato local
    phone: "+XX XXX XXXX XXXX",                           // DDI local
    website: "https://sitedobusiness.com",
    lat: 35.6762,                                          // coordenadas reais
    lng: 139.6503,
    rating: 4.5,
    reviews: 128,
    category: "categoria-principal",
    tags: ["tag1", "tag2", "tag3"],
    priceRange: "¥¥",                                      // símbolo da moeda local
    image: "assets/images/listings/nome-do-local.webp",
    description: "Descrição do local em idioma alvo.",
    hours: "Seg–Sex: 09:00–18:00"
  }
  // ... repetir para todos os 15–25 listings
];
```

**Formato de endereço por região:**
- Japão: `〒100-0001 Tóquio, Chiyoda, Chome-1-1`
- França: `1 Rue de Rivoli, 75001 Paris`
- Brasil: `Rua das Flores, 100 — Bairro, Cidade — SP, 01234-000`

### PASSO 4 — Buscar imagens regionais via Pexels API

```bash
# Buscar imagens para cada listing (substituir QUERY pelo nome/nicho do local)
curl -s "https://api.pexels.com/v1/search?query=CIDADE+NICHO&per_page=25&orientation=landscape" \
  -H "Authorization: {{PEXELS_API_KEY}}" \
  | python3 -c "import sys,json; [print(p['src']['large']) for p in json.load(sys.stdin)['photos']]"

# Baixar e converter para .webp (uma por listing)
for URL in $LISTA_URLS; do
  wget -q "$URL" -O temp.jpg
  cwebp temp.jpg -o "assets/images/listings/SLUG.webp" -q 80
done

# Imagem hero da cidade
curl -s "https://api.pexels.com/v1/search?query=CIDADE+aerial+cityscape&per_page=1" \
  -H "Authorization: {{PEXELS_API_KEY}}" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['photos'][0]['src']['original'])"
```

### PASSO 5 — Substituições de i18n nos arquivos HTML

Realizar substituições globais em todos os arquivos `.html`. Usar `sed` ou Python para automação:

```bash
# Substituição em massa — adaptar conforme cidade/nicho
find . -name "*.html" -exec sed -i \
  -e 's/Dubai/CIDADE/g' \
  -e 's/dubai/CIDADE_lower/g' \
  -e 's/fond\.coffee/DOMINIO/g' \
  -e 's/dubai-coffee-rebuild/NOVO-PROJETO/g' \
  -e 's/United Arab Emirates/PAIS/g' \
  -e 's/AED/MOEDA/g' \
  -e 's/Coffee/NICHO/g' \
  {} \;
```

**Campos obrigatórios a atualizar em cada `.html`:**
- `<title>`, `<meta name="description">`, `<meta name="keywords">`
- `<meta property="og:title">`, `og:description`, `og:url`, `og:image`
- JSON-LD (`@type`, `name`, `address`, `geo`, `url`)
- Texto do hero section (`h1`, `h2`, subtítulo)
- Footer (cidade, país, email de contato)
- Coordenadas do mapa Leaflet (center: `[lat, lng]`, zoom inicial)
- Links canônicos (`<link rel="canonical">`)

### PASSO 6 — Adaptações culturais específicas

- **Moeda:** Substituir símbolo ($ → ¥, € , R$) e formatação numérica
- **Idioma:** Traduzir labels de UI (`Search`, `Filter`, `Sort by`, `More info`)
- **Mapa:** Ajustar `center` e `zoom` para a cidade-alvo
- **Horários:** Adaptar formato (12h/24h conforme país)
- **Telefone:** Ajustar formato de máscara e DDI
- **Data/hora:** Ajustar locale se necessário no JS

```javascript
// Em app.js — ajustar centro do mapa
const MAP_CENTER = [LAT_CIDADE, LNG_CIDADE];
const MAP_ZOOM = 13;
const CURRENCY_SYMBOL = '¥';
const LOCALE = 'ja-JP';
```

### PASSO 7 — Deploy no Cloudflare Pages

```bash
# Instalar wrangler se necessário
npm install -g wrangler

# Autenticar via token
export CLOUDFLARE_API_TOKEN={{CF_PAGES_TOKEN}}
export CLOUDFLARE_ACCOUNT_ID={{CF_ACCOUNT_ID}}

# Deploy
npx wrangler pages deploy . --project-name="NOVO-PROJETO" --branch=main
```

**URL de preview:** `NOVO-PROJETO.pages.dev`

### PASSO 8 — Push final para GitHub

```bash
git add -A
git commit -m "feat: initial deploy CIDADE NICHO directory v1.0"
git push origin main
```

### PASSO 9 — Configurar domínio customizado via CF DNS API

```bash
# Obter Zone ID do domínio coringa (ex.: places.guide)
ZONE_ID=$(curl -s "https://api.cloudflare.com/client/v4/zones?name=DOMINIO" \
  -H "Authorization: Bearer {{CF_DNS_TOKEN}}" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['result'][0]['id'])")

# Criar registro CNAME: cidade.dominio → NOVO-PROJETO.pages.dev
curl -s -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -H "Authorization: Bearer {{CF_DNS_TOKEN}}" \
  -H "Content-Type: application/json" \
  -d '{"type":"CNAME","name":"CIDADE","content":"NOVO-PROJETO.pages.dev","proxied":true}'

# Adicionar domínio customizado ao CF Pages
curl -s -X POST "https://api.cloudflare.com/client/v4/accounts/{{CF_ACCOUNT_ID}}/pages/projects/NOVO-PROJETO/domains" \
  -H "Authorization: Bearer {{CF_PAGES_TOKEN}}" \
  -H "Content-Type: application/json" \
  -d '{"name":"CIDADE.DOMINIO"}'
```

---

## ✅ RESULTADO ESPERADO

- Site `CIDADE.DOMINIO` ao vivo com:
  - 35 páginas HTML estáticas (index, listings, blog, contact, categorias, listings individuais)
  - 15–25 listings com dados reais da cidade
  - Imagens regionais via Pexels (1 por listing + hero)
  - Mapa Leaflet centrado na cidade correta
  - Textos traduzidos / adaptados culturalmente
  - SEO completo (meta, OG, JSON-LD)
  - Dark mode, mobile-first, filtros e busca funcionando
  - 6 slots de anúncio presentes

---

## 🔎 CHECKLIST DE VALIDAÇÃO

- [ ] `CIDADE.DOMINIO` carrega sem erros 404/500
- [ ] Título e meta description contêm o nome da nova cidade
- [ ] Mapa centralizado nas coordenadas corretas (verificar visualmente)
- [ ] Moeda correta exibida nos cards (¥, €, R$, etc.)
- [ ] Imagens carregando (nenhum ícone quebrado)
- [ ] Filtros e busca funcionando em desktop e mobile
- [ ] Dark mode alternando corretamente
- [ ] JSON-LD válido (testar em schema.org/validator)
- [ ] Canonical URL aponta para `CIDADE.DOMINIO`, não para dubai.fond.coffee
- [ ] Nenhuma referência a "Dubai" ou "fond.coffee" nos textos visíveis
- [ ] Repo GitHub criado com commit inicial
- [ ] CF Pages project ativo e deploy bem-sucedido
- [ ] CNAME propagado (verificar com `dig CIDADE.DOMINIO`)
