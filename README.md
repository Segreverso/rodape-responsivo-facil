# Rodapé Responsivo Fácil (`rodape-responsivo-facil`)

## Visão Geral
Theme Component para Discourse baseado no componente oficial *Easy Responsive Footer* (`about.json`, licença MIT), customizado com as configurações do **Segredin.com** (`segredin-footer-settings.json`) para exibir um rodapé institucional responsivo com seções de navegação, links legais e redes sociais oficiais (`@osegredin`, Segredin Cast).

- **Repositório GitLab (`origin`):** `git@gitlab.com:segreverso/rodape-responsivo-facil.git` (**Público**)
- **Espelho GitHub Recomendado:** `Segreverso/rodape-responsivo-facil` (**Público** — criar no GitHub se desejar espelho duplo como `discourse-points-segredin` e `radio-mmm`)
- **Tópico Meta Original:** https://meta.discourse.org/t/easy-responsive-footer/95818
- **Ecossistema:** Segredin (`segredin.com`) | [custom-css](../custom-css/README.md)

---

## Principais Funcionalidades
- **Layout Responsivo em Grid:** 3 colunas principais no Desktop e adaptação limpa para 2 colunas no Mobile (evitando margens residuais nos wrappers do Discourse).
- **Configuração via `settings.yml` + `segredin-footer-settings.json`:** Seções *Explorar*, *Ajuda*, *Acesso*, *Small Links* (Privacidade, ToS, Diretrizes, Sobre) e ícones sociais (`Instagram`, `YouTube`, `TikTok`, `Threads`, `Podcast Spotify`).
- **Arquitetura Glimmer Moderna:** Componentes `.gjs` (`custom-footer.gjs`) nos outlets `below-footer` e `below-login`, com suporte a `show_footer_on_login_required_page` e migrations de settings.

---

## Estrutura de Arquivos
```text
rodape-responsivo-facil/
├── about.json
├── settings.yml
├── segredin-footer-settings.json              # Backup/preset das configurações usadas no Segredin.com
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

## Instalação e Configuração no Discourse
1. Instale em **Admin → Personalizar → Temas → Componentes** via repositório público `https://gitlab.com/segreverso/rodape-responsivo-facil.git`.
2. Vincule aos temas ativos do Segredin (Dark e Light).
3. Use `segredin-footer-settings.json` como referência caso precise restaurar os links institucionais e redes sociais no painel Admin.

---

## Documentação e Planejamento
Consulte estado de sincronização com o GitHub, upstream e próximos passos em [ROADMAP.md](ROADMAP.md).
