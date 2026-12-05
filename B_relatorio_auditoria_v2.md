# B — Relatório de auditoria, versão 2 (exercício 3.1)

> **Assistente 2 (auditor):** Claude (Anthropic), 04/12/2026.
> **Objeto:** `B_relatorio_assistente_v2.md` (ChatGPT, 04/12/2026), resposta à `B_relatorio_auditoria_v1.md`.
> **Método:** três perguntas, conforme o tutorial: (a) cada falha da auditoria v1 foi de fato
> endereçada? (b) a v2 introduziu falhas novas? (c) o que continua aberto? As afirmações novas da
> v2 foram conferidas nas fontes primárias (Res. CODEFAT nº 957/2022, Decretos nº 12.764/2025 e
> nº 13.135/2026, Contrato MTE–Caixa nº 07/2026, páginas da Caixa e do gov.br), com acesso em
> 04/12/2026.
> **Identificadores desta auditoria:** **C** = correção que esta auditoria faz à própria auditoria
> v1; **N** = falha nova ou não resolvida na v2. A v3 deve citar esses identificadores em cada
> mudança.

---

## Veredito

A v2 é uma revisão real, não cosmética:

- o trabalhador passa a solicitar o benefício;
- o pagamento virou etapa própria;
- a URA aparece só como hipótese;
- a matriz normativa foi refeita e os dispositivos que conferi batem com o texto da Res. 957;
- todas as fontes têm URL.

Das 35 entradas da auditoria v1, **23 estão resolvidas, 8 parcialmente e 4 seguem abertas por
natureza** (P1, P2, P6 e P7, que dependem de validação externa ou de interpretação jurídica).

A v2 também corrigiu esta auditoria em um ponto importante: o Decreto 11.034/2022 foi revogado em
2026 (C1).

Restam nove falhas (N1 a N9) e uma mudança de base (C2) para a v3. As mais relevantes são:

- **N1:** a v2 diz que o contrato MTE–Caixa não trata de atendimento, mas o Termo de Referência
  trata;
- **N2:** a v2 dá a P5 como resolvida sem identificar quem julga o recurso hoje;
- **N3:** números atribuídos ao TCU sem trecho que permita conferi-los;
- **N4:** falta um fail point estrutural, o recurso que não corrige dado do empregador.

---

## 1. As falhas da auditoria v1 foram endereçadas?

Legenda: **R** = resolvido; **P** = parcial; **A** = aberto (pendência legítima).

