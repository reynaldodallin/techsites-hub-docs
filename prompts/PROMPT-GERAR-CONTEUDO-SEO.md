# PROMPT-GERAR-CONTEUDO-SEO.md
## Gerar Conteúdo Otimizado para SEO — Blogs e Landing Pages

**Objetivo:** Gerar conteúdo SEO completo para blogs e landing pages de sites TechSites: meta tags, OG tags, JSON-LD, artigos de blog, categorias e integração com SEOContent (seocontent.saas.tips).

---

## Credenciais

```
CF Account ID:        {{CF_ACCOUNT_ID}}
CF Pages Token:       {{CF_PAGES_TOKEN}}
GitHub Token:         {{GITHUB_TOKEN}}
GitHub Owner:         reynaldodallin
Pexels API Key:       {{PEXELS_API_KEY}}
SEOContent URL:       https://seocontent.saas.tips
```

---

## Pré-requisitos

- Site já deployado (ter URL de produção)
- `python3` e `requests` instalados: `pip install requests`
- Acesso ao repositório do site no GitHub
- Defina as variáveis:
  ```bash
  SITE_URL="https://bellavista.fond.coffee"
  SITE_NOME="Restaurante Bella Vista"
  NICHO="restaurante italiano"
  CIDADE="São Paulo"
  REPO="bella-vista-sp"
  ```

---

## Regra Crítica

> **NUNCA criar HTML/CSS do zero.**  
> Use os templates de conteúdo existentes no repositório do site.  
> Insira o conteúdo gerado nos placeholders corretos — nunca substitua estruturas inteiras de página.

---

## Passos Detalhados

### 1. Gerar meta tags e OG tags

Para cada página, o `<head>` deve conter:

```html
<!-- SEO básico -->
<title>{{TITULO_PAGINA}} | {{SITE_NOME}}</title>
<meta name="description" content="{{DESCRICAO_150_CHARS}}">
<meta name="keywords" content="{{KEYWORD1}}, {{KEYWORD2}}, {{KEYWORD3}}">
<link rel="canonical" href="{{URL_CANONICA}}">

<!-- Open Graph -->
<meta property="og:title" content="{{TITULO_PAGINA}}">
<meta property="og:description" content="{{DESCRICAO_150_CHARS}}">
<meta property="og:image" content="{{URL_IMAGEM_1200x630}}">
<meta property="og:url" content="{{URL_CANONICA}}">
<meta property="og:type" content="website">
<meta property="og:locale" content="pt_BR">
<meta property="og:site_name" content="{{SITE_NOME}}">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="{{TITULO_PAGINA}}">
<meta name="twitter:description" content="{{DESCRICAO_150_CHARS}}">
<meta name="twitter:image" content="{{URL_IMAGEM_1200x630}}">
```

**Regras de qualidade SEO:**
- Title: 50–60 caracteres
- Description: 140–155 caracteres
- OG image: 1200×630px (buscar via Pexels se necessário)

### 2. Gerar JSON-LD para schema.org

Selecione o schema correto para o nicho:

**LocalBusiness (restaurante, clínica, academia):**
```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Restaurant",
  "name": "{{NOME}}",
  "description": "{{DESCRICAO}}",
  "url": "{{SITE_URL}}",
  "telephone": "{{TELEFONE}}",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "{{ENDERECO}}",
    "addressLocality": "{{CIDADE}}",
    "addressRegion": "{{ESTADO}}",
    "postalCode": "{{CEP}}",
    "addressCountry": "BR"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": {{LAT}},
    "longitude": {{LNG}}
  },
  "openingHours": "{{HORARIO_ISO}}",
  "image": "{{URL_IMAGEM}}",
  "priceRange": "$$",
  "servesCuisine": "{{CULINARIA}}",
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "{{NOTA}}",
    "reviewCount": "{{TOTAL_AVALIACOES}}"
  }
}
</script>
```

**Directory (places.guide, fond.coffee):**
```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "ItemList",
  "name": "Best {{NICHO}} in {{CIDADE}}",
  "description": "{{DESCRICAO}}",
  "url": "{{SITE_URL}}",
  "numberOfItems": {{TOTAL_ITEMS}},
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "url": "{{URL_ITEM_1}}",
      "name": "{{NOME_ITEM_1}}"
    }
  ]
}
</script>
```

### 3. Gerar artigos de blog

Estrutura para cada artigo:

