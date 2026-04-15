# DESCRITIVO DO ECOSSISTEMA TECHSITES A.I.
### Documentação Corporativa — Versão 1.0
**TechSites A.I. | Hub de Produtos Digitais**
**Responsável:** Reynaldo Dallin, CEO — webbrasil.org@gmail.com

---

> Este documento descreve em detalhe cada unidade de negócio do ecossistema TechSites A.I., suas integrações, modelo de receita, stack técnica e visão estratégica. Destina-se a uso interno, apresentação a parceiros e operacionalização de franquias white-label.

---

## SUMÁRIO

1. [Visão Geral do Ecossistema](#1-visão-geral-do-ecossistema)
2. [TechSites.ai — Construtor de Sites por Portfolio](#2-techsitesai--construtor-de-sites-por-portfolio)
3. [SEOContent — Plataforma de Conteúdo SEO](#3-seocontent--plataforma-de-conteúdo-seo)
4. [TechProspect — Plataforma de Coleta de Leads](#4-techprospect--plataforma-de-coleta-de-leads)
5. [Directory Hub — Central de Diretórios Locais](#5-directory-hub--central-de-diretórios-locais)
6. [Hub.TechSites.ai — Portal Central](#6-hubtechsitesai--portal-central)
7. [Diagrama do Ecossistema](#7-diagrama-do-ecossistema)
8. [Visão White-Label e Franquia](#8-visão-white-label-e-franquia)
9. [Contato e Governança](#9-contato-e-governança)

---

## 1. VISÃO GERAL DO ECOSSISTEMA

O ecossistema TechSites A.I. é um conjunto integrado de cinco unidades de negócio digitais, projetadas para operar de forma sinérgica na geração, conversão e retenção de clientes do segmento de presença digital para pequenos e médios negócios locais.

A proposta central é entregar o ciclo completo de valor digital:

```
Prospecção → Criação de Presença → Conteúdo → Descoberta Local → Gestão Central
```

Cada unidade cobre uma etapa crítica desse ciclo, sendo autossustentável como produto independente e, ao mesmo tempo, amplificada quando conectada às demais unidades do hub.

### Princípios Arquiteturais

| Princípio | Descrição |
|-----------|-----------|
| **Modularidade** | Cada unidade pode ser vendida separadamente ou como pacote |
| **Automação** | Build e deployment automatizados via scripts e pipelines |
| **Escalabilidade** | Infraestrutura estática (Cloudflare Pages, CDN global) com custo marginal próximo de zero |
| **White-label** | Todo o stack é rebrandeável para franqueados e revendedores |
| **IA Integrada** | Geração de conteúdo, personalização e prospecção assistidas por inteligência artificial |

---

## 2. TECHSITES.AI — CONSTRUTOR DE SITES POR PORTFOLIO

**URL:** [techsites.ai](https://techsites.ai)
**Status:** ✅ Produção — Arquitetura V3 (Custom Static SPA com hash routing)

---

### 2.1 Visão Geral / Proposta de Valor

A TechSites.ai é uma plataforma e agência digital especializada na criação rápida de sites profissionais para pequenos negócios locais, utilizando um sistema de templates pré-construídos e altamente customizáveis. O diferencial central é a entrega de um site completo, hospedado e funcional em minutos — não em dias ou semanas — a um preço acessível ao mercado de micro e pequenos empreendedores.

A plataforma combina o melhor dos dois mundos: a agilidade de um construtor de sites DIY com a qualidade visual de uma agência boutique. O cliente não precisa escrever uma linha de código; basta escolher o template do portfolio, fornecer os dados do negócio e receber o site pronto para publicação.

**Diferenciais competitivos:**

- Sites 100% estáticos — desempenho máximo, custo de hospedagem próximo de zero
- Entrega em lote via `batch-build.py` + planilha CSV, permitindo escala de dezenas de sites por hora
- Editor visual integrado (WYSIWYG) via Cloudflare Worker v2, sem necessidade de conhecimento técnico pelo cliente
- Portfolio com 10 segmentos verticais pré-construídos e testados
- Arquitetura V3 (SPA com hash routing) que garante navegação fluida sem servidor back-end

---

### 2.2 Público-Alvo

| Segmento | Perfil |
|----------|--------|
| **Primário** | Pequenos negócios locais sem presença digital: cafeterias, consultórios, restaurantes, academias, escritórios de advocacia, imobiliárias, fotógrafos, salões de beleza |
| **Secundário** | Agências de marketing digital que revendem o produto sob white-label para sua base de clientes |
| **Terciário** | Franqueados TechSites que operam uma instância regional do hub |

**Geografia principal:** Brasil e mercados de língua inglesa (EUA, Canadá, Portugal)

---

### 2.3 Modelo de Receita

A plataforma opera com três planos de entrada, com possibilidade de upsell em manutenção mensal e serviços adicionais.

| Plano | Preço (one-time) | Inclui |
|-------|-----------------|--------|
| **Starter** | $299 | 1 template, domínio próprio, hospedagem 1 ano, até 5 páginas |
| **Pro** | $549 | Template personalizado, SEO básico, formulário de contato, Google Analytics, até 10 páginas |
| **Growth** | $799 | Tudo do Pro + blog integrado, SEOContent básico, integração WhatsApp/CRM, suporte prioritário 30 dias |

**Receitas recorrentes adicionais:**

- Manutenção mensal: $29–$79/mês por site
- Renovação de hospedagem e domínio: ~$49/ano
- Upgrades de plano e adição de páginas

---

### 2.4 Stack Técnica

| Camada | Tecnologia |
|--------|-----------|
| **Frontend** | HTML5, CSS3, JavaScript (vanilla) — sem frameworks pesados |
| **Build System** | `build.py` — Template Master V4.1; `batch-build.py` para geração em lote via CSV |
| **Hospedagem** | Cloudflare Pages (CDN global, HTTPS automático, deploy via Git push) |
| **Versionamento** | GitHub (repositório por cliente ou repositório monorepo com subdiretórios) |
| **Editor Visual** | WYSIWYG integrado via Cloudflare Worker v2 com endpoints API RESTful |
| **Roteamento** | SPA com hash routing (`#/pagina`) — navegação client-side sem servidor |
| **DNS/CDN** | Cloudflare (proteção DDoS, cache, performance global) |

**Templates disponíveis (v4.1):**

| Template | Segmento |
|----------|---------|
| `coffee` | Cafeterias e coffee shops |
| `dental` | Clínicas odontológicas |
| `restaurant` | Restaurantes e lanchonetes |
| `realestate` | Imobiliárias e corretores |
| `lawfirm` | Escritórios de advocacia |
| `gym` | Academias e studios fitness |
| `agency` | Agências de marketing e comunicação |
| `hotel` | Hotéis, pousadas e hospedagens |
| `wedding` | Cerimoniais e casamentos |
| `photography` | Fotógrafos e videomakers |

---

### 2.5 Estado Atual

A plataforma está em **produção completa**. O site principal foi reconstruído na arquitetura V3, uma Single Page Application estática com hash routing que elimina a necessidade de servidor back-end para navegação. O sistema de build automatizado está operacional, permitindo a geração de novos sites em minutos a partir de templates e dados fornecidos via CSV.

O editor WYSIWYG via Cloudflare Worker v2 está funcional, com endpoints de API para leitura e escrita de conteúdo das páginas sem acesso ao repositório Git.

---

### 2.6 Roadmap / Próximos Passos

| Prioridade | Iniciativa | Prazo Estimado |
|-----------|-----------|----------------|
| 🔴 Alta | Painel de administração do cliente (self-service updates) | Q1 |
| 🔴 Alta | Integração nativa com TechProspect para envio de propostas automáticas | Q1 |
| 🟡 Média | Novos templates: `beauty`, `petshop`, `clinic`, `tutoring` | Q2 |
| 🟡 Média | Sistema de revisões de conteúdo com aprovação do cliente | Q2 |
| 🟢 Baixa | App mobile para visualização e edição de sites pelos clientes | Q3 |
| 🟢 Baixa | Marketplace de templates de terceiros | Q4 |

---

### 2.7 Integração com Outras Unidades do Hub

- **SEOContent:** Os blogs gerados pelos sites TechSites são alimentados automaticamente com artigos da plataforma SEOContent, aumentando o ranqueamento orgânico e o valor percebido pelo cliente.
- **TechProspect:** Leads coletados pela plataforma TechProspect são automaticamente qualificados e direcionados ao funil de vendas TechSites.
- **Directory Hub:** Cada negócio com site TechSites é automaticamente elegível para listing gratuito nos diretórios locais do hub, gerando backlinks e tráfego orgânico adicional.
- **Hub.TechSites.ai:** O portal central exibe o portfolio, pricing e documentação técnica da plataforma, servindo como landing page e hub de onboarding para novos clientes e franqueados.

---

## 3. SEOCONTENT — PLATAFORMA DE CONTEÚDO SEO

**URL:** [seocontent.saas.tips](https://seocontent.saas.tips)
**Status:** 🔧 Em Desenvolvimento / Documentação

---

### 3.1 Visão Geral / Proposta de Valor

O SEOContent é uma plataforma SaaS especializada na geração, gestão e publicação de conteúdo otimizado para mecanismos de busca. Seu objetivo é resolver um dos maiores gargalos para pequenos negócios com presença digital: a produção consistente de conteúdo relevante que gera tráfego orgânico qualificado.

A plataforma utiliza inteligência artificial para gerar artigos de blog, meta descriptions, títulos otimizados e estruturas de palavras-chave — reduzindo o custo e o tempo de produção de conteúdo em até 80% em relação a uma agência de conteúdo tradicional.

**Proposta de valor central:** Conteúdo SEO profissional, no volume certo, no momento certo, integrado diretamente ao site do cliente — sem necessidade de contratar redatores ou agências externas.

---

### 3.2 Público-Alvo

| Segmento | Perfil |
|----------|--------|
| **Primário** | Clientes TechSites que já possuem site e desejam gerar tráfego orgânico |
| **Secundário** | Operadores de diretórios locais (Directory Hub) que precisam de conteúdo em escala |
| **Terciário** | Agências de marketing que buscam uma solução white-label de geração de conteúdo |

---

### 3.3 Modelo de Receita

O SEOContent opera como plataforma SaaS com assinatura mensal baseada em volume de conteúdo gerado.

| Plano | Preço/mês | Volume |
|-------|----------|--------|
| **Basic** | $29 | Até 10 artigos/mês, meta tags automáticas |
| **Standard** | $79 | Até 30 artigos/mês, keyword research, calendário editorial |
| **Agency** | $199 | Artigos ilimitados, multi-cliente, API de integração, white-label |

**Receitas complementares:**

- Integrações pagas com CMSs externos (WordPress, Shopify)
- Geração de conteúdo sob demanda para campanhas específicas
- Relatórios de SEO e performance de conteúdo

---

### 3.4 Stack Técnica

| Camada | Tecnologia |
|--------|-----------|
| **Frontend** | React / Next.js (interface do painel SaaS) |
| **Backend** | Node.js / Python (orquestração de pipelines de geração) |
| **IA** | OpenAI GPT-4 / API de LLMs para geração de conteúdo |
| **Armazenamento** | Banco de dados relacional (PostgreSQL) para artigos e configurações |
| **Publicação** | API REST para integração com sites estáticos TechSites e Directory Hub |
| **Domínio** | Hospedado em `saas.tips` — domínio coringa do ecossistema |

---

### 3.5 Estado Atual

A plataforma encontra-se em fase de **desenvolvimento e documentação**. A arquitetura técnica está definida, os fluxos de integração com TechSites e Directory Hub estão mapeados, e os casos de uso principais foram documentados. O MVP está sendo priorizado para Q1, com foco nas funcionalidades de geração de artigos e publicação automática nos blogs dos sites TechSites.

---

### 3.6 Roadmap / Próximos Passos

| Prioridade | Iniciativa | Prazo Estimado |
|-----------|-----------|----------------|
| 🔴 Alta | MVP: geração de artigos + publicação automática no blog TechSites | Q1 |
| 🔴 Alta | Painel de gerenciamento de palavras-chave e calendário editorial | Q1 |
| 🟡 Média | Integração com Google Search Console para análise de performance | Q2 |
| 🟡 Média | Geração de conteúdo multilíngue (PT-BR, EN, ES) | Q2 |
| 🟢 Baixa | Módulo de análise de concorrência de conteúdo | Q3 |
| 🟢 Baixa | Marketplace de templates de artigos por segmento | Q3 |

---

### 3.7 Integração com Outras Unidades do Hub

- **TechSites.ai:** O SEOContent alimenta automaticamente os blogs dos sites construídos na plataforma, gerando conteúdo indexável que aumenta o tráfego orgânico dos clientes.
- **Directory Hub:** Páginas de diretórios locais recebem conteúdo gerado pelo SEOContent (descrições de cidades, artigos temáticos, guias locais), aumentando a autoridade dos domínios e o volume de páginas indexadas.
- **TechProspect:** Relatórios de performance SEO gerados pela plataforma podem ser usados como material de prospecção — demonstrando para leads em potencial o impacto de ter conteúdo otimizado.

---

## 4. TECHPROSPECT — PLATAFORMA DE COLETA DE LEADS

**URL:** [techprospect.saas.tips](https://techprospect.saas.tips)
**Status:** 🔧 Em Desenvolvimento / Documentação

---

### 4.1 Visão Geral / Proposta de Valor

O TechProspect é uma plataforma multi-canal de prospecção, coleta e enriquecimento de leads voltada para empresas que vendem serviços digitais para negócios locais. A plataforma automatiza a identificação e qualificação de potenciais clientes, reduzindo drasticamente o custo e o tempo de prospecção manual.

No contexto do ecossistema TechSites, o TechProspect resolve o problema de escala na aquisição de clientes: como identificar, de forma rápida e eficiente, quais negócios locais em uma determinada região ainda não possuem site profissional ou presença digital adequada.

**Diferencial para o mercado brasileiro:** Integração nativa com a base de dados da Receita Federal via CNPJ, permitindo a coleta de dados completos de empresas (razão social, segmento, localização, contato) com alta precisão e conformidade legal.

---

### 4.2 Público-Alvo

| Segmento | Perfil |
|----------|--------|
| **Primário** | Equipe comercial TechSites (prospecção ativa de novos clientes de site) |
| **Secundário** | Franqueados e revendedores white-label que precisam construir bases locais de leads |
| **Terciário** | Agências de marketing digital e consultores independentes que vendem serviços digitais para PMEs |

---

### 4.3 Modelo de Receita

| Plano | Preço/mês | Capacidade |
|-------|----------|------------|
| **Starter** | $49 | Até 500 leads/mês, 2 canais de coleta |
| **Pro** | $149 | Até 2.000 leads/mês, todos os canais, enriquecimento básico |
| **Enterprise** | $399 | Leads ilimitados, enriquecimento avançado, integração CRM, API |

**Receitas complementares:**

- Enriquecimento de dados por crédito (email, telefone, LinkedIn)
- Exportações avançadas para CRMs específicos (Salesforce, HubSpot, RD Station)
- Listas segmentadas por nicho e região, vendidas como produto standalone

---

### 4.4 Stack Técnica

| Camada | Tecnologia |
|--------|-----------|
| **Frontend** | React (painel de gestão de leads e campanhas) |
| **Backend** | Python / FastAPI (orquestração de coleta multi-canal) |
| **Fonte BR** | API Receita Federal (busca por CNPJ, razão social, segmento, endereço) |
| **Fontes internacionais** | Google Maps API, LinkedIn Data, web public listings |
| **Enriquecimento** | Serviços de validação de email e telefone (Hunter.io, Clearbit) |
| **CRM Output** | Exportação CSV, integração Zapier, webhooks para RD Station / HubSpot |
| **Armazenamento** | PostgreSQL + Redis (cache de consultas frequentes) |

**Canais de coleta suportados:**

- 🇧🇷 Receita Federal (CNPJ) — dados completos de PJ no Brasil
- 📍 Google Maps / Places — negócios locais por categoria e região
- 🔗 LinkedIn — profissionais e empresas por cargo, setor e localização
- 🌐 Web scraping de diretórios públicos — listas de negócios por segmento
- 📋 Upload manual de listas CSV — importação de bases existentes

---

### 4.5 Estado Atual

A plataforma está em fase de **desenvolvimento e documentação**. O módulo de integração com a Receita Federal via CNPJ é o componente mais maduro, com protótipos funcionais. A arquitetura multi-canal está mapeada e a modelagem de dados para leads enriquecidos está documentada. O MVP priorizará o canal Receita Federal + Google Maps, com exportação CSV para uso imediato pela equipe de vendas TechSites.

---

### 4.6 Roadmap / Próximos Passos

| Prioridade | Iniciativa | Prazo Estimado |
|-----------|-----------|----------------|
| 🔴 Alta | MVP: coleta CNPJ + Google Maps + exportação CSV | Q1 |
| 🔴 Alta | Filtro por "possui site" / "sem site" (detecção automática) | Q1 |
| 🟡 Média | Enriquecimento de email e telefone via APIs externas | Q2 |
| 🟡 Média | Integração nativa com RD Station e HubSpot | Q2 |
| 🟡 Média | Score de qualificação de lead (AI-based) | Q2 |
| 🟢 Baixa | Módulo de sequência de outreach automático (email + WhatsApp) | Q3 |
| 🟢 Baixa | Dashboard de analytics: taxa de conversão por canal e segmento | Q3 |

---

### 4.7 Integração com Outras Unidades do Hub

- **TechSites.ai:** O TechProspect é o motor de aquisição de clientes da TechSites. Leads qualificados são enviados automaticamente ao funil de vendas com proposta pré-formatada baseada no segmento e template correspondente.
- **Directory Hub:** Negócios listados nos diretórios locais podem ser identificados como leads para upgrade de listing ou aquisição de site profissional.
- **SEOContent:** Relatórios de análise SEO de concorrentes diretos dos leads, gerados pelo SEOContent, são usados como material de pitch personalizado na prospecção.

---

## 5. DIRECTORY HUB — CENTRAL DE DIRETÓRIOS LOCAIS

**URL:** [directory.places.guide](https://directory.places.guide)
**Status:** ✅ Produção — Piloto `dubai.fond.coffee` ativo

---

### 5.1 Visão Geral / Proposta de Valor

O Directory Hub é um sistema de geração e gestão de diretórios locais altamente escalável, capaz de criar ecossistemas completos de listagem de negócios para qualquer cidade, segmento ou nicho. A arquitetura central usa uma combinação de domínios "coringa" e subdomínios para gerar, de forma programática, um diretório completo para qualquer combinação de cidade e segmento.

A lógica é simples e poderosa: `cidade.dominio` = novo diretório ativo. Com os domínios coringa disponíveis no hub, é possível lançar centenas de diretórios locais em escala, cada um com identidade própria, listings reais e monetização independente.

**Exemplo em produção:** [dubai.fond.coffee](https://dubai.fond.coffee) — Dubai Coffee Directory, com 35 páginas estáticas, 25 listings de cafeterias, mapas interativos via Leaflet.js e SEO local otimizado.

---

### 5.2 Público-Alvo

| Segmento | Perfil |
|----------|--------|
| **Visitantes** | Consumidores locais e turistas que buscam negócios por cidade/segmento |
| **Anunciantes** | Negócios que pagam por listings premium, destaque e anúncios display |
| **Franqueados** | Operadores regionais que adquirem um diretório local como negócio próprio |
| **Parceiros** | Afiliados que promovem listings e recebem comissão por conversão |

---

### 5.3 Modelo de Receita

O Directory Hub opera com quatro streams de receita distintos e complementares:

#### 5.3.1 Publicidade Display

Slots de anúncios padrão IAB integrados em todas as páginas dos diretórios:

| Formato | Posição | CPM Estimado |
|---------|---------|-------------|
| 300×250 | Sidebar, entre listings | $2–$5 CPM |
| 300×600 | Sidebar expandido | $4–$8 CPM |
| 728×90 | Leaderboard topo/rodapé | $2–$4 CPM |

#### 5.3.2 Listings Premium

| Tipo | Preço | Benefícios |
|------|-------|-----------|
| **Free** | Gratuito | Listagem básica, 1 foto, endereço |
| **Standard** | $9/mês | 5 fotos, descrição completa, link para site |
| **Featured** | $29/mês | Destaque no topo da categoria, badge, botão CTA |
| **Sponsored** | $79/mês | Banner de categoria, notificações para usuários, analytics |

#### 5.3.3 Venda de Sites Individuais

Negócios listados no diretório são convertidos em clientes TechSites via oferta de site profissional — cross-sell direto entre as unidades do hub.

#### 5.3.4 Marketing de Afiliados

Integração com programas de afiliados de reservas, delivery, e-commerce e serviços locais. Revenue share de 5–15% por conversão.

---

### 5.4 Stack Técnica

| Camada | Tecnologia |
|--------|-----------|
| **Frontend** | HTML5, CSS3, JavaScript vanilla — sites 100% estáticos |
| **Mapas** | Leaflet.js com tiles OpenStreetMap (sem custo de API) |
| **Build** | Python scripts para geração em lote de páginas de diretório |
| **Hospedagem** | Cloudflare Pages (deploy automático, CDN global, HTTPS) |
| **DNS** | Cloudflare (gestão centralizada de todos os domínios coringa) |
| **SEO** | Sitemap XML automático, structured data Schema.org, meta tags por página |

**Domínios Coringa do Hub:**

| Domínio | Segmento Principal | Exemplo de Uso |
|---------|-------------------|----------------|
| `fond.coffee` | Cafeterias e coffee shops | `dubai.fond.coffee`, `sp.fond.coffee` |
| `ama.cafe` | Cafés e cultura de café | `tokyo.ama.cafe`, `rio.ama.cafe` |
| `places.guide` | Guia geral de lugares | `miami.places.guide`, `lisboa.places.guide` |
| `ht.tips` | Hotéis e hospedagens | `cancun.ht.tips`, `floripa.ht.tips` |
| `hho.expert` | Especialistas e serviços | `sp.hho.expert`, `nyc.hho.expert` |
| `saas.tips` | Produtos SaaS e tech | Hub de produtos do ecossistema |
| `waas.tips` | Websites as a Service | Portal de serviços de sites |

---

### 5.5 Projeto Piloto: dubai.fond.coffee

O primeiro diretório em produção do hub é o **Dubai Coffee Directory** (`dubai.fond.coffee`), que serve como modelo de referência para todos os novos diretórios a serem lançados.

**Especificações do piloto:**

| Métrica | Valor |
|---------|-------|
| Páginas estáticas | 35 |
| Listings ativos | 25 cafeterias em Dubai |
| Mapas interativos | Leaflet.js com marcadores geolocalização |
| SEO | Otimizado para "coffee shops in Dubai", "best cafes Dubai" |
| Monetização ativa | Anúncios display (slots configurados) |
| Língua | Inglês (EN-US) |

O piloto validou o processo completo de build, deploy e SEO técnico do modelo de diretório, estabelecendo o template base para expansão para novos domínios e cidades.

---

### 5.6 Estado Atual

O Directory Hub está em **produção** com o piloto `dubai.fond.coffee` ativo. O sistema de build para novos diretórios está funcional. A expansão para novos domínios e cidades está planejada para Q1/Q2, priorizando segmentos de alta demanda de busca local (cafeterias, restaurantes, hotéis) e cidades com alto volume de turismo.

---

### 5.7 Roadmap / Próximos Passos

| Prioridade | Iniciativa | Prazo Estimado |
|-----------|-----------|----------------|
| 🔴 Alta | Lançar 10 novos diretórios (novas cidade+domínio combos) | Q1 |
| 🔴 Alta | Painel de self-service para negócios criarem/gerenciarem listings | Q1 |
| 🟡 Média | Integração com Google AdSense e redes de anúncios premium | Q2 |
| 🟡 Média | Automação de coleta de listings via TechProspect | Q2 |
| 🟡 Média | Sistema de reviews e avaliações de negócios | Q2 |
| 🟢 Baixa | App mobile (PWA) para visitantes dos diretórios | Q3 |
| 🟢 Baixa | Modelo de franquia regional para operadores independentes | Q3 |

---

### 5.8 Integração com Outras Unidades do Hub

- **TechProspect:** Dados de negócios coletados pelo TechProspect populam automaticamente os listings dos diretórios, acelerando o tempo de lançamento de novos diretórios.
- **SEOContent:** Artigos e guias locais gerados pelo SEOContent (ex: "Os 10 melhores cafés de Dubai") são publicados como conteúdo editorial nos diretórios, aumentando autoridade de domínio e tráfego orgânico.
- **TechSites.ai:** Negócios com listing no diretório são abordados com oferta de site profissional, gerando pipeline de vendas para a plataforma TechSites.
- **Hub.TechSites.ai:** O portal central documenta e exibe todos os diretórios ativos do hub, servindo como vitrine do produto para potenciais franqueados.

---

## 6. HUB.TECHSITES.AI — PORTAL CENTRAL

**URL:** [hub.techsites.ai](https://hub.techsites.ai)
**Status:** 🚧 Em Construção

---

### 6.1 Visão Geral / Proposta de Valor

O Hub.TechSites.ai é o portal central do ecossistema — a "sede digital" de toda a operação. Seu papel é triplo: (1) documentar e organizar todo o conhecimento operacional do hub para a equipe interna, (2) servir como showcase profissional para parceiros, investidores e potenciais franqueados, e (3) centralizar o material white-label necessário para que revendedores operem suas instâncias do ecossistema com autonomia.

O portal é tanto um produto interno (intranet do ecossistema) quanto uma ferramenta de vendas B2B para o mercado de franquias digitais.

---

### 6.2 Público-Alvo

| Segmento | Perfil |
|----------|--------|
| **Interno** | Equipe TechSites: desenvolvedores, comercial, suporte, parceiros operacionais |
| **Franqueados** | Empreendedores que adquirem a licença white-label do ecossistema |
| **Parceiros** | Agências, investidores e integradores que precisam de documentação técnica e comercial |

---

### 6.3 Conteúdo Planejado

| Seção | Descrição |
|-------|-----------|
| **Dashboard do Ecossistema** | Visão consolidada de métricas de todas as 5 unidades |
| **Documentação Técnica** | Guias de build, deploy, manutenção e integração de cada produto |
| **Biblioteca de Prompts** | Prompts testados para geração de conteúdo, prospecção e operação com IA |
| **Kit White-Label** | Materiais, templates e instruções para rebranding completo |
| **Vitrine de Portfolio** | Galeria de sites, diretórios e produtos entregues pelo ecossistema |
| **Área de Franqueados** | Portal de onboarding, treinamento e suporte para franqueados ativos |
| **Central de Suporte** | Tickets, FAQ e base de conhecimento para clientes de todos os produtos |

---

### 6.4 Stack Técnica

| Camada | Tecnologia |
|--------|-----------|
| **Frontend** | SPA estática (HTML/CSS/JS) com hash routing — padrão V3 do ecossistema |
| **Autenticação** | JWT + Cloudflare Access (para áreas restritas a franqueados e equipe) |
| **Hospedagem** | Cloudflare Pages |
| **Documentação** | Markdown (.md) com renderização client-side |
| **Domínio** | Subdomínio de `techsites.ai` |

---

### 6.5 Estado Atual

O portal está em **construção**. A estrutura de informação foi definida, os primeiros documentos descritivos estão sendo produzidos (incluindo este documento), e o design base segue o padrão visual V3 do ecossistema. O lançamento do MVP está previsto para Q1.

---

### 6.6 Roadmap / Próximos Passos

| Prioridade | Iniciativa | Prazo Estimado |
|-----------|-----------|----------------|
| 🔴 Alta | MVP do portal: home, documentação, portfolio e contato | Q1 |
| 🔴 Alta | Biblioteca de prompts operacionais com categorização | Q1 |
| 🟡 Média | Área restrita de franqueados com materiais white-label | Q2 |
| 🟡 Média | Dashboard de métricas consolidadas do ecossistema | Q2 |
| 🟢 Baixa | Sistema de onboarding gamificado para novos franqueados | Q3 |

---

### 6.7 Integração com Outras Unidades do Hub

O Hub.TechSites.ai é a única unidade que integra todas as demais de forma bidirecional — ele não apenas exibe informações de cada produto, mas fornece ferramentas operacionais (prompts, templates, documentação) que amplificam a capacidade de entrega de cada unidade.

---

## 7. DIAGRAMA DO ECOSSISTEMA

O diagrama abaixo ilustra como as cinco unidades de negócio se conectam e se alimentam mutuamente, formando um ciclo de valor completo.

```
╔══════════════════════════════════════════════════════════════════════════╗
║                        HUB.TECHSITES.AI                                  ║
║              Portal Central | Documentação | White-Label                  ║
║                        (Camada de Orquestração)                           ║
╚══════════╦═══════════════════════════╦═══════════════════╦══════════════╝
           ║                           ║                   ║
           ▼                           ▼                   ▼
  ┌─────────────────┐       ┌──────────────────┐  ┌───────────────────┐
  │  TECHPROSPECT   │       │  TECHSITES.AI    │  │   DIRECTORY HUB   │
  │  (Prospecção)   │──────▶│  (Construtor     │  │  (Diretórios      │
  │                 │       │   de Sites)      │  │   Locais)         │
  │ - CNPJ/Receita  │       │                  │  │                   │
  │   Federal (BR)  │       │ - 10 templates   │  │ - fond.coffee     │
  │ - Google Maps   │       │ - $299–$799      │  │ - places.guide    │
  │ - LinkedIn      │       │ - batch-build.py │  │ - ht.tips         │
  └────────┬────────┘       └────────┬─────────┘  └────────┬──────────┘
           │                         │                      │
           │  Leads qualificados     │  Sites com blog      │  Listings +
           │  ─────────────────────▶ │  ◀────────────────── │  Conteúdo local
           │                         │                      │
           └──────────────┬──────────┘                      │
                          │                                  │
                          ▼                                  ▼
                ┌──────────────────────────────────────────────┐
                │              SEOCONTENT                       │
                │         (Conteúdo SEO Automatizado)           │
                │                                               │
                │  - Artigos de blog para sites TechSites       │
                │  - Conteúdo editorial para diretórios         │
                │  - Material de pitch para prospecção          │
                └──────────────────────────────────────────────┘

═══════════════════════════════════════════════════════════════
FLUXO DE VALOR PRINCIPAL:

TechProspect → [identifica leads]
    ↓
TechSites.ai → [converte lead em cliente, entrega site]
    ↓
SEOContent → [gera conteúdo para o site, aumenta tráfego]
    ↓
Directory Hub → [lista o negócio, gera backlinks e visibilidade]
    ↓
Hub.TechSites.ai → [documenta, treina franqueados, escala o modelo]
═══════════════════════════════════════════════════════════════
```

### 7.1 Tabela de Integrações

| De → Para | Tipo de Integração | Dado Transferido |
|-----------|-------------------|-----------------|
| TechProspect → TechSites | Automática | Leads qualificados com segmento e contato |
| TechProspect → Directory Hub | Automática | Listings de negócios para novos diretórios |
| TechSites → Directory Hub | Cross-sell | Clientes com site → listagem gratuita no diretório |
| Directory Hub → TechSites | Upsell | Negócios sem site → proposta TechSites |
| SEOContent → TechSites | API/Push | Artigos publicados automaticamente nos blogs |
| SEOContent → Directory Hub | API/Push | Conteúdo editorial para páginas de cidade/segmento |
| SEOContent → TechProspect | Dados | Relatórios SEO usados como material de pitch |
| Hub → Todas | Governança | Prompts, templates, documentação e treinamento |

---

## 8. VISÃO WHITE-LABEL E FRANQUIA

### 8.1 O Pacote White-Label TechSites A.I.

O ecossistema TechSites foi construído desde o início com a escalabilidade em mente — cada componente é rebrandeável e pode ser operado por um franqueado independente sob sua própria marca, com suporte técnico e operacional centralizado.

O **Pacote White-Label** permite que um empreendedor ou agência digital adquira o direito de operar uma instância completa do ecossistema em sua região, com:

- Acesso à plataforma TechSites com seus próprios templates e marca
- Instância do SEOContent configurada para sua base de clientes
- Acesso ao TechProspect com quota mensal de leads
- Um ou mais diretórios locais sob domínios do hub
- Acesso à área de franqueados no Hub.TechSites.ai
- Suporte técnico, atualizações e materiais de marketing

### 8.2 Modelos de Franquia

| Modelo | Investimento Inicial | Receita Estimada/mês | Perfil Ideal |
|--------|---------------------|----------------------|-------------|
| **Micro** | $499 | $500–$1.500 | Freelancer ou consultor individual |
| **Local** | $1.499 | $1.500–$5.000 | Agência pequena, 1–5 pessoas |
| **Regional** | $3.999 | $5.000–$15.000 | Agência média, cidade ou estado |
| **Master** | $9.999 | $15.000+ | Operador multi-regional, sub-franquias |

### 8.3 O Que Está Incluído no Kit White-Label

| Componente | Descrição |
|-----------|-----------|
| **Código-fonte** | Acesso aos repositórios de todos os templates e scripts de build |
| **Documentação técnica** | Guias de instalação, configuração e manutenção de todos os produtos |
| **Biblioteca de prompts** | 50+ prompts testados para operação com IA em cada unidade do hub |
| **Materiais de marketing** | Landing pages, apresentações, propostas comerciais editáveis |
| **Treinamento** | Acesso ao portal de treinamento no Hub.TechSites.ai |
| **Suporte** | Canal prioritário com a equipe TechSites (Slack ou email) |
| **Atualizações** | Recebimento automático de novos templates, funcionalidades e integrações |

### 8.4 Proposta de Valor para o Franqueado

O franqueado TechSites não precisa:

- ❌ Desenvolver tecnologia do zero
- ❌ Criar templates e materiais de apresentação
- ❌ Construir pipelines de automação e build
- ❌ Definir estratégia de monetização

O franqueado pode focar 100% em:

- ✅ Prospecção e relacionamento com clientes locais
- ✅ Operação comercial (vendas, contratos, renovações)
- ✅ Customização superficial para sua região ou nicho
- ✅ Construção de sua base recorrente de clientes

### 8.5 Processo de Onboarding do Franqueado

```
1. ASSINATURA DO CONTRATO
   └─ NDA + Contrato de Franquia + Configuração de Acesso

2. SETUP TÉCNICO (1–3 dias)
   └─ Fork dos repositórios, configuração de domínios, deploy inicial

3. TREINAMENTO (1 semana)
   └─ Acesso ao Hub.TechSites.ai, onboarding guiado, live sessions

4. PRIMEIRO CLIENTE (semana 2–4)
   └─ Suporte hands-on na entrega do primeiro site

5. OPERAÇÃO AUTÔNOMA
   └─ Suporte contínuo, atualizações mensais, comunidade de franqueados
```

---

## 9. CONTATO E GOVERNANÇA

### 9.1 Liderança

| Cargo | Nome | Contato |
|-------|------|---------|
| **CEO & Fundador** | Reynaldo Dallin | webbrasil.org@gmail.com |

### 9.2 Canais de Comunicação

| Canal | Uso |
|-------|-----|
| **Email** | webbrasil.org@gmail.com — comercial, parcerias, franquias |
| **Hub.TechSites.ai** | Documentação técnica, onboarding, suporte a franqueados |
| **GitHub** | Repositórios de código, issues técnicas, pull requests |

### 9.3 Governança de Produto

Cada unidade de negócio tem seu próprio ciclo de desenvolvimento e roadmap, coordenado centralmente via Hub.TechSites.ai. As decisões de produto são tomadas considerando o impacto nas integrações do ecossistema — nenhuma mudança breaking em APIs internas é publicada sem avaliação do impacto nas demais unidades.

### 9.4 Versionamento e Documentação

| Artefato | Política |
|----------|---------|
| Templates TechSites | Versionamento semântico (v4.1, v4.2...) com changelog |
| Scripts de build | Git tags por release, documentação inline |
| Este documento | Atualizado a cada novo produto ou mudança de estado relevante |
| APIs internas | OpenAPI spec mantida no Hub, versionada por major |

---

## APÊNDICE A — GLOSSÁRIO

| Termo | Definição |
|-------|-----------|
| **Hub** | O conjunto das 5 unidades de negócio operando de forma integrada |
| **Template** | Site pré-construído para um segmento específico (coffee, dental, etc.) |
| **batch-build.py** | Script Python que gera múltiplos sites a partir de um CSV de dados |
| **WYSIWYG** | Editor visual "What You See Is What You Get" — edição sem código |
| **Cloudflare Pages** | Plataforma de hospedagem estática com CDN global da Cloudflare |
| **Hash routing** | Técnica de SPA onde a navegação usa `#/rota` sem recarregar a página |
| **Listing** | Entrada de um negócio em um diretório local |
| **White-label** | Produto rebrandeado e revendido sob a marca de um terceiro |
| **CNPJ** | Cadastro Nacional da Pessoa Jurídica — identificador de empresas no Brasil |
| **CPM** | Custo por Mil impressões — métrica de publicidade display |

---

## APÊNDICE B — DOMÍNIOS E URLS DO ECOSSISTEMA

| Produto | URL | Status |
|---------|-----|--------|
| TechSites.ai (principal) | https://techsites.ai | ✅ Produção |
| SEOContent | https://seocontent.saas.tips | 🔧 Desenvolvimento |
| TechProspect | https://techprospect.saas.tips | 🔧 Desenvolvimento |
| Directory Hub | https://directory.places.guide | ✅ Produção |
| Piloto Dubai Coffee | https://dubai.fond.coffee | ✅ Produção |
| Hub Central | https://hub.techsites.ai | 🚧 Em Construção |

---

*Documento gerado em: 2025 | TechSites A.I. — Todos os direitos reservados*
*Contato: Reynaldo Dallin — webbrasil.org@gmail.com*
