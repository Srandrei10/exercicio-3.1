# C — Service Blueprint AS-IS: atendimento ao Seguro-Desemprego pelo 0800 726 0207 da Caixa

> **Serviço:** atendimento ao Seguro-Desemprego do trabalhador formal dispensado sem justa causa no
> canal telefônico Atendimento CAIXA Cidadão (0800 726 0207). **Agente pagador e dono do canal:**
> Caixa Econômica Federal. **Gestor do benefício:** Ministério do Trabalho e Emprego (MTE).
> **Custeio e norma:** FAT e CODEFAT.
> **Método:** Service Blueprint de G. Lynn Shostack (1984): cinco camadas, três linhas e fail
> points.
> **Base:** `B_relatorio_assistente_v3.md` e as decisões da sessão `/grill-me` de 05/12/2026
> (`C_grill_transcript.md`), em que o Claude perguntou e o **Gemini respondeu, por delegação do
> aluno**. A coluna ou a nota "Rodada" indica onde cada decisão foi tomada.
> **Limite declarado:** é um AS-IS documental. Ninguém ligou para o 0800; o que acontece dentro da
> ligação (etapas 5 e 6) é hipótese, e está marcado como tal.

## 1. Propósito e recorte (rodada 1)

| Item | Decisão |
|---|---|
| Propósito | Mostrar onde nasce e onde aparece a **demanda por falha** que chega ao 0800 726 0207. |
| Cidadão | Trabalhador formal dispensado sem justa causa. |
| Início | A dispensa, quando ele recebe do empregador o Requerimento do Seguro-Desemprego. |
| Fim | O crédito das parcelas (etapa 4) ou a decisão do recurso administrativo (etapa 8). |
| Caminho regular | Etapas 1 a 4. Fica no blueprint como referência para marcar os pontos de desvio. |
| Desvio | Sai da etapa 3 (parcela não liberada pelo MTE) e da etapa 4 (parcela devolvida ou creditada em conta desconhecida) para a etapa 5 (rodada 2). |

## 2. Marcas de evidência (rodada 3)

- **[F]** fato lido em fonte: norma, contrato, página oficial ou notícia do TCU.
- **[I]** inferência a partir de fato documentado.
- **[H]** hipótese sem fonte, a validar.

## 3. Blueprint AS-IS (rodadas 2, 4, 5 e 7)

| Camada \ Etapa | 1. É dispensado e recebe o requerimento | 2. Solicita o benefício | 3. Aguarda e acompanha a liberação | 4. Recebe as parcelas | 5. Liga para o 0800 e passa pela URA | 6. Fala com o atendente e é encaminhado | 7. Procura os canais do MTE | 8. Recorre e aguarda a decisão |
|---|---|---|---|---|---|---|---|---|
| **Evidências físicas** | Termo de rescisão; Requerimento do Seguro-Desemprego entregue pelo empregador [F] | Tela "Solicitar o Seguro-Desemprego" no gov.br ou na Carteira de Trabalho Digital e termo de aceite [F]; no presencial, documento com foto e CPF [F] | Tela de acompanhamento: valor, quantidade de parcelas e datas de liberação [F]; notificação digital [F] | Crédito no extrato; CAIXA Tem; Cartão Social; comprovante de saque [F] | Gravação da URA [F quanto à existência; H quanto ao conteúdo]; página de perguntas frequentes da Caixa, se lida antes [I] | Voz do atendente [F quanto à existência do atendimento humano]; número de protocolo [H] | Tela do aplicativo [F]; comprovante de agendamento na FACILITA e senha no Sine ou na SRT [H] | Tela de recurso e resultado no gov.br ou no aplicativo [F] |
| **Ações do cidadão** | Assina a rescisão, recebe os documentos e descobre o prazo de 7 a 120 dias | Informa o requerimento, confere os dados, aceita os termos e indica a conta | Espera 30 dias e consulta o aplicativo | Movimenta a conta ou saca | Liga, informa dados e pede atendente [H] | Relata que a parcela não veio e ouve a orientação de procurar os canais do MTE [H] | Liga para a Central 158, agenda e vai ao posto | Recorre em até 120 dias e aguarda |
| — *Linha de interação* — | | | | | | | | |
| **Frontstage** (o que ele vê ou ouve) | Empregador ou seu departamento pessoal | Portal gov.br e aplicativo Carteira de Trabalho Digital; atendente do Sine ou da SRT para quem não usa o meio digital | Tela de acompanhamento do aplicativo | CAIXA Tem, terminais, lotéricas e agências da Caixa | URA do 0800 726 0207 (24 horas) [F]; menus [H] | Atendente do 0800 (segunda a sexta, 8h às 21h; sábados, 10h às 16h) [F]; vínculo não verificado [H] | Aplicativo; operador da Central 158; atendente do Sine ou da SRT | Tela de recurso no gov.br ou no aplicativo; atendimento presencial |
| — *Linha de visibilidade* — | | | | | | | | |
| **Backstage** (quem age sem ser visto) | Contador ou departamento pessoal transmite os dados | Recepção do requerimento pelo MTE (equipe não identificada [H]) | Área gestora do MTE (Departamento de Gestão de Benefícios, Secretaria de Proteção ao Trabalhador) aplica as regras de habilitação e emite os lotes semanais | Retaguarda de pagamentos da Caixa valida CPF, nome e data de nascimento, devolve parcela ao MTE, localiza conta ou abre Poupança Social Digital [F] | Nenhum ator humano [H] | Atendente consulta o sistema de pagamentos [H] | Atendentes da Central 158 e do Sine consultam o sistema do Seguro-Desemprego, sem base de conhecimento única [F, TCU] | Unidade do MTE que julga o recurso (não identificada: P5) |
| — *Linha de interação interna* — | | | | | | | | |
| **Processos de suporte** | Empregador Web; eSocial | Plataforma gov.br; sistema do Seguro-Desemprego do MTE | Sistema do Seguro-Desemprego do MTE; Dataprev [I]; Res. CODEFAT 957 | Sistema de pagamentos da Caixa; Contrato MTE–Caixa nº 07/2026; FAT; Dataprev (recebe o arquivo diário de pagamentos) [F] | Telefonia do 0800 [H] | Sistema de pagamentos da Caixa [H]; perguntas frequentes da Caixa [F] | Plataforma FACILITA; sistema do Seguro-Desemprego do MTE | Sistema do Seguro-Desemprego do MTE; Res. 957, arts. 27, 28 e 31 |
| **⚠ Fail points** | FP1 | FP2, FP3 | FP4, FP5 | FP6, FP7 | FP8 | **FP9 (central)** | FP10 | FP11 |

