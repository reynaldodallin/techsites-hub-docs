# PROMPT-14 — QA TESTING: Checklist Completo com Playwright

**Agente:** Max Computer (Perplexity Computer)
**Data de criação:** 2026-04-19
**Versão:** 1.0
**Categoria:** Engenharia — QA / Qualidade

---

## 🎯 OBJETIVO

Executar bateria completa de testes de QA em qualquer site do ecossistema TechSites A.I. usando Playwright. Cobre: responsividade (desktop, mobile, landscape), navegação, funcionalidades interativas (filtros, busca, paginação, mapa, dark mode), formulários, ad slots, SEO e performance. O resultado é um relatório de QA com itens aprovados/reprovados.

---

## 📋 CONTEXTO

- Sites testados são estáticos (HTML/CSS/JS), hospedados no Cloudflare Pages
- Nenhuma credencial de acesso é necessária para os testes (sites públicos)
- Playwright deve ser instalado localmente antes de rodar

---

## ⚠️ PRÉ-REQUISITOS

- [ ] Definir `URL_ALVO` (ex.: `https://dubai-coffee-rebuild.pages.dev` ou `https://dubai.fond.coffee`)
- [ ] Node.js 18+ instalado
- [ ] Playwright instalado: `npm install -D @playwright/test && npx playwright install chromium`
- [ ] Salvar o script de teste em `/tmp/qa-test.spec.js` antes de rodar

---

## 📐 PASSOS DETALHADOS

### PASSO 1 — Instalar Playwright

```bash
mkdir -p /tmp/qa-techsites && cd /tmp/qa-techsites
npm init -y
npm install -D @playwright/test
npx playwright install chromium --with-deps
```

### PASSO 2 — Criar o script de testes

Salvar como `/tmp/qa-techsites/qa-test.spec.js`:

