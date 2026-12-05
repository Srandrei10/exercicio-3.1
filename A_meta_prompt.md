# A — Meta-prompt (exercício 3.1)

> Enviado ao assistente 1 (Gemini, Google) em 05/12/2026, com o mapa de atores do exercício 2.1
> (`C_mapa_atores.md`) anexado. O Gemini devolveu o prompt de pesquisa reproduzido na segunda
> parte, sem edição; foi esse o prompt executado para produzir `B_relatorio_assistente_v1.md`.

## Meta-prompt

Preciso que você **elabore um prompt** para uma pesquisa profunda que vou rodar em seguida, nesta mesma conversa. Não faça a pesquisa agora: quero só o prompt, pronto para colar.

**Quem sou e o que já fiz.** Sou servidor público federal e aluno de mestrado no IDP, na disciplina Governo Digital e Transformação de Serviços Públicos no Brasil. No exercício anterior mapeei os atores do serviço abaixo; o mapa de atores (20 atores, com matriz poder × interesse e pendências P1 a P6) segue anexo. Agora preciso retratar **como o serviço opera hoje**, num **Service Blueprint AS-IS** no modelo de G. Lynn Shostack (1984): cinco camadas (evidências físicas, ações do cidadão, frontstage, backstage e processos de suporte) separadas pelas linhas de interação, de visibilidade e de interação interna, com os fail points marcados. É diagnóstico, não redesenho: o retrato tem de ser fiel, com as falhas à mostra.

**O serviço (escopo fechado).** Atendimento do Seguro-Desemprego do **trabalhador formal dispensado sem justa causa** no canal telefônico **Atendimento CAIXA ao Cidadão, 0800 726 0207** (URA com transbordo para atendente), operado pela **Caixa Econômica Federal**, que é o agente pagador. O benefício é gerido pelo **Ministério do Trabalho e Emprego (MTE)** e custeado pelo **FAT**, com normas do **CODEFAT**. A jornada começa na **dispensa** e termina no **crédito da última parcela** ou na **decisão do recurso administrativo**. O foco é o que acontece antes, durante e depois da ligação ao 0800. Doméstico, resgatado, pescador e bolsa de qualificação ficam fora.

**O problema.** Minha hipótese, apoiada na auditoria do TCU sobre o serviço digital do Seguro-Desemprego (Acórdão nº 1.621/2026-Plenário), é de **demanda por falha**: o cidadão liga para quem paga (Caixa), mas quem decide habilitação, bloqueio e recurso é o MTE; a dupla digitação entre Empregador Web e eSocial gera bloqueios; e a notificação é digital (art. 8º da Res. CODEFAT nº 957/2022). O blueprint precisa mostrar **onde a falha nasce nos bastidores e onde ela aparece para o cidadão**.

**O que o prompt deve pedir, organizado para virar blueprint:**

1. **Etapas na ótica do cidadão**, começando antes do contato com o governo (quando ele é dispensado, recebe os documentos do empregador e descobre o prazo), com a ordem e o gatilho de cada etapa. De 6 a 8 etapas, incluindo as tentativas fracassadas e os retornos.
2. Para **cada etapa**: as **evidências físicas** (o que o cidadão vê, ouve ou guarda: documentos, telas, mensagens, comprovantes, cartão), as **ações do cidadão**, o **frontstage** (URA, atendente, aplicativo, posto), o **backstage** (quem faz o quê fora da vista: retaguarda da Caixa, área gestora do MTE, Dataprev, regras automáticas de bloqueio) e os **processos de suporte** (sistemas, bases de dados, contratos, normas), com os pontos de passagem entre organizações.
3. **Linha de visibilidade**: o que o cidadão vê e ouve e o que não vê. Em especial, o que o 0800 informa e o que não informa (por exemplo, o motivo do bloqueio) e se o 0800 só informa ou também recebe requerimento.
4. **Normativos de cada etapa**, com ato, artigo, trecho curto transcrito e link: Lei nº 7.998/1990, Res. CODEFAT nº 957/2022, Lei nº 13.460/2017, Lei nº 14.129/2021, Lei nº 9.784/1999 e o instrumento pelo qual o MTE contrata a Caixa para pagar o benefício. Verificar, sem presumir, se o Decreto nº 11.034/2022 (SAC) se aplica ao 0800 726 0207.
5. **Fail points**: onde o cidadão espera, repete informação, é encaminhado a outro canal, desiste ou não entende; cada um com etapa, camada, evidência e gravidade. Dizer sempre se a evidência é norma, auditoria, dado oficial, inferência ou hipótese.
6. **Tempos e volumes**: horário do 0800, prazos legais entre etapas (7 a 120 dias para requerer, 30 dias para a 1ª parcela, prazo de recurso), quantidade de requerimentos, quando houver fonte.

