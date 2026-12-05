# C — Service Blueprint AS-IS: atendimento ao Seguro-Desemprego pelo 0800 726 0207 da Caixa

> **Aluno:** Andrei Rodrigues · **Data:** 04/12/2026
> **Base:** `B_relatorio_assistente_v3.md` (pesquisa, auditada duas vezes) e as decisões da sessão
> `C_grill_transcript.md` (rodadas indicadas como R1 a R17).
> **Modelo:** Shostack (1984) e Bitner et al. (2008): cinco camadas (evidências físicas, ações do
> cidadão, frontstage, backstage, processos de suporte) separadas por três linhas (interação,
> visibilidade e interação interna).

**Legenda**

- ✔ verificado em fonte primária;
- **(H)** hipótese, não verificada;
- **⚠ FPn** fail point (ID do v3);
- **Pn** pendência de validação (seção 6);
- **☎** fail point que gera ligação ao 0800 (hipótese, R10).

---

## 1. Escopo e persona

- **Serviço:** Seguro-Desemprego, modalidade trabalhador formal dispensado sem justa causa. A
  Caixa é o agente pagador e opera o atendimento telefônico. O MTE é o gestor e decide a
  habilitação e o recurso. O FAT financia o benefício.
- **Recorte (R1):** a jornada inteira, da dispensa ao recebimento das parcelas, com o 0800
  destacado. A tese do trabalho é que boa parte da demanda do 0800 nasce de falhas em outras
  etapas.
- **Persona (R2):** trabalhador formal com **baixa autonomia digital**. Pede o benefício
  presencialmente no SINE ou na SRT, não acompanha a conta gov.br e descobre pendência ou pagamento
  ligando para o 0800. O caminho digital, majoritário (80,6% dos requerimentos via web em setembro
  de 2025, BGSD/MTE), aparece só como contexto.
- **Fora do escopo:** empregado doméstico, pescador artesanal, trabalhador resgatado e
  bolsa-qualificação.

## 2. Etapas na visão do cidadão (R3)

| # | Etapa | Gatilho | Saída |
|---|---|---|---|
| 1 | Dispensa e recebimento do Requerimento | Dispensa sem justa causa | Tem o Requerimento e o TRCT |
| 2 | Busca de informação | Precisa saber onde e até quando pedir | Sabe que deve ir ao SINE ou à SRT |
| 3 | Solicitação presencial no SINE ou na SRT | Do 7º ao 120º dia após a dispensa | Pedido registrado |
| 4 | Espera do resultado | Pedido registrado | Sem notícia, o que leva ao **gatilho A** para a etapa 5; ou parcela liberada, que leva à etapa 8 |
| 5 | Ligação ao 0800 e atendimento eletrônico (URA) | Gatilho A (pendência ou falta de notícia) ou gatilho B (problema com a parcela) | Encerra; transborda para a etapa 6; ou desiste e religa |
| 6 | Atendente da Caixa | Transbordo, só no horário humano | Problema de pagamento segue para a etapa 8; impedimento de habilitação segue para a etapa 7 |
| 7 | Correção com o empregador e/ou recurso (exceção) | Impedimento, indeferimento ou valor errado | Deferimento leva à etapa 8; indeferimento mantido encerra a jornada |
| 8 | Recebimento das parcelas | Parcela disponibilizada | Recebe; ou não acha o crédito, o que leva ao **gatilho B** para a etapa 5 |

---

## 3. Blueprint

### 3.1 Etapas 1 a 4: do desligamento à espera

