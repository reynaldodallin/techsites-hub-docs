# PROMPT-10 — AFILIADOS DIRECTORY: Criar Directory Piloto para Produtos Afiliados

**Agente:** Max Computer (Perplexity Computer)
**Data de criação:** 2026-04-19
**Versão:** 1.0
**Categoria:** Engenharia — Monetização / Afiliados

---

## 🎯 OBJETIVO

Criar um directory piloto voltado à monetização por **afiliados** em vez de listings de negócios locais. O foco é exibir produtos afiliados com slots de anúncio estratégicos, links rastreáveis e estrutura otimizada para conversão. Base técnica: template `dubai-coffee-rebuild`, adaptado para e-commerce/afiliados.

**Diferença do directory padrão:**
| Directory Padrão | Directory Afiliados |
|---|---|
| Listings de negócios locais | Cards de produtos com links afiliados |
| Receita via anúncios + premium listings | Receita via comissão de afiliado + anúncios |
| Mapa Leaflet com localização | Grid de produtos com preços e CTAs |
| Filtros por bairro/categoria | Filtros por faixa de preço, rating, categoria |
| Formulário de contato | Newsletter + tracking de cliques |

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

**Repo base:** `reynaldodallin/dubai-coffee-rebuild`
**Domínios coringa recomendados para afiliados:** `hho.expert`, `saas.tips`, `places.guide`

---

## ⚠️ PRÉ-REQUISITOS

- [ ] Definir nicho do directory (ex.: equipamentos de café, gadgets tech, suplementos)
- [ ] Definir domínio/subdomínio (ex.: `gear.hho.expert`, `tools.saas.tips`)
- [ ] Ter os links de afiliado prontos (Amazon Associates, Hotmart, Monetizze, etc.) ou usar links placeholder
- [ ] Ter 15–30 produtos coletados (nome, descrição, preço, imagem, link afiliado, categoria, rating)
- [ ] Definir nome do projeto CF Pages e repo GitHub
- [ ] **NUNCA editar `dubai-coffee-rebuild` diretamente — sempre clonar**

---

## 📐 PASSOS DETALHADOS

### PASSO 1 — Clonar base e criar novo repo

```bash
git clone https://{{GITHUB_TOKEN}}@github.com/reynaldodallin/dubai-coffee-rebuild.git NICHO-afiliados
cd NICHO-afiliados
git remote remove origin

# Criar repo no GitHub
curl -s -X POST https://api.github.com/user/repos \
  -H "Authorization: token {{GITHUB_TOKEN}}" \
  -H "Content-Type: application/json" \
  -d '{"name":"NICHO-afiliados","private":false,"description":"Afiliados Directory — NICHO | TechSites A.I."}'

git remote add origin https://{{GITHUB_TOKEN}}@github.com/reynaldodallin/NICHO-afiliados.git
```

### PASSO 2 — Montar o arquivo de dados de produtos

Criar/adaptar `products-data.js` (substitui `cafes-data.js`):

```javascript
const PRODUCTS_DATA = [
  {
    id: 1,
    name: "Produto Exemplo Pro X1",
    slug: "produto-exemplo-pro-x1",
    description: "Descrição detalhada do produto com benefícios principais.",
    price: 299.90,
    currency: "BRL",
    originalPrice: 399.90,          // preço riscado (se houver desconto)
    discount: "25%",
    rating: 4.7,
    reviews: 342,
    category: "categoria-principal",
    tags: ["tag1", "tag2", "tag3"],
    image: "assets/images/products/produto-exemplo-pro-x1.webp",
    affiliateUrl: "https://amzn.to/XXXXX",   // link rastreável do afiliado
    affiliateNetwork: "amazon",               // amazon | hotmart | monetizze | custom
    cta: "Ver na Amazon",
    featured: true                            // destaque no topo
  }
  // ... 15–30 produtos
];
```

### PASSO 3 — Adaptar HTML: remover componentes de localização, adicionar monetização

**Componentes a REMOVER dos HTML existentes:**
- Mapa Leaflet e scripts relacionados
- Campos de endereço/telefone nos cards
- Seção "Como chegar"
- Formulário de contato de negócio

**Componentes a ADICIONAR (usar estrutura CSS existente, só adaptar classes):**

```html
<!-- Slot de anúncio Leaderboard 728x90 — após navbar -->
<div class="ad-slot ad-leaderboard" data-ad-size="728x90">
  <ins class="adsbygoogle" data-ad-slot="XXXXXXX" data-ad-format="horizontal"></ins>
</div>

<!-- Card de produto (substituir card de café) -->
<article class="listing-card product-card" data-id="1" data-category="...">
  <div class="card-badge featured">Destaque</div>
  <img src="assets/images/products/SLUG.webp" alt="NOME" class="card-image" loading="lazy">
  <div class="card-body">
    <h3 class="card-title">NOME</h3>
    <div class="card-rating">★★★★☆ (4.7) — 342 avaliações</div>
    <div class="card-price">
      <span class="price-original">R$ 399,90</span>
      <span class="price-current">R$ 299,90</span>
      <span class="price-discount">-25%</span>
    </div>
    <p class="card-description">Descrição breve.</p>
    <a href="AFFILIATE_URL" target="_blank" rel="nofollow noopener sponsored"
       class="btn btn-primary cta-affiliate" data-product-id="1" data-network="amazon">
      Ver na Amazon →
    </a>
  </div>
</article>

<!-- Slot Medium Rectangle 300x250 — sidebar -->
<div class="ad-slot ad-medium-rect" data-ad-size="300x250">
  <ins class="adsbygoogle" data-ad-slot="XXXXXXX" data-ad-format="rectangle"></ins>
</div>

<!-- Slot Half Page 300x600 — sidebar inferior -->
<div class="ad-slot ad-half-page" data-ad-size="300x600">
  <ins class="adsbygoogle" data-ad-slot="XXXXXXX" data-ad-format="rectangle"></ins>
</div>
```

