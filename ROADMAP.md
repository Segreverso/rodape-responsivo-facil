# Roadmap — Rodapé Responsivo (Discourse) (`rodape-responsivo-facil`)

## 1. Status Atual (Baseline pós-auditoria)
- **Estado:** Ativo em produção (`https://segredin.com`).
- **Baseline técnico:** Theme Component Glimmer (`.gjs`) com CSS Grid responsivo via `@media` (`1110px` / `700px`), preset `segredin-footer-settings.json` versionado, tokens nativos Dark/Light e espelhamento público ativo no GitHub (`Segreverso/rodape-responsivo-facil`).
- **Última referência:** `362f153` (`ci: add contents: write permission to d-compat-branch workflow`).

---

## 2. Concluído (Histórico + correções aplicadas)
- **Customização Segredin (`af675e1`):** Preset `segredin-footer-settings.json`, conectores Glimmer (`below-footer`, `below-login`), suporte a `show_footer_on_login_required_page` e tradução `locales/pt_BR.yml`.
- **Integração e Espelho Público (`df6888a`, `362f153`):** Inclusão no workspace, espelhamento público no GitHub e correção de permissão `contents: write` no workflow `d-compat-branch`.
- **Higiene de CSS e UI:** Layout em CSS Grid imune a conflitos externos, remoção de gaps em `#main-outlet` / `#list-area` e ocultação durante spinner de carregamento de rota.

---

## 3. Em Andamento / Próximo Ciclo
- [ ] **Revisar Links Institucionais:** Conferir se `segredin-footer-settings.json` deve incluir links diretos para o Portal da Rádio MMM (`radiommm.segredin.com`) e para o Blog Segredin (`blog.segredin.com`).
- [ ] **Atualizar Ícone do Threads:** Avaliar troca de `fab-instagram` (usado atualmente no item *Threads*) para `fab-threads`, conforme suporte da versão do FontAwesome no Discourse.

---

## 4. Backlog / Futuro
- [ ] **Sincronizar Upstream:** Acompanhar atualizações do `discourse/Discourse-easy-footer` para manter compatibilidade com novas versões do Discourse core.
- [ ] **Validar Suíte de Testes:** Executar periodicamente os testes em `spec/` (RSpec) e `test/` (QUnit) após upgrades do Discourse.