**Formato de saída que o prompt deve exigir:** (a) lista ordenada de etapas; (b) tabela etapa × camada com as cinco camadas; (c) tabela de fail points; (d) normativos por etapa; (e) pendências P1 a P5 abaixo, cada uma como "fechada", "parcial" ou "aberta"; (f) de 8 a 10 perguntas para a sessão de entrevista (`grill-me`) em que o blueprint será decidido; (g) lista de fontes com URL.

**Regras de evidência:** fontes primárias e oficiais (planalto.gov.br, gov.br, caixa.gov.br, portal do FAT, TCU); URL completa em toda afirmação de fato; separar fato documentado de inferência; escrever "NÃO VERIFICADO" quando não houver fonte, em vez de completar; não transcrever falas ou menus da URA que não tenham sido lidos em fonte; não identificar servidores, empregados ou atendentes pelo nome; conferir, e não copiar, o que vem do anexo.

**Pendências herdadas do exercício anterior, que a pesquisa deve tentar fechar:** árvore atual da URA do 0800 (P1); vínculo do atendente do 0800, próprio ou terceirizado (P2); integração entre Caixa e MTE/Dataprev, isto é, o que a URA e o atendente conseguem consultar (P3); volume e motivo das ligações sobre seguro-desemprego (P4); unidades atuais do MTE que gerem o programa e julgam recursos (P5).

**Limites práticos que o prompt deve respeitar.** A pesquisa será feita por você mesmo, com duas ferramentas: `web_search` (busca) e `fetch_url` (abre uma página; o parâmetro `termo` localiza um artigo dentro de uma lei longa). Há cerca de 12 rodadas de consulta, e você pode pedir várias consultas na mesma rodada; alguns PDFs não abrem. O prompt deve mandar priorizar a leitura direta das fontes oficiais e limitar o relatório a **no máximo 3.000 palavras**, em Markdown, com tabelas enxutas, porque o avaliador automático da disciplina só lê os primeiros 32 mil caracteres de cada arquivo. O próprio prompt deve ter no máximo 900 palavras.

Me devolva somente o prompt, sem comentários antes ou depois.

---

## Prompt gerado pelo Gemini a partir do meta-prompt

````markdown
Atue como pesquisador sênior em políticas públicas e transformação digital no governo brasileiro. Conduza uma pesquisa profunda para fundamentar o diagnóstico **AS-IS (Service Blueprint)** do atendimento do Seguro-Desemprego ao trabalhador formal dispensado sem justa causa, com foco na demanda por falha direcionada ao canal telefônico **Atendimento CAIXA ao Cidadão (0800 726 0207)**, operado pela Caixa Econômica Federal (agente pagador) sob gestão do Ministério do Trabalho e Emprego (MTE) e custeio do FAT/CODEFAT.

Exclua modalidades especiais (doméstico, resgatado, pescador e bolsa de qualificação). O foco é mapear onde as inconsistências de dados (ex.: Empregador Web vs. eSocial, Acórdão TCU 1.621/2026-Plenário) geram bloqueios automáticos e empurram o cidadão para o 0800 da Caixa, que apenas paga, mas não decide habilitação nem julga recursos.

### Instruções Operacionais de Pesquisa
- Utilize `web_search` e `fetch_url` de forma intensiva (consultas combinadas por rodada, priorizando páginas oficiais: `planalto.gov.br`, `gov.br`, `caixa.gov.br`, `portalfat.mte.gov.br`, `tcu.gov.br`).
- Use o parâmetro `termo` no `fetch_url` para navegar em atos extensos.
- **Rigor de evidência:** toda afirmação factual deve trazer URL completa. Classifique cada evidência como: *norma*, *auditoria*, *dado oficial*, *inferência* ou *hipótese*. Não invente dados: se não houver confirmação em fonte primária, registre explicitamente como **"NÃO VERIFICADO"**. Não transcreva menus ou falas da URA sem fonte documental oficial. Anomize atendentes e servidores.