| Camada | 1. Dispensa e Requerimento | 2. Busca de informação | 3. Solicitação presencial | 4. Espera do resultado |
|---|---|---|---|---|
| **Evidências físicas** | TRCT; **Requerimento do Seguro-Desemprego** com número, entregue pelo empregador ✔ (Res. 957, art. 40, §3º) | Páginas do gov.br e da Caixa; **página antiga da Caixa** que manda requerer na "DRT" ou em "agências credenciadas da CAIXA" ✔ | Documento de identificação com foto, CPF e NIS ✔ (art. 5º, §3º); comprovante do atendimento, se emitido (H) | **Nenhuma** chega à persona: a notificação fica na conta gov.br (P8) |
| **Ações do cidadão** | Recebe e guarda o TRCT e o Requerimento | Procura onde e até quando pedir | Vai ao SINE ou à SRT e pede o benefício dentro do prazo (**⚠ FP1**) | Espera; não acompanha a conta gov.br |
| *— linha de interação —* | | | | |
| **Frontstage** | **Empregador** entrega o formulário e comunica a dispensa (R7) | Páginas do gov.br e da Caixa; balcão do SINE ou da SRT | Atendente do **SINE** ou da **SRT** recebe e registra o pedido ✔ (art. 5º, §2º) | **Vazio**: o serviço não procura o cidadão (R4) |
| *— linha de visibilidade —* | | | | |
| **Backstage** | Empregador transmite os dados no **Empregador Web**, com certificado ICP-Brasil ✔ (art. 40, §1º) (**⚠ FP2** ☎ nasce aqui) | MTE e Caixa publicam e atualizam orientações; a página antiga segue no ar (**⚠ FP9** ☎) | Sistema do **MTE** afere os requisitos automaticamente com os dados do empregador e das bases ✔ | MTE decide (habilita, exige, indefere) e disponibiliza a notificação; ciência presumida em 5 dias ✔ (art. 27, §4º) (**⚠ FP3** ☎, **⚠ FP4** ☎) |
| *— linha de interação interna —* | | | | |
| **Processos de suporte** | Empregador Web; **eSocial**; **CNIS**; **Dataprev**; Res. 957, arts. 40 e 41 | Res. 957, art. 5º; Lei 13.460/2017, art. 5º, VI e VII | Sistemas do MTE, processados pela Dataprev; CNIS; eSocial; Res. 957, art. 41; STJ, Tema 1.136 | Res. 957, arts. 8º e 27, §4º; conta gov.br como repositório da notificação |

### 3.2 Etapas 5 a 8: do 0800 ao pagamento

| Camada | 5. Ligação ao 0800 e URA | 6. Atendente da Caixa | 7. Correção e/ou recurso (exceção) | 8. Recebimento das parcelas |
|---|---|---|---|---|
| **Evidências físicas** | A chamada; mensagens gravadas (H) | A conversa; número de protocolo, se informado (H, P1) | Pedido de retificação ao empregador; protocolo do recurso; documentos; notificação da decisão | Aviso de crédito no CAIXA Tem ou extrato; comprovante de saque; cartão ou biometria |
| **Ações do cidadão** | Liga para o 0800 726 0207 pelo gatilho A (pendência ou falta de notícia) ou pelo gatilho B (parcela) | Expõe o problema e informa os dados pedidos | Pede ao empregador que corrija o dado; recorre no SINE ou na SRT em até 120 dias da notificação ✔ (art. 27, §§1º e 2º) | Procura onde caiu o crédito; saca ou movimenta |
| *— linha de interação —* | | | | |
| **Frontstage** | **URA**: atendimento eletrônico 24h ✔, árvore não verificada (P1). Três saídas (H): resolve e encerra; transborda para o atendente, só de segunda a sexta das 8h às 21h e aos sábados das 10h às 16h ✔; desiste ou religa (**⚠ FP5**, **⚠ FP6**) | **Atendente da Caixa** no horário publicado ✔ | **Empregador** (correção); atendente do **SINE** ou da **SRT** (recurso) | **CAIXA Tem** (Poupança Social Digital, caminho provável da persona); sem o aplicativo, **lotérica**, **agência**, **CAIXA Aqui** ou autoatendimento ✔ (TR 5.3.8) (**⚠ FP10** ☎) |
| *— linha de visibilidade —* | | | | |
| **Backstage** | Roteamento e consultas automáticas (H, P1) | Consulta aos sistemas de pagamento da Caixa (H, P3). **Bifurcação (R6):** problema de **pagamento** é resolvido ou orientado pela Caixa e segue para a etapa 8; **impedimento de habilitação** não é decidido pela Caixa, e o cidadão é encaminhado ao gov.br ou ao SINE, seguindo para a etapa 7 (**⚠ FP7**) | Empregador retifica no Empregador Web ou no eSocial; **MTE — unidade julgadora a confirmar (P5)** julga em única instância ✔ (art. 28) (**⚠ FP8** ☎, **⚠ FP12**) | **MTE** emite os **DSD** em lotes semanais e os entrega à Caixa ✔ (art. 65); a **Caixa** credita na ordem do TR e devolve os arquivos de pagos e não pagos ✔ (art. 65, §4º; TR 5.3.21) |
| *— linha de interação interna —* | | | | |
| **Processos de suporte** | Plataforma de telefonia da Caixa; aplicabilidade do Decreto 13.135/2026 (P7) | **Contrato 07/2026**: TR 5.3.23.5 (atendimento a beneficiário com benefício bloqueado) ✔ e 4.6.1.1 (subcontratação de atendimento permitida) ✔; vínculo dos atendentes (P2); interface com MTE e Dataprev (P3) | **SPT** e **DGB** (Decreto 12.764/2025) como gestores; Dataprev; CNIS e eSocial; Res. 957, arts. 27 e 28 | **FAT**; Contrato 07/2026; sistemas de pagamento; Lei 14.075/2020; Res. 957, arts. 12, 21, 64 e 65 (parcela não sacada em 67 dias volta ao FAT) |