| ID v1 | Tratamento na v2 | Conferência desta auditoria | Status |
|---|---|---|---|
| F1 | MTE em todo o texto; MTP só como histórico | Correto | R |
| F2 | Recurso pelos arts. 27–28 da Res. 957; Codefat não julga | Art. 27, §2º (120 dias da notificação) e art. 28 (única instância) conferidos; o serviço "Cadastrar recurso" do gov.br confirma os 120 dias | R |
| F3 | Arts. 3º, 4º, 5º e 11 corrigidos | Correto | R |
| F4 | Lei 9.784, arts. 49, 56, 59 e 69 | Correto; a regra específica da Res. 957 prevalece | R |
| F5 | Portaria 1.013/2015 retirada | Correto | R |
| F6 | Horários corrigidos; URA 24h | Correto | R |
| F7 | Decreto 11.034 dado como revogado pelo Decreto 13.135/2026 | Correto, e corrige esta auditoria (C1) | R |
| F8 | TCU restrito ao serviço digital e à rede Sine | Correto no mérito, mas a v2 acrescentou números do TCU sem trecho (N3) | R/N3 |
| F9 | Nomes oficiais; diz distinguir o formulário do DSD | A distinção está no quadro de rastreabilidade, não no corpo (N7) | P |
| F10 | Volumes com fonte | 7,44 mi em 2024 e 648.165 em set/2025 conferem; a atribuição ao TCU fica em N3 | R |
| F11 | Contrato nº 07/2026 identificado | Contrato conferido, mas a leitura de que não trata de atendimento está incompleta (N1) | P |
| L1 | URLs e data de acesso | Uma URL provavelmente quebrada (N9) | R |
| L2 | Roteiros de URA removidos | Correto | R |
| L3 | Números e empresas sem fonte removidos | Correto | R |
| L4 | Acesso do atendente como hipótese | Correto | R |
| L5 | Trechos transcritos | Arts. 5º, 8º, 21, 27, 28, 40, 41 e 64 da Res. 957 conferem | R |
| I1 | Trabalhador solicita | Correto | R |
| I2 | Escala de gravidade e confiança; prazo de 120 dias crítico | Correto; ver N5 para reforço | R |
| I3 | Defendido (opção b): o 0800 aparece como canal de consulta, não de requerimento | Aceito, com correção desta auditoria (C2) | R |
| I4 | Art. 8º como faculdade condicionada | Texto conferido: "mediante anuência do segurado e cadastramento" | R |
| O1 | Atores de backstage e de suporte incluídos | Falta o DSD em lotes (N7) | R/N7 |
| O2 | Evidências do cidadão | Falta a evidência do caminho presencial (N9) | R |
| O3 | Fail points FP1 a FP11 | Falta o fail point dos §§6º e 7º do art. 27 (N4) | P |
| O4 | Normativos incluídos | Correto | R |
| O5 | Estrutura do MTE atualizada | Fonte inadequada e a unidade que julga o recurso não foi identificada (N2) | P |
| B1 | Canal por etapa | Correto | R |
| B2 | Oito etapas, com pagamento próprio | Correto | R |
| B3 | Fail point ancorado em etapa e camada | FP11 não é fail point (N8) | P |
| P1 | Aberta | Correto | A |
| P2 | Aberta | O contrato traz uma pista (N1) | A |
| P3 | Parcial | Avança com o Termo de Referência (N1) | P |
| P4 | Parcial | Correto | P |
| P5 | "Resolvida em nível estrutural" | Superestimada (N2) | P |
| P6 | Aberta, divergência documental | Muda a base da divergência (C2) | A |
| P7 | Aberta, atualizada para o Decreto 13.135 | Faltou o alcance do novo decreto (N6) | A |

**Observação de forma.** O prompt pediu que cada tratamento fosse rotulado (a), (b) ou (c). O
quadro de rastreabilidade da v2 descreve o tratamento, mas não traz o rótulo. A v3 deve acrescentar
a coluna.

---

## 2. Correções que esta auditoria faz à auditoria v1 (C)

### C1 — O Decreto 11.034/2022 não está mais vigente

- A auditoria v1 (F7) tratou o Decreto 11.034 como vigente.
- O **Decreto nº 13.135, de 9/10/2026** (DOU de 13/10/2026), regulamenta o CDC quanto ao SAC,
  revoga o Decreto 11.034 (art. 24) e vigora desde **2/11/2026** (art. 25).
- A v2 está certa.

### C2 — A divergência sobre "onde requerer" tem outra base

- A auditoria v1 (I3) afirmou que a página de perguntas frequentes da Caixa listava o 0800 entre os
  canais para requerer.
- Na página atual, a resposta "Onde requerer?" começa por "Portal Gov.br". A lista que inclui o
  "Serviço de Atendimento ao Cidadão, pelo 0800 726 0207" aparece na mesma página, junto com o
  CAIXA Tem, o Portal Cidadão, a Carteira de Trabalho Digital e o Emprega Brasil, mas esta auditoria
  não conseguiu ligá-la à pergunta sobre requerimento. A leitura da v2 (canal de consulta) se
  sustenta.
- A divergência documental continua por outro motivo: uma **página antiga da Caixa, ainda
  publicada**, diz que o benefício "pode ser requerido nas DRT … no SINE … ou nas agências
  credenciadas da CAIXA, no caso de trabalhador formal". A informação está desatualizada: a DRT nem
  existe mais com esse nome, e a Res. 957, art. 5º, não prevê agência da Caixa.
- **A v3 deve:** apoiar FP9 e P6 nessa página antiga, e não na página atual.

### C3 — O DSD existe e é emitido em lotes

- A auditoria v1 (F9) incluiu a "emissão do DSD semanalmente (art. 65)" entre três versões
  incompatíveis da v1.
- O art. 65 da Res. 957 diz que o Documento de Seguro-Desemprego (DSD) é processado e emitido **em
  lotes semanais pelo Ministério** e entregue ao agente pagador. O agente informa ao Ministério os
  DSD pagos e não pagos (§4º).
- O erro da v1 era só chamar de DSD o formulário que o empregador entrega.

---

## 3. Falhas novas ou não resolvidas na v2 (N)

### N1 — O Contrato nº 07/2026 trata, sim, de atendimento

- **Trechos da v2:** "O objeto contratual localizado não descreve, por si só, a operação do 0800";
  "Não se identificou nele objeto específico de atendimento telefônico" (FP11, P3, Parte IX).
- **Fonte:** o Termo de Contrato nº 07/2026 (processo SEI 19965.202436/2025-28; assinado em
  16/4/2026; vigência de 16/4/2026 a 16/4/2031) inclui o Termo de Referência, que diz:
  - item **5.3.23.5:** "A CONTRATADA se responsabilizará pelo atendimento a beneficiários que tenham
    seus benefícios eventualmente bloqueados";
  - item **4.6.1.1:** lista "atendimento ao público" entre os serviços acessórios que podem ser
    **subcontratados**;
  - item **5.3.8.11:** descreve os pontos de pagamento (agências, lotéricas, CAIXA Aqui,
    autoatendimento).
- O TR não cita 0800, URA ou central telefônica, então o canal continua sem prova. Mas existe
  obrigação contratual de atender o beneficiário com benefício bloqueado, e a subcontratação do
  atendimento é permitida.
- **A v3 deve:** levar isso para a Etapa 6, P2, P3 e FP11; distinguir bloqueio de pagamento na
  Caixa de impedimento de habilitação no MTE; e não concluir que o atendimento é terceirizado, só
  que o contrato o permite.

### N2 — P5 não está resolvida: quem julga o recurso hoje?

- **Trechos da v2:** "Resolvida em nível estrutural"; fonte "Organograma MTE 2026".
- **Fonte primária:** a estrutura vem do **Decreto nº 12.764, de 28/11/2025**, art. 2º, II, "b":
  Secretaria de Proteção ao Trabalhador, com **Departamento de Gestão de Benefícios** e
  **Departamento de Gestão de Fundos**. A CGSAP não está no decreto; o nível de
  coordenação-geral precisa de outra fonte (regimento interno ou ato de delegação).
- O art. 28 da Res. 957 atribui o julgamento à "Secretaria de Trabalho do Ministério do Trabalho e
  Previdência", que não existe na estrutura atual. A v2 deixa a frase "a denominação deve ser lida
  em conjunto com a estrutura vigente" sem dizer qual unidade sucedeu essa competência.
- **A v3 deve:** citar o Decreto 12.764/2025 como fonte da estrutura; manter a CGSAP só com fonte
  própria; tratar "unidade que julga o recurso hoje" como pendência aberta (P5) e levá-la ao
  grill-me.

### N3 — Números atribuídos ao TCU sem trecho conferível

- **Trechos da v2:**
  - "479.226 recursos analisados" em 2025 e "24% (113.809) concluídos em prazo superior a 30
    dias" (FP8, Parte VII);
  - "o TCU também registra aproximadamente 7,4 milhões de requerimentos em 2024";
  - o TCU "formulou recomendações" (Parte I).
- A conta fecha (113.809 ÷ 479.226 = 23,7%), mas não localizei esses números na notícia, no
  sumário nem na página do acórdão acessível a esta auditoria. A notícia oficial divulga só a
  determinação de integrar o serviço ao eSocial em 180 dias.
- **A v3 deve:** indicar o item ou parágrafo do relatório ou do voto e transcrever o trecho, ou
  rebaixar o dado para "não verificado"; listar as recomendações, com destinatários, ou retirar a
  frase.