**Onde passa a linha de visibilidade (rodada 4).** Acima dela fica o que o trabalhador vê ou ouve.
Abaixo, tudo o que é digitado, cruzado, emitido em lote ou devolvido sem ele ver: a transmissão ao
Empregador Web e ao eSocial, as regras de habilitação do MTE, a emissão dos lotes, a validação
cadastral e a devolução de parcelas pela Caixa, a consulta do atendente e a análise do recurso. O
empregador fica no frontstage só pelo contato da etapa 1; o que ele digita fica abaixo da linha.

## 4. Fail points (rodada 6)

Escala: **crítica** = perda do direito; **alta** = atraso de renda; **média** = retrabalho ou
desvio de canal; **baixa** = incômodo. FP9 e FP10 subiram para alta com o critério "cada
encaminhamento sem solução prolonga o atraso de renda".

| ID | Etapa e camada | Fail point | Evidência | Gravidade |
|---|---|---|---|---|
| FP1 | 1, suporte | Dupla digitação no Empregador Web e no eSocial gera divergências | [F] TCU, Acórdão 1.621/2026 | Alta |
| FP2 | 2, ação do cidadão | Perda do prazo de 120 dias para requerer | [F] Res. 957, art. 41 | Crítica |
| FP3 | 2, frontstage | Quem não usa o meio digital depende do atendimento presencial | [F] Res. 957, art. 5º, §2º | Alta |
| FP4 | 3, backstage do MTE | Bloqueio ou indeferimento por divergência de dados | [F] TCU | Alta |
| FP5 | 3, suporte | Notificação digital presumida válida em 5 dias, mesmo sem leitura | [F] Res. 957, art. 27, §4º | Alta |
| FP6 | 4, backstage da Caixa | Parcela devolvida ao MTE por divergência de CPF, nome ou data de nascimento | [F] Contrato nº 07/2026, TR 5.3.5 | Alta |
| FP7 | 4, suporte | Crédito em conta que o trabalhador não indicou; devolução ao FAT após 67 dias sem saque, com reemissão em até dois anos | [F] Contrato, TR 5.3.6.4; Res. 957, arts. 20 e 21 | Média |
| FP8 | 5, frontstage | Atendimento humano só em horário limitado; a URA atende 24 horas | [F] página de atendimento da Caixa | Baixa |
| **FP9** | 6, frontstage | **Central.** O 0800 é canal para acompanhar a parcela, e a orientação oficial para dúvidas de concessão e valor é procurar os canais do MTE: a causa do bloqueio não é resolvida na ligação | [F] perguntas frequentes da Caixa; [H] o que o atendente consulta e diz | Alta |
| FP10 | 7, frontstage | Orientações diferentes entre canais, por falta de base de conhecimento única; o trabalhador é encaminhado de um lugar a outro | [F] TCU | Alta |
| FP11 | 8, backstage do MTE | Recurso demorado e imprevisível | [F] TCU | Alta |

**Por que o FP9 é o central.** É nele que a falha nascida nos bastidores (FP1, FP4 e FP6) aparece
para o cidadão sem poder ser resolvida.

