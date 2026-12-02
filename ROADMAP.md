# Roadmap Técnico — Rodapé Responsivo Fácil (`rodape-responsivo-facil`)

## 1. Resumo Executivo e Estado Atual
- **Status:** Ativo / Produção (`segredin.com`)
- **Estado de Sincronização:** Sincronizado em **GitLab (`origin`) + GitHub (`github`)** públicos (`segreverso/rodape-responsivo-facil` e `Segreverso/rodape-responsivo-facil`).

---

## 2. Histórico de Evolução
| Data | Commit | Resumo |
|---|---|---|
| Maio/2026 | `af675e1` | Customização com preset `segredin-footer-settings.json` e compatibilidade Glimmer (`below-footer`, `below-login`) |
| Dez/2026 | `df6888a` | Inclusão no workspace local + documentação `README.md` e `ROADMAP.md` em PT-BR e espelho público no GitHub |

---

## 3. Decisões Arquiteturais
- **Preset Versionado (`segredin-footer-settings.json`):** Permite restaurar rapidamente toda a árvore de links e ícones SVG (`fab-instagram|fab-youtube|fab-tiktok|fab-spotify`) se o componente for reinstalado.
- **Compatibilidade Dark/Light Mode:** Usa tokens nativos do Discourse e ajustes de herança documentados em `.agent/skills/segredin-patterns`.

---

## 4. Débitos Técnicos e Riscos
- **Link do Threads usando ícone `fab-instagram`:** Em `segredin-footer-settings.json`, o item *Threads* reutiliza `fab-instagram` (avaliar adicionar ícone nativo `fab-threads` se disponível na versão do FontAwesome do Discourse).
- **Alinhamento com Upstream:** Verificar periodicamente updates do `discourse/Discourse-easy-footer` para compatibilidade com novas versões do core.

---

## 5. Backlog por Fases

### ✅ Fase 0 — Base em Produção (Concluído)
- [x] Componente instalado e configurado com `segredin-footer-settings.json`
- [x] Clonado para o workspace central (`d:\Projetos de Agentes\rodape-responsivo-facil`)

### 🎯 Fase 1 — Espelhamento Público e Ajustes Finos (Em Andamento)
- [x] Criar repositório público `Segreverso/rodape-responsivo-facil` no GitHub e sincronizar branch `main` com GitLab (`origin`) e GitHub (`github`)
- [ ] Revisar se algum link do rodapé precisa incluir o Portal da Rádio MMM ou Blog Segredin
- [ ] Avaliar atualização do ícone do Threads para `fab-threads` (caso suportado pelo Discourse atual)

### 🔧 Fase 2 — Automação e Testes (Médio Prazo)
- [ ] Validar testes existentes (`spec/` e `test/`) após futuras atualizações do Discourse
- [ ] Sincronizar eventuais melhorias upstream do `Discourse-easy-footer` mantendo `segredin-footer-settings.json`
