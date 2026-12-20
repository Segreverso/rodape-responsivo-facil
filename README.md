# Rodapé Responsivo (Discourse) (`rodape-responsivo-facil`)

> **Resumo:** Componente de tema para Discourse baseado no *Easy Responsive Footer* (licença MIT) e adaptado com as configurações oficiais do **Segredin.com** (`segredin-footer-settings.json`). Ele exibe um rodapé institucional responsivo com colunas de navegação, links legais e ícones das redes sociais da comunidade, integrando-se tanto ao tema escuro quanto ao claro.

---

## 📋 Ficha Técnica
| Item | Detalhe |
| :--- | :--- |
| **Stack** | Discourse Theme Component (`about.json`), Glimmer (`.gjs`), SCSS, YAML (`settings.yml`), RSpec / QUnit |
| **Status** | Ativo em Produção (`segredin.com`) |
| **Ecossistema** | Segredin (`segredin.com`) |
| **Repositório** | `git@gitlab.com:segreverso/rodape-responsivo-facil.git` (Público) \| Espelho `git@github.com:Segreverso/rodape-responsivo-facil.git` (Público) |
| **Relacionados** | [custom-css](../custom-css/README.md) \| [Tópico Meta Original](https://meta.discourse.org/t/easy-responsive-footer/95818) \| [ROADMAP.md](ROADMAP.md) |

---

## ✨ Funcionalidades Principais
- **Layout Responsivo em Grid:** Organiza 3 colunas principais no Desktop e 2 colunas limpas no Mobile, evitando margens residuais nos wrappers nativos do Discourse.
- **Preset Versionado (`segredin-footer-settings.json`):** Reúne as seções *Explorar*, *Ajuda*, *Acesso*, *Small Links* (Privacidade, ToS, Diretrizes, Sobre) e redes sociais (`Instagram`, `YouTube`, `TikTok`, `Threads`, `Podcast Spotify` / `@osegredin`, Segredin Cast).
- **Arquitetura Glimmer Moderna:** Utiliza `custom-footer.gjs` nos outlets `below-footer` e `below-login`, com suporte a `show_footer_on_login_required_page`, tradução em `locales/pt_BR.yml` e 4 migrations de settings.

---

## 🗂️ Estrutura do Projeto
```text
rodape-responsivo-facil/
├── about.json
├── settings.yml
├── segredin-footer-settings.json              # Preset das configurações usadas no Segredin.com
├── common/common.scss
├── mobile/mobile.scss
├── javascripts/discourse/
│   ├── components/custom-footer.gjs
│   └── connectors/{below-footer,below-login}/
├── locales/                                   # Inclui pt_BR.yml
├── migrations/settings/                       # 4 migrations de schema de settings
├── preview/footer-preview.html
├── spec/ & test/                              # Testes RSpec e QUnit
├── README.md
└── ROADMAP.md
```

---

## 🚀 Como Usar / Deploy
1. No Discourse, acesse **Admin → Personalizar → Temas → Componentes** e instale via repositório público `https://gitlab.com/segreverso/rodape-responsivo-facil.git`.
2. Vincule o componente aos temas ativos do Segredin (Dark e Light).
3. Caso o componente seja reinstalado do zero, utilize `segredin-footer-settings.json` como referência para restaurar os links institucionais e ícones sociais no painel Admin.

---

## 🗺️ Planejamento
Acompanhe o andamento, prioridades e próximos passos no [ROADMAP.md](ROADMAP.md).