### 3.3 Leitura das linhas

- **Linha de interação:** separa o que o cidadão faz de quem ele encontra. A persona encontra o
  empregador (etapas 1 e 7), o SINE ou a SRT (etapas 3 e 7), a Caixa (etapas 5, 6 e 8) e
  ninguém na etapa 4.
- **Linha de visibilidade:** separa o que o cidadão vê do que acontece por trás. A transmissão no
  Empregador Web, a decisão do MTE, a consulta do atendente e a emissão dos DSD ficam abaixo dela.
- **Linha de interação interna:** separa os atos dos prestadores (empregador, MTE, Caixa) dos
  sistemas, fundos, contratos e normas que os sustentam (Empregador Web, eSocial, CNIS, Dataprev,
  FAT, Contrato 07/2026, Res. 957).

---

## 4. Fail points (R9 a R12)

| ID | Etapa e camada | Falha | Gravidade | Confiança | ☎ | Evidência |
|---|---|---|---|---|---|---|
| FP1 | 3, ação do cidadão | Não pede até o 120º dia e perde o benefício daquela dispensa | Crítica | Alta | — | Res. 957, art. 41; STJ, Tema 1.136 |
| FP2 | 1 (origem) e 4, backstage | Dado divergente entre Empregador Web e eSocial/CNIS trava a habilitação | Alta | Alta no serviço digital; baixa no reflexo no 0800 | ☎ | TCU, Ac. 1.621/2026 |
| FP3 | 4, backstage e conteúdo da notificação | Não entende o motivo da pendência, do indeferimento ou do valor | Alta | Alta nos canais do MTE; não verificada no 0800 | ☎ | Sumário executivo do TCU |
| FP4 | 4, frontstage vazio e suporte | Não percebe a notificação; a ciência é presumida e o prazo de recurso corre sem ele saber | **Crítica para a persona** (R11) | Média (mecanismo em P8) | ☎ | Res. 957, arts. 8º e 27, §§2º e 4º |
| FP5 | 5, frontstage | A URA não orienta nem leva ao atendente | Não classificada (H) | Não avaliada | — | Árvore não verificada (P1) |
| FP6 | 5 e 6, frontstage | Sem atendente fora do horário humano; a URA atende 24h | Média | Alta | — | Página de atendimento da Caixa |
| FP7 | 6 e 7, frontstage e backstage | Encaminhado entre Caixa, MTE e SINE sem solução | Alta | Média nos canais do MTE e do SINE; baixa no 0800 (H) | — | TCU para os canais do MTE; analogia para o 0800 |
| FP8 | 7, backstage | Recurso demorado e imprevisível | Alta | Alta quanto à existência (serviço do MTE); sem métrica verificada | ☎ | Sumário executivo do TCU |
| FP9 | 2, evidência e backstage | Página antiga da Caixa manda requerer em "DRT" e "agências credenciadas" | Média | Alta quanto à página; média quanto ao impacto | ☎ | Página antiga da Caixa × Res. 957, art. 5º |
| FP10 | 8, frontstage | Não acha o crédito (conta digital aberta automaticamente) ou não consegue movimentá-lo; parcela não sacada em 67 dias volta ao FAT | Média | Baixa (H) | ☎ | TR 5.3.8; Lei 14.075/2020; Res. 957, art. 21 |
| FP12 | 7, backstage e suporte | O recurso não corrige dado do empregador; o trabalhador depende dele | Alta | Alta | — | Res. 957, art. 27, §§6º e 7º |

**Nota:** não há FP11. Ele saiu na v3 por ser lacuna documental, não falha vivida pelo cidadão.