## 5. Passagens entre organizações (rodada 8)

| # | Passagem | O que passa | Evidência |
|---|---|---|---|
| 1 | Empregador → MTE | Dados do requerimento pelo Empregador Web e eventos pelo eSocial | [F] Res. 957, art. 40, §1º; TCU |
| 2 | Trabalhador → MTE | Solicitação no gov.br, no aplicativo ou no Sine/SRT | [F] Res. 957, art. 5º |
| 3 | MTE → Caixa; FAT → Caixa | Lotes semanais de parcelas, pagáveis a partir da primeira terça-feira; recursos para o pagamento | [F] Contrato, TR 5.3.4.1; Res. 957, art. 64 |
| 4 | Caixa → trabalhador | Crédito ou saque | [F] |
| 5 | Caixa → MTE; Caixa → Dataprev; Caixa → FAT | Parcelas devolvidas por divergência cadastral; arquivo diário dos pagamentos; parcelas não sacadas em 67 dias | [F] Contrato, TR 5.3.5 e 5.3.8.17; Res. 957, art. 21 |
| 6 | **Caixa → trabalhador → MTE** | O encaminhamento do 0800. Não há passagem interna documentada: o caso não é transferido, e é o trabalhador quem leva o problema ao aplicativo, à Central 158 ou ao Sine | [F] orientação publicada; [I] ausência de transferência |
| 7 | Trabalhador → MTE; MTE → trabalhador | Recurso; resultado no gov.br e no aplicativo | [F] Res. 957, arts. 27, 28 e 31 |

Sobre a **Dataprev**: está documentado só que recebe da Caixa o arquivo diário de pagamentos. Que
ela processa a habilitação é inferência.

## 6. Fora do blueprint (rodada 9)

- Modalidades empregado doméstico, trabalhador resgatado, pescador artesanal e bolsa de
  qualificação.
- SAC 0800 726 0101, ouvidorias e Fala.BR: são canais de reclamação, não etapas da jornada.
- Justiça Federal: só como nó de saída depois do recurso negado na etapa 8.

## 7. Fechamento da entrevista

**Decisões tomadas**

1. O blueprint serve para localizar a demanda por falha que chega ao 0800 (rodada 1).
2. Oito etapas, nomeadas pela ação do cidadão, com dois pontos de desvio (rodada 2).
3. Cada célula leva a marca [F], [I] ou [H] (rodada 3).
4. A linha de visibilidade separa o que o trabalhador vê ou ouve do que é feito sem ele ver; o
   empregador fica no frontstage só pelo contato (rodada 4).
5. Backstage é quem age; suporte é o sistema, o contrato ou a norma (rodada 5).
6. Onze fail points; o central é o FP9 (rodada 6).
7. As etapas 5 e 6 continuam separadas, porque a URA e o atendente têm horários diferentes (rodada 9).

**Premissas aceitas sem verificação**

- O trabalhador liga para o 0800 quando a parcela não aparece [I].
- Dentro da ligação há URA com opção de atendente, e o atendente repete a orientação publicada [H].
- O atendente consulta só o sistema de pagamentos da Caixa [H].

**Pendências** (ação que fecha cada uma, definida na rodada 9; responsável: o aluno)

| ID | Pendência | Ação |
|---|---|---|
| P1 | Árvore da URA | Ligar para o 0800 726 0207 e transcrever a URA |
| P2 | Vínculo do atendente | Pedido de acesso à informação à Caixa (o contrato admite subcontratar atendimento ao público) |
| P3 | O que o atendente consulta | Pedido de acesso à informação à Caixa |
| P4 | Volume e motivos das ligações | Pedido de acesso à informação à Caixa |
| P5 | Unidade do MTE que julga o recurso | Pedido de acesso à informação ao MTE |
| P6 | Roteiro do atendente | Pedido de acesso à informação à Caixa |
| P7 | Decreto nº 13.135/2026 e o 0800 | Consulta à Secretaria Nacional do Consumidor |

**Riscos**

- O respondente aceitou todas as recomendações e, em mais de uma rodada, voltou a afirmar como fato o
  que é hipótese; os reparos estão na transcrição. O blueprint segue as correções.
- Enquanto P1, P3 e P6 estiverem abertas, as colunas 5 e 6 descrevem o canal pelo que a Caixa
  publica, não pelo que acontece na ligação.

## Fontes

- `B_relatorio_assistente_v3.md`, `B_relatorio_auditoria_v2.md` e `C_grill_transcript.md`.
- Res. CODEFAT nº 957/2022: https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm
- Termo de Contrato MTE–Caixa nº 07/2026: https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf
- TCU, Acórdão 1.621/2026-Plenário: https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais
- Caixa, atendimento: https://www.caixa.gov.br/atendimento/Paginas/default.aspx
- Caixa, perguntas frequentes do Seguro-Desemprego: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx
- gov.br, Solicitar o Seguro-Desemprego: https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego
