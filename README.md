# Exercício 3.1 — Service Blueprint AS-IS de um Serviço Público

**Aluno:** Andrei Rodrigues
**Disciplina:** IDP-TD 2026 — Governo Digital e Transformação de Serviços Públicos no Brasil (IDP)
**Serviço escolhido:** Atendimento ao Seguro-Desemprego pela URA da Caixa — canal telefônico
Atendimento CAIXA Cidadão (0800 726 0207), operado pela Caixa Econômica Federal (agente pagador);
benefício gerido pelo Ministério do Trabalho e Emprego (MTE) e custeado pelo FAT.
Continuação do exercício 2.1 (mapa de atores).

**Assistentes usados:** assistente 1 = Gemini (Google); assistente 2 = Claude (Anthropic).

- O Gemini foi usado pela API do Google AI Studio (Gemini 3.8 Flash na Parte A e na v1; Gemini 3.6
  Flash na versão final da v2, na v3 e na Parte C), com duas ferramentas de busca e de leitura de
  páginas executadas localmente por um script. Não foi usado o modo Deep Research da interface web.
- A v2 e a v3 publicadas são reemissões do próprio Gemini; o cabeçalho de cada arquivo diz por quê.
- Os relatórios do Gemini estão colados sem edição.
- O Claude escreveu as duas auditorias, conferindo as afirmações em fonte primária.
- **Parte C:** a sessão `grill-me` foi conduzida pelo Claude, e **as perguntas foram respondidas
  pelo Gemini, por delegação do aluno**. As respostas da transcrição não são do aluno.
- Ninguém ligou para o 0800: a árvore da URA não foi verificada e aparece como hipótese.

---

## Índice dos entregáveis

### Parte A — Meta-prompt
- [A_meta_prompt.md](A_meta_prompt.md) — meta-prompt enviado ao Gemini e o prompt de pesquisa que ele gerou

### Parte B — Deep research adversarial (v1 → audit_v1 → v2 → audit_v2 → v3)
- [B_relatorio_assistente_v1.md](B_relatorio_assistente_v1.md) — pesquisa original do assistente 1 (como o serviço opera hoje)
- [B_relatorio_auditoria_v1.md](B_relatorio_auditoria_v1.md) — auditoria da v1 pelo assistente 2
- [B_relatorio_assistente_v2.md](B_relatorio_assistente_v2.md) — revisão do assistente 1 após audit_v1
- [B_relatorio_auditoria_v2.md](B_relatorio_auditoria_v2.md) — segunda auditoria (sobre a v2) pelo assistente 2
- [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md) — versão final do assistente 1 após audit_v2

### Parte C — Service Blueprint AS-IS via `/grill-me`
- [C_grill_transcript.md](C_grill_transcript.md) — transcrição integral da sessão `/grill-me` (9 rodadas)
- [C_blueprint_asis.md](C_blueprint_asis.md) — Service Blueprint **AS-IS** (5 camadas, 3 linhas, 8 etapas, 11 fail points)

### Parte D — Diagrama
- [D_diagrama_asis.md](D_diagrama_asis.md) — diagrama da jornada a partir dos itens da Parte C (mermaid)

---

## Configuração do autograder

- Marcador presente: [`.autograde-exercise`](.autograde-exercise) (conteúdo: `3.1`)

Para validar localmente:

```bash
autograde validar 3.1
```