### PASSO 4 — Slots de anúncio obrigatórios

| Posição | Tamanho | Seletor CSS |
|---|---|---|
| Após navbar (topo) | 728x90 Leaderboard | `.ad-leaderboard` |
| Sidebar coluna direita | 300x250 Medium Rectangle | `.ad-sidebar-top` |
| Sidebar inferior | 300x600 Half Page | `.ad-sidebar-bottom` |
| Entre linhas de produtos | 728x90 In-content | `.ad-in-content` |
| Antes do footer | 728x90 Footer Banner | `.ad-footer` |
| Mobile (320x50) | Banner mobile | `.ad-mobile-banner` |

### PASSO 5 — Implementar tracking de conversões no JS

Adicionar ao `app.js` (usar o existente, apenas acrescentar):

```javascript
// Tracking de cliques em links afiliados
document.querySelectorAll('.cta-affiliate').forEach(link => {
  link.addEventListener('click', function(e) {
    const productId = this.dataset.productId;
    const network   = this.dataset.network;
    const productName = PRODUCTS_DATA.find(p => p.id == productId)?.name || 'unknown';

    // Google Analytics / GA4
    if (typeof gtag !== 'undefined') {
      gtag('event', 'affiliate_click', {
        product_id: productId,
        product_name: productName,
        affiliate_network: network
      });
    }

    // Log simples em localStorage para debug
    const log = JSON.parse(localStorage.getItem('affiliate_clicks') || '[]');
    log.push({ productId, network, productName, ts: Date.now() });
    localStorage.setItem('affiliate_clicks', JSON.stringify(log.slice(-100)));
  });
});
```

### PASSO 6 — Buscar imagens de produtos via Pexels

```bash
# Imagens de produto para cada item
curl -s "https://api.pexels.com/v1/search?query=PRODUTO+NICHO+product&per_page=30&orientation=square" \
  -H "Authorization: {{PEXELS_API_KEY}}" \
  | python3 -c "import sys,json; [print(p['src']['medium']) for p in json.load(sys.stdin)['photos']]"
```

### PASSO 7 — Deploy no Cloudflare Pages

```bash
export CLOUDFLARE_API_TOKEN={{CF_PAGES_TOKEN}}
export CLOUDFLARE_ACCOUNT_ID={{CF_ACCOUNT_ID}}

npx wrangler pages deploy . --project-name="NICHO-afiliados" --branch=main
```

### PASSO 8 — Push GitHub e configurar domínio

```bash
git add -A
git commit -m "feat: NICHO afiliados directory v1.0"
git push -u origin main
```

```bash
# DNS: CNAME nicho.dominio → NICHO-afiliados.pages.dev
ZONE_ID=$(curl -s "https://api.cloudflare.com/client/v4/zones?name=DOMINIO" \
  -H "Authorization: Bearer {{CF_DNS_TOKEN}}" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['result'][0]['id'])")

curl -s -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -H "Authorization: Bearer {{CF_DNS_TOKEN}}" \
  -H "Content-Type: application/json" \
  -d '{"type":"CNAME","name":"NICHO","content":"NICHO-afiliados.pages.dev","proxied":true}'
```

---

## ✅ RESULTADO ESPERADO

- Directory de afiliados ao vivo em `NICHO.DOMINIO` com:
  - 15–30 produtos com preços, ratings, imagens e CTAs
  - Links de afiliado com `rel="nofollow noopener sponsored"`
  - 6 slots de anúncio nos tamanhos corretos
  - Tracking de cliques em localStorage + GA4
  - Filtros por categoria, preço e rating
  - Dark mode, mobile-first, busca funcionando
  - SEO completo (meta, OG, JSON-LD Product schema)

---

## 🔎 CHECKLIST DE VALIDAÇÃO

- [ ] Site carrega em `NICHO.DOMINIO` sem erros
- [ ] Todos os cards de produto exibem imagem, preço e botão CTA
- [ ] Clique no CTA abre link afiliado em nova aba com `nofollow`
- [ ] Slots de anúncio presentes nos 6 posicionamentos definidos
- [ ] Filtros de categoria, preço e rating funcionando
- [ ] Busca por texto encontra produtos corretamente
- [ ] Tracking registra clique em `localStorage.affiliate_clicks`
- [ ] JSON-LD contém `@type: Product` com `offers` para pelo menos 3 produtos
- [ ] Mobile (375px): cards em coluna única, botões acessíveis
- [ ] Nenhuma referência ao template Dubai visível nos textos
- [ ] Repo GitHub com commit e push realizados
- [ ] CF Pages project ativo
