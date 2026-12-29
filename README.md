# Rodapé Responsivo (Discourse) (`rodape-responsivo-facil`)

## 1. Visão Geral e Propósito
Theme Component para **Discourse** baseado no *Easy Responsive Footer* (licença MIT) e adaptado com o preset oficial do **Segredin.com** (`segredin-footer-settings.json`). Renderiza um rodapé institucional responsivo com colunas de navegação, links legais e ícones sociais da comunidade, mantendo compatibilidade automática com os temas Dark e Light.

- **Ecossistema:** Segredin (`https://segredin.com`)
- **Repositório:** `git@gitlab.com:segreverso/rodape-responsivo-facil.git` (Público) | Espelho `git@github.com:Segreverso/rodape-responsivo-facil.git` (Público)
- **Relacionados:** [custom-css](../custom-css/README.md) | [Tópico Meta Original](https://meta.discourse.org/t/easy-responsive-footer/95818)

---

## 2. Arquitetura e Fluxo Técnico
O componente utiliza a arquitetura **Ember/Glimmer** moderna do Discourse (`.gjs`) e CSS Grid desacoplado de temas externos:

1. **Plugin Outlets (`below-footer`, `below-login`):** Os conectores em `javascripts/discourse/connectors/` montam o componente `custom-footer.gjs` abaixo do conteúdo principal e, quando habilitado, na tela de login (`show_footer_on_login_required_page`).
2. **Layout em CSS Grid (`common/common.scss`):**
   - Desktop (`> 1110px`): 2 colunas principais (`first-box` para marca/blurb e `second-box` com 3 colunas de links em `.links`) + barra inferior (`third-box`) com *small links* e ícones sociais.
   - Tablet (`@media screen and (max-width: 1110px)`): empilha `first-box`, `second-box` e `third-box` em coluna única.
   - Mobile (`@media screen and (max-width: 700px)`): organiza `.second-box .links` em grid de 2 colunas e centraliza `.third-box`.
3. **Override Mobile (`mobile/mobile.scss`):** Garante `.custom-footer { display: flex !important; flex-wrap: wrap !important; }` para sobrescrever regras legadas do tema pai (Theme 145) no Discourse.

```text
rodape-responsivo-facil/
├── about.json                                 # Metadados Discourse (Easy Responsive Footer)
├── settings.yml                               # Schema das configurações do componente
├── segredin-footer-settings.json              # Preset oficial das configurações do Segredin.com
├── common/common.scss                         # Grid principal e breakpoints @media
├── mobile/mobile.scss                         # Override de exibição no mobile
├── javascripts/discourse/
│   ├── components/custom-footer.gjs
│   └── connectors/{below-footer,below-login}/
├── locales/                                   # Traduções (inclui pt_BR.yml)
├── migrations/settings/                       # 4 migrations de schema (0001..0004)
├── preview/footer-preview.html                # Pré-visualização estática local
├── spec/ & test/                              # Suítes RSpec e QUnit
├── README.md
└── ROADMAP.md
```

---

## 3. Configuração e Variáveis/Bindings
- **`about.json`:** `"name": "Easy Responsive Footer"`, `"component": true`, `"about_url": "https://meta.discourse.org/t/easy-responsive-footer/95818"`.
- **`settings.yml` & `segredin-footer-settings.json`:** Versiona seções (*Explorar*, *Ajuda*, *Acesso*), *Small Links* (Privacidade, ToS, Diretrizes, Sobre) e ícones sociais (`Instagram`, `YouTube`, `TikTok`, `Threads`, `Podcast Spotify` / `@osegredin`, Segredin Cast).
- **Migrations (`migrations/settings/`):** 4 scripts (`0001-rename-settings.js` a `0004-migrate-social-links-setting.js`) preservam compatibilidade em upgrades no Discourse.
- **Variáveis/Tokens:** Nenhuma variável de ambiente ou segredo; cores usam tokens nativos do Discourse (`--primary`, `--secondary`, `--secondary-high`, `--tertiary`).

---

## 4. Segurança, Performance e UI/UX
- **Responsividade via `@media`:** Utiliza exclusivamente `@media screen and (max-width: 1110px)` e `@media screen and (max-width: 700px)` no `common.scss` (sem dependência de `.mobile-view`).
- **Zero CDNs Externas:** Ícones sociais e de navegação usam o conjunto SVG nativo do Discourse (`.d-icon`), sem requisições externas.
- **Higiene de Layout e Rotas:** Remove margens residuais em `#main-outlet`, `#list-area` e `.list-container`, oculta barras experimentais redundantes (`.experimental-screen__bottom-*`) e esconde o rodapé durante transições (`body.has-route-loading-spinner .custom-footer`).
- **Linting e Qualidade:** Configurado com `eslint.config.mjs` e `stylelint.config.mjs`.

---

## 5. Deploy e Verificação Local
1. No Discourse, acesse **Admin → Personalizar → Temas → Componentes** e instale via repositório público `https://gitlab.com/segreverso/rodape-responsivo-facil.git`.
2. Vincule o componente aos temas ativos do Segredin (Dark e Light).
3. Para restaurar as configurações do zero, importe ou copie os valores de `segredin-footer-settings.json`.

Verificação local (quando Node/Ruby estiverem instalados):
```powershell
# Lint de estilos e JS (se dependências instaladas via pnpm)
pnpm exec stylelint "common/**/*.scss" "mobile/**/*.scss"
pnpm exec eslint javascripts
```