```bash
# Script para gerar artigo via SEOContent
python3 << 'EOF'
import requests, json

SEOCONTENT_URL = "https://seocontent.saas.tips"

payload = {
    "topic": f"Melhores {NICHO} em {CIDADE} em 2025",
    "keywords": [f"{NICHO} {CIDADE}", f"melhor {NICHO}", f"{NICHO} recomendados"],
    "language": "pt-BR",
    "word_count": 800,
    "include_faq": True,
    "include_headings": True,
    "tone": "informativo",
    "site_name": SITE_NOME,
    "site_url": SITE_URL
}

# Verificar se SEOContent tem endpoint de geração
resp = requests.post(f"{SEOCONTENT_URL}/api/generate", json=payload, timeout=60)
if resp.status_code == 200:
    article = resp.json()
    print(json.dumps(article, ensure_ascii=False, indent=2))
else:
    print(f"Status: {resp.status_code} — gerar conteúdo manualmente")
EOF
```

**Estrutura manual de artigo de blog (se SEOContent indisponível):**

```markdown
# Melhores {{NICHO}} em {{CIDADE}} em 2025

**Introdução** (100 palavras) — contexto sobre o nicho na cidade.

## 1. {{NOME_ESTABELECIMENTO_1}}
{{DESCRICAO_150_PALAVRAS}}

## 2. {{NOME_ESTABELECIMENTO_2}}
...

## Perguntas Frequentes (FAQ)
**Qual o melhor {{NICHO}} em {{CIDADE}}?**
{{RESPOSTA}}

**Como escolher um bom {{NICHO}}?**
{{RESPOSTA}}
```

### 4. Criar estrutura de categorias

Categorias melhoram SEO long-tail. Crie páginas de categoria no template:

```bash
CATEGORIAS=("melhor" "mais-barato" "delivery" "24-horas" "avaliado")

for cat in "${CATEGORIAS[@]}"; do
  PAGE_FILE="$cat/index.html"
  # Copiar template de categoria existente
  cp templates/category-template.html $PAGE_FILE
  # Substituir variáveis
  sed -i "s/{{CATEGORIA}}/$cat/g" $PAGE_FILE
  sed -i "s/{{NICHO}}/$NICHO/g" $PAGE_FILE
  sed -i "s/{{CIDADE}}/$CIDADE/g" $PAGE_FILE
  echo "Categoria criada: $PAGE_FILE"
done
```

### 5. Gerar sitemap.xml atualizado

```python
# gerar_sitemap.py
import os
from datetime import date

pages = []
for root, dirs, files in os.walk('.'):
    for f in files:
        if f.endswith('.html'):
            path = os.path.join(root, f).replace('./','').replace('index.html','')
            pages.append(path)

sitemap = ['<?xml version="1.0" encoding="UTF-8"?>',
           '<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">']

for page in pages:
    url = f"{SITE_URL}/{page}".rstrip('/')
    sitemap.append(f"""  <url>
    <loc>{url}</loc>
    <lastmod>{date.today().isoformat()}</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>""")

sitemap.append('</urlset>')

with open('sitemap.xml', 'w', encoding='utf-8') as f:
    f.write('\n'.join(sitemap))

print(f"sitemap.xml gerado com {len(pages)} URLs")
```

```bash
python3 gerar_sitemap.py
```

### 6. Commit e deploy do conteúdo

```bash
git add -A
git commit -m "seo: conteúdo blog + meta tags + JSON-LD — $(date +%Y-%m-%d)"
git push origin main

export CLOUDFLARE_API_TOKEN="{{CF_PAGES_TOKEN}}"
export CLOUDFLARE_ACCOUNT_ID="{{CF_ACCOUNT_ID}}"
npx wrangler pages deploy . --project-name="$REPO"
```

---

## Resultado Esperado

- Todas as páginas com meta tags, OG tags e Twitter Card completos
- JSON-LD validado e presente em cada página relevante
- Pelo menos 3 artigos de blog publicados por site
- `sitemap.xml` atualizado com todas as URLs
- Conteúdo indexável: sem noindex inadvertido, canonical correto

---

## Checklist de Validação

- [ ] Title e description dentro do limite de caracteres (verificar com grep)
- [ ] OG image resolving com HTTP 200 (testar URL da imagem)
- [ ] JSON-LD válido: https://search.google.com/test/rich-results
- [ ] OG tags válidas: https://developers.facebook.com/tools/debug/
- [ ] `sitemap.xml` acessível em `$SITE_URL/sitemap.xml`
- [ ] `robots.txt` permite indexação e aponta para sitemap
- [ ] Artigos de blog com mínimo 600 palavras cada
- [ ] FAQ estruturado presente em pelo menos 1 artigo
- [ ] Sem links quebrados (verificar com `curl` nas URLs do sitemap)
- [ ] Deploy CF Pages com status `success`