### N4 — Falta o fail point do dado de origem que o recurso não corrige

- A Res. 957, art. 27:
  - **§6º:** o recurso não analisa mérito que dependa de cláusulas do contrato de trabalho ou de
    fatos não registrados nas bases consultadas;
  - **§7º:** a correção das bases cabe aos interessados.
- No blueprint, isso quer dizer que, quando o impedimento nasce de dado errado do empregador
  (Empregador Web, eSocial), **o trabalhador depende do empregador para corrigir**, e o recurso
  sozinho não resolve.
- A Etapa 7 da v2 diz só "corrige a informação na base de origem", como se o trabalhador pudesse
  fazê-lo.
- **A v3 deve:** criar esse fail point (Etapa 7, entre backstage e suporte, gravidade alta,
  confiança alta pela norma) e ajustar a ação do cidadão na Etapa 7.

### N5 — FP1 pode ser mais firme: STJ, Tema 1.136

- **Trecho da v2:** "Não se deve afirmar que inexiste qualquer medida excepcional judicial".
- O STJ fixou, em recurso repetitivo (Tema 1.136), que é legal o prazo máximo fixado em ato
  infralegal para o trabalhador formal requerer o benefício. A Res. 957 manteve os 120 dias.
- **A v3 deve:** citar a tese do STJ no FP1 e retirar a ressalva genérica.

### N6 — P7 sem o alcance do Decreto 13.135/2026

- A v2 descreve o novo decreto só como SAC "nas relações de consumo".
- O decreto alcança dois grupos de fornecedores:
  - os de produtos e serviços regulados pelo Poder Executivo federal;
  - os que prestam por meios digitais serviços financeiros sujeitos à regulação ou à supervisão do
    Banco Central.
- O decreto também proíbe condicionar o início do atendimento e o encaminhamento a uma pessoa ao
  fornecimento prévio de dados.
- Isso não resolve P7 (o 0800 726 0207 atende beneficiário de política pública, não consumidor de
  serviço contratado), mas dá à pergunta 15 da Parte X um critério concreto. Se o decreto se
  aplicasse, exigir CPF antes do transbordo seria uma não conformidade.
- **A v3 deve:** transcrever o artigo de alcance e a regra do atendimento humano e reformular a
  pergunta 15.

### N7 — O DSD aparece no quadro de rastreabilidade, mas não no blueprint

- O quadro diz que a v2 "distinguiu formulário … do DSD processado em lotes", mas nem a Etapa 8 nem
  a tabela do blueprint mencionam o DSD.
- **A v3 deve:** incluir no backstage e no suporte da Etapa 8 a emissão semanal dos DSD pelo MTE,
  a entrega ao agente pagador e o retorno dos pagos e não pagos (art. 65, §§1º a 4º), além da
  devolução ao FAT após 67 dias (art. 21).

### N8 — FP11 não é fail point

- "Contrato de pagamento não esclarece obrigação do 0800" é lacuna documental, não falha que o
  cidadão vive.
- **A v3 deve:** mover para a Parte IX, já com a correção de N1.

### N9 — Ajustes menores

- **URL do IJSN:** a v2 retirou o segmento `/IJSN/` do caminho. O endereço conferido é
  `https://ijsn.es.gov.br/Media/IJSN/PublicacoesAnexos/boletins/Seguro_desemprego/...`.
- **Canal 158:** aparece na pergunta 10 sem fonte e sem estar no corpo. Dar fonte oficial ou
  retirar.
- **Caminho presencial da Etapa 3:** o art. 5º, §3º, da Res. 957 exige documento de identificação
  com foto, CPF e NIS. Incluir como evidência.
- **Confiança de FP3 e FP8:** pela escala da própria v2, auditoria oficial sobre o mesmo canal
  justifica confiança **alta** para o MTE. A limitação vale só para o 0800. Separar as duas
  coisas, como já foi feito em FP2.