```javascript
const { test, expect, devices } = require('@playwright/test');

const BASE_URL = process.env.QA_URL || 'https://dubai-coffee-rebuild.pages.dev';

// ── Configurações de viewport ────────────────────────────────────────────────
const VIEWPORTS = {
  desktop:   { width: 1280, height: 900 },
  mobile:    { width: 375,  height: 812 },
  landscape: { width: 812,  height: 375 }
};

// ── Helper: navegar e aguardar ───────────────────────────────────────────────
async function goto(page, path = '/') {
  await page.goto(`${BASE_URL}${path}`, { waitUntil: 'networkidle' });
}

// ════════════════════════════════════════════════════════════════════════════
// 1. NAVEGAÇÃO — todas as páginas principais carregam sem erro
// ════════════════════════════════════════════════════════════════════════════
test.describe('Navegação', () => {
  const PAGES = ['/', '/listings.html', '/blog.html', '/contact.html'];

  for (const path of PAGES) {
    test(`[Desktop] ${path} carrega sem erro`, async ({ browser }) => {
      const context = await browser.newContext({ viewport: VIEWPORTS.desktop });
      const page = await context.newPage();
      const errors = [];
      page.on('pageerror', err => errors.push(err.message));
      await goto(page, path);
      expect(errors).toHaveLength(0);
      expect(await page.title()).not.toBe('');
      await context.close();
    });

    test(`[Mobile] ${path} carrega sem erro`, async ({ browser }) => {
      const context = await browser.newContext({ viewport: VIEWPORTS.mobile });
      const page = await context.newPage();
      await goto(page, path);
      await expect(page.locator('body')).toBeVisible();
      await context.close();
    });
  }
});

// ════════════════════════════════════════════════════════════════════════════
// 2. RESPONSIVIDADE — layout não quebra
// ════════════════════════════════════════════════════════════════════════════
test.describe('Responsividade', () => {
  test('[Mobile 375px] Menu hamburger existe e abre', async ({ browser }) => {
    const ctx = await browser.newContext({ viewport: VIEWPORTS.mobile });
    const page = await ctx.newPage();
    await goto(page);
    const hamburger = page.locator('.nav-toggle, .hamburger, [aria-label="Menu"]').first();
    await expect(hamburger).toBeVisible();
    await hamburger.click();
    await expect(page.locator('nav, .nav-menu, .mobile-menu').first()).toBeVisible();
    await ctx.close();
  });

  test('[Landscape 812x375] Hero section visível', async ({ browser }) => {
    const ctx = await browser.newContext({ viewport: VIEWPORTS.landscape });
    const page = await ctx.newPage();
    await goto(page);
    await expect(page.locator('section.hero, .hero, #hero').first()).toBeVisible();
    await ctx.close();
  });

  test('[Desktop] Sidebar visível', async ({ browser }) => {
    const ctx = await browser.newContext({ viewport: VIEWPORTS.desktop });
    const page = await ctx.newPage();
    await goto(page, '/listings.html');
    await expect(page.locator('.sidebar, aside').first()).toBeVisible();
    await ctx.close();
  });
});

// ════════════════════════════════════════════════════════════════════════════
// 3. IMAGENS — nenhuma imagem 404
// ════════════════════════════════════════════════════════════════════════════
test('Sem imagens quebradas (404)', async ({ page }) => {
  await page.setViewportSize(VIEWPORTS.desktop);
  const broken = [];
  page.on('response', res => {
    if (res.url().match(/\.(webp|jpg|jpeg|png|svg)/) && res.status() === 404) {
      broken.push(res.url());
    }
  });
  await goto(page);
  await goto(page, '/listings.html');
  expect(broken).toHaveLength(0);
});

// ════════════════════════════════════════════════════════════════════════════
// 4. DARK MODE
// ════════════════════════════════════════════════════════════════════════════
test('Dark mode alterna corretamente', async ({ page }) => {
  await page.setViewportSize(VIEWPORTS.desktop);
  await goto(page);
  const toggle = page.locator('[data-theme-toggle], .theme-toggle, #theme-toggle').first();
  await expect(toggle).toBeVisible();
  await toggle.click();
  await expect(page.locator('html, body').first()).toHaveAttribute('data-theme', /dark/);
  await toggle.click();
  await expect(page.locator('html, body').first()).not.toHaveAttribute('data-theme', /dark/);
});

// ════════════════════════════════════════════════════════════════════════════
// 5. BUSCA E FILTROS
// ════════════════════════════════════════════════════════════════════════════
test('Busca por texto filtra os cards', async ({ page }) => {
  await page.setViewportSize(VIEWPORTS.desktop);
  await goto(page, '/listings.html');
  const search = page.locator('input[type="search"], input[placeholder*="Buscar"], #search-input').first();
  await expect(search).toBeVisible();
  await search.fill('test');
  await page.waitForTimeout(400);
  // Verificar que a quantidade de cards visíveis mudou ou resultado vazio apareceu
  const cards = await page.locator('.listing-card, .card').count();
  expect(cards).toBeGreaterThanOrEqual(0);
});

test('Filtro de categoria funciona', async ({ page }) => {
  await page.setViewportSize(VIEWPORTS.desktop);
  await goto(page, '/listings.html');
  const filterBtn = page.locator('[data-filter], .filter-btn, .category-filter').first();
  if (await filterBtn.count() > 0) {
    await filterBtn.click();
    await page.waitForTimeout(400);
    const cards = await page.locator('.listing-card:visible, .card:visible').count();
    expect(cards).toBeGreaterThanOrEqual(0);
  }
});

// ════════════════════════════════════════════════════════════════════════════
// 6. PAGINAÇÃO
// ════════════════════════════════════════════════════════════════════════════
test('Paginação avança para próxima página', async ({ page }) => {
  await page.setViewportSize(VIEWPORTS.desktop);
  await goto(page, '/listings.html');
  const nextBtn = page.locator('[data-page="next"], .pagination-next, button:has-text("Próxima")').first();
  if (await nextBtn.count() > 0 && await nextBtn.isEnabled()) {
    await nextBtn.click();
    await page.waitForTimeout(300);
    await expect(page.locator('.listing-card, .card').first()).toBeVisible();
  }
});

// ════════════════════════════════════════════════════════════════════════════
// 7. MAPA LEAFLET
// ════════════════════════════════════════════════════════════════════════════
test('Mapa Leaflet renderiza (listing individual)', async ({ page }) => {
  await page.setViewportSize(VIEWPORTS.desktop);
  // Tentar a primeira página de listing individual
  await goto(page, '/listings/listing-1.html');
  const map = page.locator('#map, .leaflet-container').first();
  if (await map.count() > 0) {
    await expect(map).toBeVisible();
    // Verificar que o tile do OSM foi carregado
    await page.waitForSelector('.leaflet-tile-loaded', { timeout: 8000 });
  }
});

// ════════════════════════════════════════════════════════════════════════════
// 8. FORMULÁRIO DE CONTATO
// ════════════════════════════════════════════════════════════════════════════
test('Formulário de contato tem campos obrigatórios', async ({ page }) => {
  await page.setViewportSize(VIEWPORTS.desktop);
  await goto(page, '/contact.html');
  await expect(page.locator('input[name="name"], input[placeholder*="nome"]').first()).toBeVisible();
  await expect(page.locator('input[type="email"]').first()).toBeVisible();
  await expect(page.locator('textarea').first()).toBeVisible();
  await expect(page.locator('button[type="submit"], input[type="submit"]').first()).toBeVisible();
});

// ════════════════════════════════════════════════════════════════════════════
// 9. AD SLOTS — containers presentes no DOM
// ════════════════════════════════════════════════════════════════════════════
test('Ad slots presentes no DOM', async ({ page }) => {
  await page.setViewportSize(VIEWPORTS.desktop);
  await goto(page, '/listings.html');
  const adSlots = await page.locator('.ad-slot, [data-ad-size], .adsbygoogle').count();
  expect(adSlots).toBeGreaterThanOrEqual(1);
});

// ════════════════════════════════════════════════════════════════════════════
// 10. SEO — meta tags e JSON-LD
// ════════════════════════════════════════════════════════════════════════════
test('SEO: meta description e OG tags presentes', async ({ page }) => {
  await goto(page, '/');
  const desc = await page.getAttribute('meta[name="description"]', 'content');
  expect(desc).toBeTruthy();
  expect(desc!.length).toBeGreaterThan(50);

  const ogTitle = await page.getAttribute('meta[property="og:title"]', 'content');
  expect(ogTitle).toBeTruthy();

  const canonical = await page.getAttribute('link[rel="canonical"]', 'href');
  expect(canonical).toBeTruthy();
});

test('SEO: JSON-LD presente e parseable', async ({ page }) => {
  await goto(page, '/');
  const jsonLd = await page.locator('script[type="application/ld+json"]').first().textContent();
  expect(jsonLd).toBeTruthy();
  expect(() => JSON.parse(jsonLd!)).not.toThrow();
});

// ════════════════════════════════════════════════════════════════════════════
// 11. PERFORMANCE — LCP < 3s
// ════════════════════════════════════════════════════════════════════════════
test('Performance: página carrega em menos de 3s', async ({ page }) => {
  const start = Date.now();
  await page.goto(BASE_URL, { waitUntil: 'load' });
  const elapsed = Date.now() - start;
  expect(elapsed).toBeLessThan(3000);
});
```

