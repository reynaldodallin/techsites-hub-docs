# Procedimento: Duplicação de Directory
### TechSites A.I. · Caso de Referência: Dubai Coffee Directory · v1.0

---

## Índice

1. [Pré-requisitos](#1-pré-requisitos)
2. [Clonar o Template Base](#2-clonar-o-template-base)
3. [Coletar Dados de Listagens](#3-coletar-dados-de-listagens)
4. [Formatar Dados para cafes-data.js](#4-formatar-dados-para-cafes-datajs)
5. [Substituir Imagens via Pexels API](#5-substituir-imagens-via-pexels-api)
6. [Atualizar Textos nas Páginas HTML](#6-atualizar-textos-nas-páginas-html)
7. [Atualizar Meta Tags, OG Tags e JSON-LD](#7-atualizar-meta-tags-og-tags-e-json-ld)
8. [Deploy no Cloudflare Pages](#8-deploy-no-cloudflare-pages)
9. [Push para o GitHub](#9-push-para-o-github)
10. [Configurar DNS](#10-configurar-dns)
11. [Checklist de QA](#11-checklist-de-qa)
12. [Domínios Coringa Disponíveis](#12-domínios-coringa-disponíveis)
13. [Apêndices](#13-apêndices)

---

## 1. Pré-requisitos

### 1.1 Tokens e credenciais necessários

Antes de iniciar, confirme que você tem acesso a todos os itens abaixo:

| Item | Onde obter | Variável de ambiente |
|---|---|---|
| CF API Token (Pages:Edit) | Cloudflare Dashboard → My Profile → API Tokens | `CF_API_TOKEN` |
| CF Account ID | Cloudflare Dashboard → sidebar direita | `CF_ACCOUNT_ID` |
| GitHub Personal Access Token | GitHub → Settings → Developer Settings → PAT | `GITHUB_TOKEN` |
| Pexels API Key | pexels.com/api | `PEXELS_API_KEY` |

### 1.2 Ferramentas locais

```bash
# Verificar se as ferramentas estão instaladas
node --version        # Requer >= 18.0.0
npm --version         # Requer >= 9.0.0
git --version         # Qualquer versão recente
npx wrangler --version # Requer >= 3.0.0

# Instalar Wrangler se necessário
npm install -g wrangler
```

### 1.3 Estrutura do template de referência (Dubai Coffee)

O projeto `dubai.fond.coffee` tem a seguinte estrutura que será replicada:

```
dubai-coffee-rebuild/
├── index.html                    # Homepage
├── listings.html                 # Página de listagens (todas)
├── blog.html                     # Blog
├── contact.html                  # Contato
├── categories/
│   ├── specialty.html
│   ├── roasters.html
│   ├── brunch.html
│   └── hidden-gems.html
├── listings/
│   ├── [slug-cafe-01].html       # 25 páginas individuais de listing
│   ├── [slug-cafe-02].html
│   └── ... (25 total)
├── premium/
│   └── [slug-cafe-premium].html  # 1 listing premium
├── assets/
│   ├── css/
│   │   └── style.css             # Design system completo
│   ├── js/
│   │   ├── app.js                # Lógica principal
│   │   └── cafes-data.js         # Array de dados dos cafés
│   └── images/
│       ├── listings/             # Imagens .webp dos cafés
│       └── hero/                 # Imagem hero da homepage
└── sitemap.xml
```

**Total: 35 páginas HTML** (1 index + 1 listings + 1 blog + 1 contact + 4 categorias + 25 listings + 1 premium + 1 sitemap)

---

## 2. Clonar o Template Base

### 2.1 Clonar o repositório de referência

```bash
# Clonar o Dubai Coffee como template
git clone https://github.com/reynaldodallin/dubai-coffee-rebuild.git NOVA-CIDADE-rebuild
cd NOVA-CIDADE-rebuild

# Desconectar do repositório original
rm -rf .git
git init
git add .
git commit -m "chore: initial clone from dubai-coffee-rebuild template"
```

### 2.2 Substituir ocorrências do nome da cidade no nível de arquivos

```bash
# Verificar quantas ocorrências existem antes de substituir
grep -r "Dubai" . --include="*.html" | wc -l
grep -r "dubai" . --include="*.html" | wc -l
grep -r "Dubai" . --include="*.js" | wc -l

# Substituição em massa (exemplo: Dubai → Milan)
# macOS:
find . -name "*.html" -exec sed -i '' 's/Dubai/Milan/g; s/dubai/milan/g' {} +
find . -name "*.js" -exec sed -i '' 's/Dubai/Milan/g; s/dubai/milan/g' {} +
find . -name "*.css" -exec sed -i '' 's/Dubai/Milan/g; s/dubai/milan/g' {} +

# Linux:
find . -name "*.html" -exec sed -i 's/Dubai/Milan/g; s/dubai/milan/g' {} +
find . -name "*.js" -exec sed -i 's/Dubai/Milan/g; s/dubai/milan/g' {} +
find . -name "*.css" -exec sed -i 's/Dubai/Milan/g; s/dubai/milan/g' {} +
```

> **Atenção:** Faça a substituição do nome específico **antes** de popular os dados, para não sobrescrever nomes de cafés ou descrições que possam conter a palavra.

### 2.3 Renomear arquivos de listing

Os 25 arquivos em `listings/` têm slugs baseados em nomes de cafés de Dubai. Renomeie-os para os slugs da nova cidade:

```bash
# Exemplo de script de renomeação
cd listings/
for f in *.html; do
  echo "Arquivo a renomear: $f"
done

# Renomear manualmente ou via script após definir os slugs da nova cidade
mv al-serkal-coffee.html puro-bar.html
mv black-coffee-dubai.html orsonero.html
# ... continuar para todos os 25
```

---

## 3. Coletar Dados de Listagens

### 3.1 Fontes recomendadas

Para garantir dados precisos e atualizados, use as seguintes fontes em ordem de prioridade:

| Fonte | Tipo de dado | Confiabilidade |
|---|---|---|
| Google Places API | Endereço, rating, reviews, coordenadas, horários | Alta |
| TechProspect (interno) | Compilação pré-processada de Places + enriquecimento | Alta |
| Tripadvisor | Reviews, fotos, categorias | Média |
| Pesquisa manual | Descrições longas, história, especialidades | Alta (humano) |
| OpenStreetMap Nominatim | Coordenadas (fallback gratuito) | Média |

### 3.2 Google Places API — Busca por categoria

```bash
# Buscar cafés em uma cidade
curl "https://maps.googleapis.com/maps/api/place/textsearch/json\
?query=specialty+coffee+Milan\
&type=cafe\
&key=${GOOGLE_PLACES_API_KEY}" | jq '.results[] | {
  name: .name,
  address: .formatted_address,
  rating: .rating,
  reviews: .user_ratings_total,
  lat: .geometry.location.lat,
  lng: .geometry.location.lng,
  place_id: .place_id
}'
```

### 3.3 TechProspect — Exportar listagens

Se o projeto já foi processado pelo TechProspect:

```bash
# Exportar para JSON
techprospect export --city "Milan" --category "coffee" --format json \
  --output milan-cafes-raw.json

# Verificar quantidade de registros
cat milan-cafes-raw.json | jq '. | length'
```

### 3.4 Quantidade mínima de dados necessários

- **Mínimo absoluto:** 15 cafés (para ter listagens suficientes)
- **Recomendado:** 25 cafés (padrão do template Dubai)
- **Dados obrigatórios por café:** nome, endereço, rating, lat, lng, slug
- **Dados recomendados:** reviews count, tags/categorias, descrição curta, horários

---

## 4. Formatar Dados para cafes-data.js

### 4.1 Schema completo do array

Cada item do `CAFES_DATA` segue esta estrutura:

```javascript
// assets/js/cafes-data.js
const CAFES_DATA = [
  {
    // Identificação
    id: 1,                              // Integer sequencial, começa em 1
    slug: "puro-bar",                   // kebab-case, URL-friendly, sem espaços
    name: "Puro Bar",                   // Nome exibido nas páginas
    
    // Localização
    address: "Via Brera 12, Milan",    // Endereço completo
    neighborhood: "Brera",              // Bairro/distrito
    city: "Milan",                      // Cidade
    country: "Italy",                   // País
    lat: 45.4723,                       // Latitude (decimal, 4 casas)
    lng: 9.1876,                        // Longitude (decimal, 4 casas)
    
    // Avaliações
    rating: 4.7,                        // Float de 1.0 a 5.0
    reviews: 342,                       // Integer, total de avaliações
    priceRange: "$$",                   // $, $$, $$$, $$$$
    
    // Classificação
    category: "specialty",             // specialty | roasters | brunch | hidden-gems
    tags: ["espresso", "flat-white", "brunch", "wifi"],  // Array de strings
    featured: false,                    // true apenas para o listing premium
    premium: false,                     // true apenas para o listing premium
    
    // Conteúdo
    shortDescription: "Café de especialidade no coração do Brera com espressos premiados.",
    longDescription: "Texto mais longo (2-3 parágrafos) para a página individual do listing.",
    openingHours: {
      monday: "07:00 - 20:00",
      tuesday: "07:00 - 20:00",
      wednesday: "07:00 - 20:00",
      thursday: "07:00 - 20:00",
      friday: "07:00 - 22:00",
      saturday: "08:00 - 22:00",
      sunday: "09:00 - 19:00"
    },
    
    // Mídia
    image: "assets/images/listings/puro-bar.webp",   // Caminho relativo
    heroImage: null,                    // null para listings regulares
    
    // Contato
    website: "https://purobar.it",
    phone: "+39 02 1234 5678",
    instagram: "@purobar.milan",
    
    // Metadados SEO
    metaTitle: "Puro Bar — Specialty Coffee in Brera, Milan",
    metaDescription: "Visit Puro Bar in Brera, Milan. Award-winning espressos, flat whites, and weekend brunch. Rating 4.7/5 from 342 reviews.",
  },
  // ... mais 24 itens
];
```

### 4.2 Validar o arquivo após preenchimento

```bash
# Verificar sintaxe JavaScript
node -e "
const CAFES_DATA = require('./assets/js/cafes-data.js');
console.log('Total de cafés:', CAFES_DATA.length);
console.log('Campos por café:', Object.keys(CAFES_DATA[0]).join(', '));

// Verificar slugs únicos
const slugs = CAFES_DATA.map(c => c.slug);
const unique = new Set(slugs);
if (slugs.length !== unique.size) {
  console.error('ERRO: Slugs duplicados detectados!');
} else {
  console.log('Slugs: OK (todos únicos)');
}
"
```

### 4.3 Gerar slugs automaticamente

```javascript
// Script auxiliar para gerar slugs a partir do nome
function generateSlug(name) {
  return name
    .toLowerCase()
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '') // Remove acentos
    .replace(/[^a-z0-9\s-]/g, '')    // Remove caracteres especiais
    .replace(/\s+/g, '-')            // Espaços viram hífens
    .replace(/-+/g, '-')             // Múltiplos hífens viram um
    .trim();
}

// Exemplos:
generateSlug("Caffè Brera")       // → "caffe-brera"
generateSlug("L'Orso Coffee & Co") // → "lorso-coffee-co"
```

---

## 5. Substituir Imagens via Pexels API

### 5.1 Buscar imagens por café individualmente

```bash
# Buscar imagem para um café específico
curl "https://api.pexels.com/v1/search?query=specialty+coffee+cafe+interior&per_page=3&orientation=landscape" \
  -H "Authorization: ${PEXELS_API_KEY}" | jq '.photos[] | {id: .id, url: .src.large2x}'
```

### 5.2 Usar o flag --fetch-images do CLI interno

O CLI da TechSites tem um comando específico para buscar e baixar imagens em lote:

```bash
# Baixar imagens para todos os cafés baseado nos slugs em cafes-data.js
npx techsites-cli fetch-images \
  --data assets/js/cafes-data.js \
  --output assets/images/listings/ \
  --pexels-key "${PEXELS_API_KEY}" \
  --query-template "{name} coffee cafe interior" \
  --format webp \
  --width 800 \
  --height 600

# Flags disponíveis:
#   --fetch-images        Ativa o modo de busca (obrigatório)
#   --pexels-key KEY      API key do Pexels
#   --query-template      Template de busca (usa {name}, {city}, {category})
#   --format              webp (padrão) | jpg | png
#   --width, --height     Dimensões alvo para otimização
#   --overwrite           Sobrescreve imagens existentes
#   --dry-run             Simula sem baixar
```

### 5.3 Baixar imagem hero da homepage

```bash
# Buscar foto panorâmica da cidade
curl "https://api.pexels.com/v1/search?query=Milan+cityscape+aerial&per_page=5&orientation=landscape" \
  -H "Authorization: ${PEXELS_API_KEY}" | jq '.photos[0].src.original'

# Baixar e converter para webp
curl -o assets/images/hero/hero-raw.jpg "URL_DA_FOTO_AQUI"
cwebp -q 85 assets/images/hero/hero-raw.jpg -o assets/images/hero/hero.webp
rm assets/images/hero/hero-raw.jpg
```

### 5.4 Otimizar todas as imagens

```bash
# Instalar cwebp se necessário
apt-get install -y webp  # Linux
brew install webp        # macOS

# Converter e otimizar toda a pasta de listings
for img in assets/images/listings/*.jpg; do
  slug=$(basename "$img" .jpg)
  cwebp -q 82 "$img" -o "assets/images/listings/${slug}.webp"
  rm "$img"
done

# Verificar tamanho médio resultante
du -sh assets/images/listings/*.webp | awk '{sum+=$1} END {print "Total:", sum, "KB"}'
```

---

## 6. Atualizar Textos nas Páginas HTML

### 6.1 Variáveis globais a substituir em todas as páginas

Execute o script abaixo substituindo pelos valores da nova cidade:

```bash
# Definir variáveis
OLD_CITY="Dubai"
NEW_CITY="Milan"
OLD_COUNTRY="UAE"
NEW_COUNTRY="Italy"
OLD_CURRENCY="AED"
NEW_CURRENCY="EUR"
OLD_DOMAIN="dubai.fond.coffee"
NEW_DOMAIN="milan.fond.coffee"
OLD_REPO="dubai-coffee-rebuild"
NEW_REPO="milan-coffee-rebuild"

# Executar substituição
find . -name "*.html" | xargs sed -i \
  "s/${OLD_CITY}/${NEW_CITY}/g; \
   s/${OLD_COUNTRY}/${NEW_COUNTRY}/g; \
   s/${OLD_CURRENCY}/${NEW_CURRENCY}/g; \
   s/${OLD_DOMAIN}/${NEW_DOMAIN}/g; \
   s/${OLD_REPO}/${NEW_REPO}/g"
```

### 6.2 Atualizar coordenadas no JavaScript

No `app.js`, a posição inicial do mapa Leaflet é hardcoded:

```javascript
// ANTES (Dubai):
const map = L.map('map').setView([25.2048, 55.2708], 12);

// DEPOIS (Milan):
const map = L.map('map').setView([45.4654, 9.1859], 13);
// Nota: zoom 13 funciona melhor para cidades europeias mais compactas
```

### 6.3 Atualizar páginas de listing individualmente

Para cada um dos 25 arquivos em `listings/`, verificar e atualizar:

- Título `<h1>` com nome do café
- Endereço, bairro, cidade
- Rating e número de reviews
- Descrição curta e longa
- Horários de funcionamento
- Tags/categorias
- Coordenadas no mapa individual (`L.marker([lat, lng])`)
- Link do website e telefone
- Caminho da imagem principal (`<img src="...">`)

```bash
# Verificar se alguma página ainda menciona o nome de um café de Dubai
grep -r "Al Serkal\|Black Coffee Dubai\|%Arabica" listings/ --include="*.html"
# Resultado esperado: nenhuma ocorrência após atualização completa
```

### 6.4 Atualizar página de categorias

Cada uma das 4 páginas de categoria (`specialty.html`, `roasters.html`, `brunch.html`, `hidden-gems.html`) tem:

- Hero título e subtítulo
- Descrição da categoria no contexto da cidade
- Filtro JS que referencia `category` no `CAFES_DATA` — não precisa mudar se o schema for mantido

---

## 7. Atualizar Meta Tags, OG Tags e JSON-LD

### 7.1 Template de meta tags por página

Cada página HTML deve ter o seguinte bloco no `<head>`:

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  
  <!-- SEO básico -->
  <title>Puro Bar — Specialty Coffee in Brera, Milan | Milan Coffee Directory</title>
  <meta name="description" content="Visit Puro Bar in Brera, Milan. Award-winning espressos and flat whites. Rating 4.7/5 from 342 reviews.">
  <link rel="canonical" href="https://milan.fond.coffee/listings/puro-bar.html">
  
  <!-- Open Graph -->
  <meta property="og:type" content="place">
  <meta property="og:title" content="Puro Bar — Specialty Coffee in Brera, Milan">
  <meta property="og:description" content="Visit Puro Bar in Brera, Milan. Award-winning espressos and flat whites. Rating 4.7/5 from 342 reviews.">
  <meta property="og:image" content="https://milan.fond.coffee/assets/images/listings/puro-bar.webp">
  <meta property="og:url" content="https://milan.fond.coffee/listings/puro-bar.html">
  <meta property="og:site_name" content="Milan Coffee Directory">
  
  <!-- Twitter Card -->
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Puro Bar — Milan Coffee Directory">
  <meta name="twitter:image" content="https://milan.fond.coffee/assets/images/listings/puro-bar.webp">
  
  <!-- TechSites Editor -->
  <meta name="ts-site-id" content="milan-coffee-rebuild">
  
  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
</head>
```

### 7.2 JSON-LD para listings individuais

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "CafeOrCoffeeShop",
  "name": "Puro Bar",
  "description": "Café de especialidade no coração do Brera com espressos premiados.",
  "url": "https://milan.fond.coffee/listings/puro-bar.html",
  "telephone": "+39 02 1234 5678",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Via Brera 12",
    "addressLocality": "Milan",
    "addressCountry": "IT"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 45.4723,
    "longitude": 9.1876
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.7",
    "reviewCount": "342"
  },
  "image": "https://milan.fond.coffee/assets/images/listings/puro-bar.webp",
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday"],
      "opens": "07:00",
      "closes": "20:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Friday", "Saturday"],
      "opens": "07:00",
      "closes": "22:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": "Sunday",
      "opens": "09:00",
      "closes": "19:00"
    }
  ]
}
</script>
```

### 7.3 JSON-LD para a homepage

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Milan Coffee Directory",
  "url": "https://milan.fond.coffee",
  "description": "The definitive guide to specialty coffee in Milan.",
  "potentialAction": {
    "@type": "SearchAction",
    "target": "https://milan.fond.coffee/listings.html?q={search_term_string}",
    "query-input": "required name=search_term_string"
  }
}
</script>
```

---

## 8. Deploy no Cloudflare Pages

### 8.1 Criar o projeto no CF Pages (primeira vez)

```bash
# Autenticar no Wrangler
npx wrangler login

# Criar projeto no CF Pages
npx wrangler pages project create milan-coffee-rebuild \
  --production-branch main

# Confirmar criação
npx wrangler pages project list | grep milan
```

### 8.2 Deploy via Direct Upload

```bash
# Deploy do diretório atual para o projeto CF Pages
npx wrangler pages deploy . \
  --project-name="milan-coffee-rebuild" \
  --branch="main" \
  --commit-message="Initial deploy - Milan Coffee Directory"

# Output esperado:
# ✓ Uploading 35 files...
# ✓ Deployment complete!
# 🌎 https://milan-coffee-rebuild.pages.dev
```

### 8.3 Verificar deployment

```bash
# Listar deployments recentes
npx wrangler pages deployment list --project-name="milan-coffee-rebuild"

# Testar a URL do deployment
curl -I https://milan-coffee-rebuild.pages.dev
# Deve retornar HTTP/2 200
```

### 8.4 Configurar custom domain no CF Pages

```bash
# Via Wrangler (alternativa ao Dashboard)
npx wrangler pages domain add milan.fond.coffee \
  --project-name="milan-coffee-rebuild"
```

---

## 9. Push para o GitHub

### 9.1 Criar repositório no GitHub

```bash
# Via GitHub CLI (gh)
gh repo create reynaldodallin/milan-coffee-rebuild \
  --public \
  --description "Milan Coffee Directory - Static site on Cloudflare Pages"

# Alternativa: criar pelo GitHub.com e copiar a URL SSH/HTTPS
```

### 9.2 Fazer push inicial

```bash
cd milan-coffee-rebuild/

# Configurar remote
git remote add origin https://github.com/reynaldodallin/milan-coffee-rebuild.git

# Push inicial
git push -u origin main

# Verificar
git log --oneline -5
```

### 9.3 Desabilitar build automático do CF Pages

Como o deploy é feito via Direct Upload (passo 8), o build automático do GitHub webhook deve ser desabilitado para evitar builds desnecessários:

1. CF Dashboard → Pages → `milan-coffee-rebuild` → Settings → Builds & Deployments
2. Desativar: "Enable automatic production deployments"
3. Manter ativo apenas "Preview deployments" (opcional)

---

## 10. Configurar DNS

### 10.1 Adicionar CNAME via CF DNS API

```bash
# Adicionar CNAME: milan.fond.coffee → milan-coffee-rebuild.pages.dev
curl -X POST "https://api.cloudflare.com/client/v4/zones/${ZONE_ID_FOND_COFFEE}/dns_records" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data '{
    "type": "CNAME",
    "name": "milan",
    "content": "milan-coffee-rebuild.pages.dev",
    "ttl": 1,
    "proxied": true
  }' | jq '.success, .result.id'
```

### 10.2 Obter ZONE_ID do domínio

```bash
# Buscar Zone ID para fond.coffee
curl "https://api.cloudflare.com/client/v4/zones?name=fond.coffee" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" | jq '.result[0].id'
```

### 10.3 Verificar propagação do DNS

```bash
# Verificar resolução
dig milan.fond.coffee CNAME +short
# Deve retornar: milan-coffee-rebuild.pages.dev.

# Testar HTTPS
curl -I https://milan.fond.coffee
# Deve retornar: HTTP/2 200
# Deve ter header: cf-ray: (CF serving)
```

### 10.4 Verificar certificado SSL

O CF Pages provisiona automaticamente um certificado SSL via Let's Encrypt para custom domains. A emissão pode levar até 24 horas na primeira vez.

```bash
# Verificar certificado
echo | openssl s_client -connect milan.fond.coffee:443 -servername milan.fond.coffee 2>/dev/null \
  | openssl x509 -noout -dates
```

---

## 11. Checklist de QA Completo

### 11.1 Desktop (1920×1080 e 1440×900)

- [ ] Homepage carrega sem erros no console (F12 → Console)
- [ ] Mapa Leaflet renderiza com marcadores de todos os 25 cafés
- [ ] Filtro por categoria funciona (specialty, roasters, brunch, hidden-gems)
- [ ] Busca por texto filtra as listagens em tempo real
- [ ] Paginação funciona (se houver mais de X listagens por página)
- [ ] Tema dark/light alterna corretamente (botão de tema)
- [ ] Links de listagens individuais funcionam (amostrar 5 aleatórios)
- [ ] Páginas de categoria exibem apenas cafés da categoria correta
- [ ] Ícones Lucide carregam (nenhum quadrado em branco)
- [ ] Fontes Playfair Display e Inter carregam (verificar no DevTools → Network → Fonts)
- [ ] Nenhum link quebrado (usar ferramenta `broken-link-checker` ou Screaming Frog)

### 11.2 Mobile (375×812 — iPhone SE/X)

- [ ] Navigation hamburger abre/fecha corretamente
- [ ] Cards de listing empilham em coluna única
- [ ] Mapa é usável no touch (zoom, pan)
- [ ] Texto não está cortado (overflow horizontal ausente)
- [ ] Botões têm área de toque >= 44×44px
- [ ] Imagens de listing carregam em tamanho apropriado
- [ ] Formulário de contato é preenchível sem zoom forçado

### 11.3 Landscape mobile (812×375)

- [ ] Layout adapta para 2 colunas ou mantém 1 coluna legível
- [ ] Mapa não ocupa toda a tela
- [ ] Navigation não bloqueia conteúdo

### 11.4 SEO e performance

- [ ] `<title>` único em todas as 35 páginas
- [ ] `<meta name="description">` presente em todas as páginas
- [ ] `<link rel="canonical">` correto em todas as páginas
- [ ] JSON-LD válido (testar em schema.org/SchemaApp ou Google Rich Results Test)
- [ ] OG image carrega ao colar URL no Telegram ou WhatsApp
- [ ] Lighthouse Performance >= 85 na homepage
- [ ] Todas as imagens têm `alt` text preenchido
- [ ] `sitemap.xml` atualizado com todas as 35 URLs

### 11.5 Checklist pós-DNS

- [ ] `https://milan.fond.coffee` → status 200
- [ ] `http://milan.fond.coffee` → redireciona para HTTPS (301)
- [ ] `www.milan.fond.coffee` → deve redirecionar ou retornar 200 (conforme configurado)
- [ ] Certificado SSL válido (cadeado verde no browser)
- [ ] CF Ray header presente (confirma que CF está servindo)

---

## 12. Domínios Coringa Disponíveis

Os seguintes domínios estão disponíveis para criar subdomínios de novos directories:

| Domínio | Estilo | Melhor para |
|---|---|---|
| `fond.coffee` | Café / lifestyle | Coffee directories (padrão atual) |
| `ama.cafe` | Café / moderno | Coffee, brunch, bakery |
| `places.guide` | Genérico / guia | Qualquer tipo de directory local |
| `ht.tips` | Tips / recomendações | Restaurants, bars, atividades |
| `hho.expert` | Expert / autoridade | Nichos especializados |
| `saas.tips` | Tech / SaaS | Directories de ferramentas e software |
| `waas.tips` | Tech / "Where as a Service" | Directories de locais e serviços |

### 12.1 Padrão de nomenclatura recomendado

```
{cidade}.{dominio}

Exemplos:
  milan.fond.coffee
  tokyo.ama.cafe
  lisbon.places.guide
  barcelona.ht.tips
  berlin.fond.coffee
```

### 12.2 Criar novo subdomínio

```bash
# Substituir ZONA_ID pelo ID do domínio desejado
# Substituir SUBDOMINIO pela cidade em lowercase
# Substituir PROJETO pelo nome do CF Pages project

curl -X POST "https://api.cloudflare.com/client/v4/zones/{ZONA_ID}/dns_records" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data '{
    "type": "CNAME",
    "name": "{SUBDOMINIO}",
    "content": "{PROJETO}.pages.dev",
    "ttl": 1,
    "proxied": true
  }'
```

---

## 13. Apêndices

### Apêndice A — Referência rápida do projeto Dubai (template)

| Campo | Valor |
|---|---|
| GitHub | `reynaldodallin/dubai-coffee-rebuild` |
| CF Pages project | `dubai-coffee-rebuild` |
| Domain | `dubai.fond.coffee` |
| Páginas totais | 35 |
| Cafés no CAFES_DATA | 25 |
| CSS principal | `assets/css/style.css` |
| JS principal | `assets/js/app.js` |
| Dados | `assets/js/cafes-data.js` |
| Mapa | Leaflet.js + OpenStreetMap |
| Fontes | Playfair Display + Inter (Google Fonts) |
| Ícones | Lucide Icons |
| Imagens | `.webp`, 800×600, Pexels API |

### Apêndice B — Variáveis de ambiente necessárias

```bash
# Arquivo .env (nunca commitar no Git)
CF_API_TOKEN=seu_token_cf_aqui
CF_ACCOUNT_ID=seu_account_id_aqui
GITHUB_TOKEN={{GITHUB_TOKEN}}
PEXELS_API_KEY=sua_chave_pexels_aqui
GOOGLE_PLACES_API_KEY=sua_chave_places_aqui  # Opcional

# Exportar para o shell atual
export $(cat .env | xargs)
```

### Apêndice C — Estimativa de tempo por etapa

| Etapa | Tempo estimado |
|---|---|
| Clonar e substituições em massa | 30 min |
| Coletar dados de 25 listagens | 2–4 horas |
| Formatar cafes-data.js | 1–2 horas |
| Buscar e otimizar imagens | 30 min (com CLI) |
| Atualizar textos individuais | 2–3 horas |
| Meta tags e JSON-LD | 1 hora |
| Deploy CF Pages | 15 min |
| Push GitHub | 10 min |
| Configurar DNS | 15 min |
| QA completo | 1–2 horas |
| **Total** | **~9–14 horas** |

### Apêndice D — Troubleshooting de deploy

| Erro | Causa provável | Solução |
|---|---|---|
| `Authentication error` no Wrangler | Token CF expirado | Renovar token no CF Dashboard |
| `Project not found` | Nome do projeto errado | Verificar com `wrangler pages project list` |
| `File too large` | Imagem não comprimida | Converter para `.webp` com cwebp -q 80 |
| Deploy sucede mas site mostra 404 | `index.html` ausente na raiz | Verificar se `index.html` está no diretório raiz |
| Custom domain não funciona | CNAME não propagado | Aguardar até 24h ou verificar com `dig` |
| SSL error | Certificado ainda sendo provisionado | Aguardar até 24h após configurar custom domain |

---

*Documentação interna TechSites A.I. · Baseado no caso real dubai.fond.coffee · Não distribuir externamente.*
