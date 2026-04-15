# PROMPT-NOVO-DIRECTORY.md
## Criar Novo Site Directory (Cidade + Nicho)

**Objetivo:** Criar um site directory completo para uma cidade e nicho específicos, baseado no template `dubai-rebuild` (dubai.fond.coffee). O template possui 35 páginas, mapas Leaflet, dark mode e 6 ad slots.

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

- Node.js 18+ e npm instalados
- `wrangler` CLI disponível: `npx wrangler --version`
- `git` configurado com o token GitHub
- Python 3.9+ (para scripts auxiliares se necessário)
- Acesso de leitura ao repositório `dubai-rebuild` no GitHub
- Defina as variáveis antes de iniciar:
  ```
  CIDADE="nome-da-cidade"          # ex: lisbon
  NICHO="nicho"                    # ex: restaurants
  SLUG="$CIDADE-$NICHO"           # ex: lisbon-restaurants
  DOMINIO="$SLUG.fond.coffee"     # escolha o domínio coringa adequado
  REPO="$SLUG"
  ```

---

## Regra Crítica

> **NUNCA criar CSS, JS ou HTML do zero.**  
> Sempre usar o template `dubai-rebuild` como base.  
> Se algo quebrar, reconstruir o projeto em paralelo em nova pasta — NUNCA editar in-place arquivos corrompidos.

---

## Passos Detalhados

### 1. Clonar o repositório template

```bash
git clone https://github.com/reynaldodallin/dubai-rebuild.git $SLUG
cd $SLUG
rm -rf .git
git init
git remote add origin https://{{GITHUB_TOKEN}}@github.com/reynaldodallin/$REPO.git
```

### 2. Atualizar dados principais em `cafes-data.js`

Abra `cafes-data.js` (ou o arquivo de dados equivalente do template) e substitua **todos** os registros:

```js
// Estrutura esperada de cada entrada:
{
  id: 1,
  name: "Nome do Estabelecimento",
  address: "Endereço completo, Cidade",
  lat: 00.0000,
  lng: 00.0000,
  rating: 4.5,
  reviews: 120,
  category: "categoria",
  phone: "+XX XX XXXX-XXXX",
  website: "https://exemplo.com",
  hours: "08:00–22:00",
  image: "images/place-01.jpg",
  description: "Descrição breve do local."
}
```

- Mínimo de 30 estabelecimentos para preencher as 35 páginas.
- Coordenadas devem ser precisas (use Google Maps para verificar lat/lng).

### 3. Buscar e substituir imagens via Pexels

Execute o script de busca de imagens para o nicho:

```bash
python3 fetch_pexels_images.py \
  --query "$NICHO $CIDADE" \
  --api-key "{{PEXELS_API_KEY}}" \
  --count 40 \
  --output-dir images/
```

Se `fetch_pexels_images.py` não existir no template, use a API diretamente:

```bash
curl -H "Authorization: {{PEXELS_API_KEY}}" \
  "https://api.pexels.com/v1/search?query=$NICHO+$CIDADE&per_page=40" \
  -o pexels_results.json
```

Baixe e renomeie as imagens como `images/place-01.jpg` até `images/place-40.jpg`.

### 4. Atualizar metadados globais do site

Edite `config.js` ou `_data/config.json` (conforme o template):

```js
const SITE_CONFIG = {
  siteName: "Best $NICHO in $CIDADE",
  city: "$CIDADE",
  niche: "$NICHO",
  domain: "$DOMINIO",
  description: "Discover the best $NICHO in $CIDADE — ratings, maps, reviews.",
  primaryColor: "#1a1a2e",   // manter dark mode do template
  mapCenter: [LAT, LNG],     // centro geográfico da cidade
  mapZoom: 13
};
```

### 5. Atualizar as 35 páginas

O template usa geração de páginas. Execute:

```bash
node generate-pages.js
```

Ou, se as páginas são estáticas, use sed para substituição em lote:

```bash
find . -name "*.html" -exec sed -i \
  -e "s/Dubai/$CIDADE/g" \
  -e "s/dubai/$CIDADE_LOWER/g" \
  -e "s/fond\.coffee/$DOMINIO/g" \
  {} +
```

Verifique manualmente pelo menos 5 páginas aleatórias após a substituição.

### 6. Verificar os 6 ad slots

Confirme que cada página contém os 6 ad slots nos locais corretos:

```bash
grep -r "ad-slot" . --include="*.html" | wc -l
# Esperado: pelo menos 35 * 6 = 210 ocorrências
```

### 7. Criar repositório no GitHub e fazer push

```bash
curl -X POST \
  -H "Authorization: token {{GITHUB_TOKEN}}" \
  -H "Accept: application/vnd.github.v3+json" \
  https://api.github.com/user/repos \
  -d "{\"name\":\"$REPO\",\"private\":false}"

git add -A
git commit -m "feat: initial $SLUG directory site"
git push -u origin main
```

### 8. Deploy no Cloudflare Pages

```bash
export CLOUDFLARE_API_TOKEN="{{CF_PAGES_TOKEN}}"
export CLOUDFLARE_ACCOUNT_ID="{{CF_ACCOUNT_ID}}"

npx wrangler pages deploy . --project-name="$SLUG"
```

Anote a URL de preview gerada (ex: `https://$SLUG.pages.dev`).

### 9. Configurar DNS CNAME para domínio customizado

```bash
# Obter Zone ID do domínio coringa
ZONE_ID=$(curl -s -H "Authorization: Bearer {{CF_DNS_TOKEN}}" \
  "https://api.cloudflare.com/client/v4/zones?name=fond.coffee" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['result'][0]['id'])")

# Criar registro CNAME
curl -X POST \
  -H "Authorization: Bearer {{CF_DNS_TOKEN}}" \
  -H "Content-Type: application/json" \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -d "{
    \"type\": \"CNAME\",
    \"name\": \"$SLUG\",
    \"content\": \"$SLUG.pages.dev\",
    \"ttl\": 1,
    \"proxied\": true
  }"
```

### 10. Adicionar domínio customizado no CF Pages

```bash
curl -X POST \
  -H "Authorization: Bearer {{CF_PAGES_TOKEN}}" \
  -H "Content-Type: application/json" \
  "https://api.cloudflare.com/client/v4/accounts/{{CF_ACCOUNT_ID}}/pages/projects/$SLUG/domains" \
  -d "{\"name\": \"$DOMINIO\"}"
```

---

## Resultado Esperado

- Repositório `https://github.com/reynaldodallin/$REPO` com 35 páginas
- Deploy ativo em `https://$SLUG.pages.dev`
- Domínio customizado `https://$DOMINIO` resolvendo com SSL ativo
- Mapas Leaflet funcionando em todas as páginas
- Dark mode preservado do template original
- 6 ad slots presentes em cada página

---

## Checklist de Validação

- [ ] `cafes-data.js` com mínimo 30 estabelecimentos e coordenadas válidas
- [ ] 40 imagens Pexels baixadas em `images/` com nomenclatura correta
- [ ] Todas as 35 páginas geradas sem referências a "Dubai" ou "fond.coffee" original
- [ ] 6 ad slots por página (verificar com grep)
- [ ] `wrangler pages deploy` retornou status `success`
- [ ] CNAME criado e propagado (verificar com `dig $DOMINIO`)
- [ ] Site abrindo em `https://$DOMINIO` com SSL (cadeado verde)
- [ ] Mapa Leaflet carregando markers na página inicial
- [ ] Dark mode funcionando (inspeção visual)
- [ ] Push no GitHub confirmado com `git log --oneline`