- **Série BGSD de 2024 (7.448.070):** indicar o slide ou a página da apresentação do MTE usada na
  soma.

---

## 4. O que continua aberto

| Pendência | Situação após a v2 e esta auditoria | Onde se resolve |
|---|---|---|
| P1 — árvore da URA | Aberta | Grill-me ou ligação de teste |
| P2 — vínculo dos atendentes | Aberta; o TR permite subcontratar "atendimento ao público" (N1) | Grill-me ou pedido de acesso à informação à Caixa |
| P3 — integração e poderes do atendente | Parcial; o TR obriga a Caixa a atender beneficiários com benefício bloqueado (N1) | Grill-me |
| P4 — volume e motivos das ligações | Parcial; sem dados de chamadas | Pedido de acesso à informação à Caixa |
| P5 — unidade que julga o recurso hoje | Aberta quanto ao recurso (N2) | Regimento do MTE ou grill-me |
| P6 — o 0800 recebe requerimento? | Aberta; a base passa a ser a página antiga da Caixa (C2) | Grill-me |
| P7 — Decreto 13.135 aplica-se ao 0800? | Aberta; com critério concreto (N6) | Grill-me ou parecer |

---

## 5. O que a v3 precisa fazer

1. Citar, em cada mudança, o identificador desta auditoria (C1–C3, N1–N9) e acrescentar ao quadro
   de rastreabilidade a coluna (a), (b) ou (c).
2. **N1:** incorporar os itens 5.3.23.5, 4.6.1.1 e 5.3.8.11 do TR do Contrato 07/2026 na Etapa 6,
   em P2, em P3 e na Parte IX.
3. **N2:** citar o Decreto 12.764/2025 e reabrir P5 quanto à unidade que julga o recurso.
4. **N3:** transcrever o trecho do acórdão com os números de recursos e as recomendações, ou marcar
   como não verificado.
5. **N4:** criar o fail point do dado de origem e ajustar a Etapa 7.
6. **N5:** apoiar FP1 na tese do STJ (Tema 1.136).
7. **N6:** transcrever o alcance do Decreto 13.135 e reformular a pergunta 15.
8. **N7:** pôr o DSD em lotes no backstage e no suporte da Etapa 8.
9. **N8:** tirar FP11 da matriz de fail points.
10. **C2:** apoiar FP9 e P6 na página antiga da Caixa.
11. **N9:** fazer os ajustes menores.

---

## Fontes consultadas nesta auditoria (acesso em 04/12/2026)

- Res. CODEFAT nº 957/2022 (arts. 5º, 8º, 21, 27, 28, 40, 64 e 65): https://www.legisweb.com.br/legislacao/?id=436595
- gov.br, Cadastrar recurso relativo ao seguro-desemprego (prazo de 120 dias): https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego
- Decreto nº 13.135/2026: https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2026/decreto/d13135.htm
- Decreto nº 13.135/2026, publicação e revogação do Decreto 11.034: https://teletime.com.br/13/10/2026/decreto-atendimento/
- Decreto nº 12.764/2025 (estrutura regimental do MTE): https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2025/Decreto/D12764.htm
- Contrato MTE–Caixa nº 07/2026, com o Termo de Referência: https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf
- Caixa, perguntas frequentes atuais do Seguro-Desemprego: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/
- Caixa, página antiga de perguntas frequentes ("agências credenciadas da CAIXA"): https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/perguntas-frequentes.aspx
- Caixa, página do Seguro-Desemprego (formas de pagamento): https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/default.aspx
- STJ, Tema 1.136 (notícia): https://www.conjur.com.br/?p=332131
- TCU, notícia do Acórdão 1.621/2026: https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais
- TCU, sumário executivo da auditoria: https://portal.tcu.gov.br/publicacoes-institucionais/sumario-executivo/auditoria-seguro-desemprego-emprega-brasil
- Estado de Minas, 7,44 milhões de pedidos em 2024: https://www.em.com.br/emfoco/2025/02/26/um-direito-ameacado-pela-crise-e-pelas-novas-regras-confira/