### O que pesquisar e resolver (Pendências P1 a P5)
1. **P1 (Árvore da URA 0800 726 0207):** opções de navegação, requisitos de entrada (CPF, NIS), opções de Seguro-Desemprego e regras de transbordo para atendente humano.
2. **P2 (Vínculo do operador):** atendentes humanos do 0800 são empregados próprios da Caixa ou terceirizados? Qual o contrato/empresa gestora?
3. **P3 (Integração de sistemas Caixa × MTE/Dataprev):** o que a URA e o operador humano visualizam (apenas calendário/parcelas ou motivo detalhado de indeferimento/bloqueio)? O canal recebe requerimento/recurso ou apenas presta informação?
4. **P4 (Volumes e motivos):** estatísticas oficiais de chamadas no 0800 sobre Seguro-Desemprego, taxa de transbordo e motivos de contato/reclamações (via Fala.BR, relatórios de ouvidoria ou auditorias).
5. **P5 (Estrutura do MTE):** nomenclatura exata e competências da unidade gestora do Seguro-Desemprego e da instância recursal (Res. CODEFAT nº 957/2022, art. 28) no organograma atual.

### Estrutura do Relatório de Saída (Máximo 3.000 palavras)

Gere o relatório final estritamente em Markdown, conciso e com tabelas compactas, cobrindo as seguintes seções:

1. **Jornada do Cidadão (6 a 8 etapas):**
   - Ordene as etapas desde a dispensa e recebimento dos documentos até o crédito final ou recurso administrativo.
   - Detalhe gatilho, ações de entrada e loops de falha/recontato causados por bloqueios e notificações digitais (art. 8º da Res. CODEFAT nº 957/2022).

2. **Matriz Service Blueprint AS-IS (Modelo G. Lynn Shostack, 1984):**
   - Tabela compacta integrando as 5 camadas em cada etapa:
     - **Evidências Físicas:** documentos, SMS, telas de app, comprovantes, cartão cidadão.
     - **Ações do Cidadão:** o que o trabalhador faz.
     - *(Linha de Interação)*
     - **Frontstage:** URA 0800, atendente telefônico, agência da Caixa, app Carteira de Trabalho Digital, postos SINE.
     - *(Linha de Visibilidade)*
     - **Backstage:** retaguarda Caixa, área gestora MTE, Dataprev, batimentos e regras automáticas de bloqueio.
     - *(Linha de Interação Interna)*
     - **Processos de Suporte:** sistemas (Empregador Web, eSocial, CNIS), bases de dados, contratos, instrumentos de repasse Caixa/MTE.
   - Destaque o que fica oculto do cidadão (ex.: códigos de erro do MTE não visíveis ao atendente da Caixa).

3. **Mapeamento de Fail Points (Pontos de Falha):**
   - Tabela: [Etapa] | [Camada Shostack] | [Descrição da Falha/Gargalo] | [Gravidade: Alta/Média/Baixa] | [Tipo de Evidência] | [Fonte/URL].
   - Inclua: tempos de espera, desencontro de informações Caixa vs. MTE, repetição de dados e encaminhamentos circulares (ping-pong entre 0800, 158 e SINE).

4. **Quadro Normativo e Prazos Operacionais:**
   - Tabela com dispositivo, artigo, transcrição de trecho-chave e link oficial: Lei nº 7.998/1990; Resolução CODEFAT nº 957/2022; Lei nº 13.460/2017; Lei nº 14.129/2021; Lei nº 9.784/1999; instrumento contratual MTE × Caixa para operacionalização do benefício.
   - Análise jurídica objetiva: o Decreto nº 11.034/2022 (Decreto do SAC) incide sobre o 0800 726 0207 da Caixa? Apresente a base legal/regulatória.
   - Síntese de tempos e prazos legais: janela de requerimento (7 a 120 dias), emissão da 1ª parcela (30 dias), prazos de recurso e horário de funcionamento da URA e do atendimento humano.

5. **Status Consolidado das Pendências (P1 a P5):**
   - Lista indicando para cada item: [Fechada / Parcial / Aberta], resumo do dado apurado e fonte oficial com URL.

6. **Roteiro para Sessão de Decisão (`grill-me`):**
   - 8 a 10 perguntas analíticas e provocativas para guiar a validação do Blueprint AS-IS com o especialista/gestor, focadas em trade-offs, pontos cegos e fricções interinstitucionais Caixa-MTE-Dataprev.

7. **Lista de Fontes:** URLs completas e consultadas no corpo do texto.
````
