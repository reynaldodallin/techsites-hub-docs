# 📚 TechSites A.I. — Hub de Documentação Corporativa

> **Repositório central de documentação, prompts de engenharia e referências operacionais do ecossistema TechSites A.I.**

**Responsável:** Reynaldo Dallin, CEO TechSites A.I.  
**Agente:** Max Computer (Perplexity Computer)  
**Última atualização:** 15/04/2026  

---

## 🗂️ Estrutura do Repositório

```
techsites-hub-docs/
├── README.md                          ← Este arquivo
├── descritivos/                       ← Documentação corporativa
│   ├── DESCRITIVO-ECOSSISTEMA-TECHSITES.md
│   ├── WYSIWYG-GUIA-COMPLETO.md
│   └── PROCEDIMENTO-DUPLICACAO-DIRECTORY.md
├── prompts/                           ← Prompts padrão engenharia
│   ├── PROMPT-NOVO-DIRECTORY.md
│   ├── PROMPT-NOVO-SITE-PORTFOLIO.md
│   ├── PROMPT-BATCH-BUILD.md
│   ├── PROMPT-DEPLOY-CF-PAGES.md
│   ├── PROMPT-CONFIGURAR-DOMINIO.md
│   ├── PROMPT-GERAR-CONTEUDO-SEO.md
│   ├── PROMPT-COLETA-LEADS.md
│   ├── PROMPT-WYSIWYG-SETUP.md
│   ├── PROMPT-EXPANSAO-GLOBAL.md
│   ├── PROMPT-AFILIADOS-DIRECTORY.md
│   ├── PROMPT-WHITE-LABEL-SETUP.md
│   ├── PROMPT-MANUTENCAO-FIX.md
│   ├── PROMPT-BACKUP-RESTORE.md
│   ├── PROMPT-QA-TESTING.md
│   └── PROMPT-CONTINUIDADE-SESSAO.md
├── templates/                         ← Templates de referência (CSV, configs)
└── blueprints/                        ← Blueprints V3 e anteriores
```

---

## 📖 Documentação Corporativa

| Documento | Descrição |
|-----------|-----------|
| [Descritivo do Ecossistema](descritivos/DESCRITIVO-ECOSSISTEMA-TECHSITES.md) | Visão completa das 5 unidades de negócio, modelos de receita, stack técnica e roadmap |
| [Guia WYSIWYG](descritivos/WYSIWYG-GUIA-COMPLETO.md) | Manual técnico do editor inline via CF Worker v2 |
| [Procedimento de Duplicação](descritivos/PROCEDIMENTO-DUPLICACAO-DIRECTORY.md) | Passo a passo para criar novo directory a partir do template Dubai |

---

## 🔧 Prompts Padrão Engenharia

Cada prompt é um arquivo `.md` autossuficiente que o agente Max pode ler e executar numa nova sessão.

### Criação & Build
| # | Prompt | Ação |
|---|--------|------|
| 1 | [Novo Directory](prompts/PROMPT-NOVO-DIRECTORY.md) | Criar site directory completo (cidade + nicho) |
| 2 | [Novo Site Portfolio](prompts/PROMPT-NOVO-SITE-PORTFOLIO.md) | Criar site para cliente via Template Master |
| 3 | [Batch Build](prompts/PROMPT-BATCH-BUILD.md) | Gerar múltiplos sites em lote via CSV |

### Deploy & Infraestrutura
| # | Prompt | Ação |
|---|--------|------|
| 4 | [Deploy CF Pages](prompts/PROMPT-DEPLOY-CF-PAGES.md) | Deploy no Cloudflare Pages + GitHub |
| 5 | [Configurar Domínio](prompts/PROMPT-CONFIGURAR-DOMINIO.md) | DNS, CNAME, SSL, redirects |
| 8 | [WYSIWYG Setup](prompts/PROMPT-WYSIWYG-SETUP.md) | Configurar editor WYSIWYG em qualquer site |

### Conteúdo & Leads
| # | Prompt | Ação |
|---|--------|------|
| 6 | [Gerar Conteúdo SEO](prompts/PROMPT-GERAR-CONTEUDO-SEO.md) | Artigos, meta tags, JSON-LD |
| 7 | [Coleta de Leads](prompts/PROMPT-COLETA-LEADS.md) | Prospecção multi-canal + CNPJ |

### Expansão & Monetização
| # | Prompt | Ação |
|---|--------|------|
| 9 | [Expansão Global](prompts/PROMPT-EXPANSAO-GLOBAL.md) | Clone + i18n para nova cidade/país |
| 10 | [Afiliados Directory](prompts/PROMPT-AFILIADOS-DIRECTORY.md) | Directory para produtos afiliados |
| 11 | [White-Label Setup](prompts/PROMPT-WHITE-LABEL-SETUP.md) | Pacote para agência franqueada |

### Operações & QA
| # | Prompt | Ação |
|---|--------|------|
| 12 | [Manutenção/Fix](prompts/PROMPT-MANUTENCAO-FIX.md) | Debug via rebuild paralelo |
| 13 | [Backup/Restore](prompts/PROMPT-BACKUP-RESTORE.md) | Backup GDrive + restore |
| 14 | [QA Testing](prompts/PROMPT-QA-TESTING.md) | Playwright: desktop + mobile + landscape |
| 15 | [Continuidade de Sessão](prompts/PROMPT-CONTINUIDADE-SESSAO.md) | Retomar trabalho em nova sessão |

---

## 🏢 Ecossistema TechSites A.I.

```
                    ┌──────────────────────┐
                    │   hub.techsites.ai   │
                    │   Portal Central     │
                    └──────────┬───────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                     │
  ┌───────▼───────┐  ┌────────▼────────┐  ┌────────▼────────┐
  │ TechSites.ai  │  │  Directory Hub  │  │  SEOContent     │
  │ Sites por     │  │  directory.     │  │  seocontent.    │
  │ Portfolio     │  │  places.guide   │  │  saas.tips      │
  └───────┬───────┘  └────────┬────────┘  └────────┬────────┘
          │                    │                     │
          └────────────────────┼─────────────────────┘
                               │
                    ┌──────────▼───────────┐
                    │    TechProspect      │
                    │  techprospect.       │
                    │  saas.tips           │
                    └─────────────────────┘
```

---

## ⚠️ Regras Críticas

1. **NUNCA criar CSS, JS ou HTML do zero** — sempre usar templates existentes
2. **Se quebrar: reconstruir em paralelo** — nunca tentar consertar o original
3. **Sites originais no GitHub** — consultar sempre antes de qualquer ação
4. **Eficiência de tokens** — avaliar solicitações e tomar melhor decisão

---

## 📞 Contato

**Reynaldo Dallin** — CEO TechSites A.I.  
📧 webbrasil.org@gmail.com  
🌐 techsites.ai