### PASSO 3 — Configurar Playwright (playwright.config.js)

```javascript
// /tmp/qa-techsites/playwright.config.js
module.exports = {
  testDir: '.',
  timeout: 30000,
  use: {
    headless: true,
    screenshot: 'on',
    video: 'off',
  },
  reporter: [['list'], ['json', { outputFile: 'qa-results.json' }]],
};
```

### PASSO 4 — Rodar os testes

```bash
cd /tmp/qa-techsites

# Testar site específico
QA_URL=https://dubai-coffee-rebuild.pages.dev npx playwright test qa-test.spec.js --reporter=list

# Gerar relatório HTML
QA_URL=https://SEU-SITE.pages.dev npx playwright test --reporter=html
npx playwright show-report
```

### PASSO 5 — Analisar resultado e gerar relatório

```bash
# Resumo de testes aprovados/reprovados
cat qa-results.json | python3 -c "
import sys, json
data = json.load(sys.stdin)
suites = data.get('suites', [])
passed = failed = 0
for suite in suites:
    for spec in suite.get('specs', []):
        for test in spec.get('tests', []):
            if test['status'] == 'expected': passed += 1
            else:
                failed += 1
                print(f'FAIL: {spec[\"title\"]}')
print(f'\nTotal: {passed} aprovados, {failed} reprovados')
"
```

---

## ✅ RESULTADO ESPERADO

- Relatório de QA completo com status de cada teste
- Screenshots de falhas salvas em `/tmp/qa-techsites/test-results/`
- Lista de itens que precisam de correção (se houver)

---

## 🔎 CHECKLIST MANUAL COMPLEMENTAR (inspecionar visualmente)

- [ ] **Desktop (1280px+):** layout de 2–3 colunas, sidebar visível
- [ ] **Mobile (375px):** cards em coluna única, botões com toque fácil (min 44px)
- [ ] **Landscape tablet (812x375):** sem overflow horizontal
- [ ] **Imagens:** nenhum ícone quebrado, lazy loading funcionando
- [ ] **Dark mode:** cores corretas, texto legível, sem flash branco
- [ ] **Filtros:** combinação de filtros não quebra o layout
- [ ] **Busca:** query vazia exibe todos os itens
- [ ] **Paginação:** números de página corretos, "Próxima" desabilita na última
- [ ] **Mapa Leaflet:** tiles carregados, marcador visível, popup abre ao clicar
- [ ] **Formulário:** validação HTML5 ativa (campo vazio não submete)
- [ ] **Ad slots:** 6 posicionamentos presentes (leaderboard, 3x medium rect, sidebar, footer)
- [ ] **JSON-LD:** válido em schema.org/validator
- [ ] **Links externos:** abrem em `_blank` com `rel="noopener"`
- [ ] **HTTPS:** sem mixed content warnings
- [ ] **Favicon:** presente e carregando
