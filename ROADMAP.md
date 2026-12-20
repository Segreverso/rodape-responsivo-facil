# Roadmap — Rodapé Responsivo (Discourse) (`rodape-responsivo-facil`)

## 📊 Painel de Status
| Indicador | Valor |
| :--- | :--- |
| **Estado Atual** | Ativo / Produção (`segredin.com`) |
| **Progresso Geral** | 1 de 3 fases concluídas (Espelhamento público concluído) |
| **Foco Imediato** | Revisar links do rodapé (Rádio MMM / Blog) e avaliar atualização do ícone do Threads. |
| **Última Referência** | `362f153` (`ci: add contents: write permission to d-compat-branch workflow`) |

---

## 🚦 Progresso por Fase
| Fase | Objetivo | Status | Progresso |
| :--- | :--- | :---: | :---: |
| **Fase 0** | Base em produção e integração ao workspace | ✅ Concluída | `100%` |
| **Fase 1** | Espelhamento público no GitHub e ajustes finos | 🎯 Em andamento | `1/3 itens` |
| **Fase 2** | Validação de testes e alinhamento com upstream | ⏳ Planejada | `0/2 itens` |

---

## 🎯 Próximos Passos (Por Prioridade)

### 🔴 Prioridade Alta
- [ ] **Revisar Links Institucionais:** Conferir se o rodapé deve incluir links diretos para o Portal da Rádio MMM ou para o Blog Segredin em `segredin-footer-settings.json`.

### 🟡 Prioridade Média
- [ ] **Atualizar Ícone do Threads:** Avaliar troca de `fab-instagram` (usado atualmente no item *Threads*) para `fab-threads`, caso suportado pela versão do FontAwesome no Discourse.
- [ ] **Sincronizar Upstream:** Verificar periodicamente atualizações do `discourse/Discourse-easy-footer` para manter compatibilidade com novas versões do core.

### 🟢 Prioridade Baixa
- [ ] **Validar Suíte de Testes:** Rodar os testes existentes em `spec/` (RSpec) e `test/` (QUnit) após futuras atualizações do Discourse.

---

## ✅ Histórico e Entregas Concluídas
| Data | Referência | Resumo |
| :--- | :--- | :--- |
| Mai/2026 | `af675e1` | Customização com preset `segredin-footer-settings.json` e compatibilidade Glimmer (`below-footer`, `below-login`) |
| Dez/2026 | `df6888a` | Inclusão no workspace local, documentação em PT-BR e criação do espelho público `Segreverso/rodape-responsivo-facil` |
| Recente | `362f153` | Ajuste de permissão `contents: write` no workflow `d-compat-branch` |

---

## 🧠 Decisões Técnicas e Riscos
- **Decisões:** Versionamento do arquivo `segredin-footer-settings.json` para restauração rápida da árvore de links e ícones SVG (`fab-instagram|fab-youtube|fab-tiktok|fab-spotify`); uso de tokens nativos do Discourse para compatibilidade Dark/Light Mode.
- **Riscos / Débitos:** Item *Threads* reutilizando o ícone `fab-instagram`; possível divergência futura com o repositório upstream `discourse/Discourse-easy-footer` em atualizações do core.