**Tese da demanda por falha (R10):** seis fail points (FP2, FP3, FP4, FP8, FP9 e FP10) levam o
cidadão ao telefone para saber o que está acontecendo. FP1 e FP12 não se resolvem por telefone;
FP5, FP6 e FP7 acontecem dentro do próprio atendimento. A tese é hipótese: o 0800 também atende
PIS, FGTS e cartão social, e a Caixa não publica os motivos de ligação (P4).

---

## 5. O que está verificado e o que é hipótese no 0800

| Elemento | Situação |
|---|---|
| Número 0800 726 0207 e escopo (PIS, benefícios sociais, FGTS, cartão social) | ✔ Página da Caixa |
| Atendimento eletrônico 24h, 7 dias | ✔ Página da Caixa |
| Atendimento humano de segunda a sexta, 8h às 21h; sábado, 10h às 16h | ✔ Página da Caixa |
| Obrigação da Caixa de atender beneficiário com benefício bloqueado | ✔ TR 5.3.23.5 (canal não especificado) |
| Subcontratação do atendimento ao público | ✔ permitida (TR 4.6.1.1); não se sabe se ocorreu (P2) |
| Menu, autenticação, protocolo e regra de transbordo | H (P1); a ligação de teste não foi feita (R14 a R16) |
| O que o atendente vê e pode fazer | H (P3) |
| O 0800 recebe requerimento? | Não comprovado (P6) |

---

## 6. Pendências de validação (R16)

| ID | Pergunta | Instrumento | Responsável | Prazo |
|---|---|---|---|---|
| P1 | Qual é a árvore da URA (menu, autenticação, transbordo, protocolo)? | Ligação de teste com o roteiro da R15, sem dados pessoais | Andrei | Antes do exercício 4.1 |
| P2 | Os atendentes são empregados da Caixa, terceirizados ou mistos? | Pedido de acesso à informação à Caixa (Fala.BR) | Andrei | Protocolar até 11/12/2026 |
| P3 | Que sistemas o atendente consulta e o que pode fazer? | Pedido à Caixa (Fala.BR) | Andrei | Até 11/12/2026 |
| P4 | Quantas ligações há e por quais motivos? | Pedido à Caixa (Fala.BR) | Andrei | Até 11/12/2026 |
| P5 | Que unidade do MTE julga o recurso hoje? | Pedido ao MTE (Fala.BR) | Andrei | Até 11/12/2026 |
| P6 | O 0800 recebe requerimento? | Ligação de teste | Andrei | Antes do exercício 4.1 |
| P7 | O Decreto 13.135/2026 se aplica ao 0800? | Questão jurídica registrada | — | Fora do escopo do 3.1 |
| P8 | Como é notificado quem pediu presencialmente e não usa o gov.br? | Pedido ao MTE (Fala.BR) | Andrei | Até 11/12/2026 |

---

## 7. Fontes principais (acesso em 04/12/2026)

- Res. CODEFAT nº 957/2022 (arts. 5º, 8º, 12, 21, 27, 28, 40, 41, 64 e 65): https://www.legisweb.com.br/legislacao/?id=436595
- gov.br, Cadastrar recurso relativo ao seguro-desemprego: https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego
- Decreto nº 12.764/2025 (estrutura do MTE): https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2025/Decreto/D12764.htm
- Decreto nº 13.135/2026 (SAC): https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2026/decreto/d13135.htm
- Contrato MTE–Caixa nº 07/2026 e Termo de Referência: https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf
- Lei nº 14.075/2020 (Poupança Social Digital): https://www.planalto.gov.br/CCIVIL_03/_Ato2019-2022/2020/Lei/L14075.htm
- Caixa, canais de atendimento e horários: https://www.caixa.gov.br/atendimento
- Caixa, perguntas frequentes atuais do Seguro-Desemprego: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/
- Caixa, página antiga de perguntas frequentes: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/perguntas-frequentes.aspx
- TCU, notícia do Acórdão 1.621/2026: https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais
- TCU, sumário executivo da auditoria: https://portal.tcu.gov.br/publicacoes-institucionais/sumario-executivo/auditoria-seguro-desemprego-emprega-brasil
- STJ, Tema 1.136 (notícia): https://www.conjur.com.br/?p=332131
- IJSN, boletim do Seguro-Desemprego, setembro de 2025: https://ijsn.es.gov.br/Media/IJSN/PublicacoesAnexos/boletins/Seguro_desemprego/Seguro%20Desemprego%20-%20Setembro%20de%202025.pdf
