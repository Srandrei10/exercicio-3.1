# B — Relatório de auditoria, versão 1 (exercício 3.1)

> **Assistente 2 (auditor):** Claude (Anthropic), 04/12/2026.
> **Objeto:** `B_relatorio_assistente_v1.md` (ChatGPT, pesquisa profunda, 04/12/2026).
> **Método:** conferência das afirmações centrais da v1 nas fontes primárias (Planalto, Res. CODEFAT
> nº 957/2022, TCU, Caixa, MTE e gov.br), com acesso em 04/12/2026. Cada achado tem um
> identificador para que a v2 o trate pelo número:
> **F** = erro factual; **L** = afirmação sem fonte ou lacuna de evidência; **I** = inferência
> indevida; **O** = omissão; **B** = falha de método do blueprint; **P** = pendência.

---

## Veredito

A v1 serve como esqueleto da jornada, mas ainda não serve como base de um blueprint AS-IS.
Há cinco problemas de fundo:

1. **Falta a ação central do cidadão.** A v1 diz que o trabalhador "acompanha passivamente"
   enquanto o empregador requer. Quem solicita o benefício, no prazo de 7 a 120 dias, é o
   trabalhador (I1).
2. **O frontstage do 0800 foi inventado.** A v1 transcreve falas da URA ("pressione 1",
   "pressione 9") e, na Parte VIII, admite que a árvore da URA não foi localizada (L2).
3. **A matriz normativa tem seis citações erradas**, entre elas o art. 20 da Lei 7.998 como
   "recurso ao CODEFAT em 60 dias" e o "Decreto 9.784/1999" (F2 a F5, F7).
4. **Achados do TCU foram transferidos para um canal que o TCU não auditou.** O Acórdão
   1.621/2026 trata do serviço digital do MTE, não do 0800 da Caixa (F8).
5. **Não há nenhuma URL**, apesar de a v1 afirmar que "todas as citações" têm link (L1).

Prioridade para a v2: I1, L2, F2, F3, F4, F8 e O3.

---

## 1. Erros factuais (F)

### F1 — Ministério errado e anacronismos

- **Trechos da v1:** "O Ministério do Trabalho e Previdência (MTP) é gestor normativo";
  "Cadeia de Valor do MTE (2019)"; "o site do MTP não explicita".
- **Fontes:** a Lei nº 14.261/2021 criou o MTP; seus arts. 1º a 8º foram revogados pela MP nº
  1.154/2023, convertida na Lei nº 14.600/2023, que reorganizou os ministérios com o Ministério
  do Trabalho e Emprego. Em 2019 não havia MTE: a área do trabalho estava no Ministério da
  Economia (Lei nº 13.844/2019).
- **A v2 deve:** usar MTE em toda a jornada. "MTP" só cabe como nome histórico em normas de
  2021–2022. A "Cadeia de Valor (2019)" precisa de fonte e do órgão correto, ou deve sair.

### F2 — Lei 7.998/1990, art. 20, não trata de recurso

- **Trechos da v1:** "Lei 7.998/90 art.20 prevê recurso ao Conselho do FAT dentro de 60 dias"
  (Parte VI); "Lei 7.998/1990 (art. 20 garante 60 dias para recursos)" (Parte IV, etapa 8);
  "MTE/CODEFAT julgam recursos"; pergunta 14.
- **Fonte:** o art. 20 atribui ao Ministério do Trabalho a Secretaria-Executiva do Codefat e as
  tarefas técnico-administrativas do seguro-desemprego e do abono. Não fala em recurso nem em 60
  dias. O recurso do trabalhador está no **art. 28 da Res. CODEFAT nº 957/2022**: julgamento em
  **única instância pela Secretaria de Trabalho**. O Codefat não julga recurso individual.
- **A v2 deve:** corrigir nas Partes IV, VI e VII e na pergunta 14, e transcrever o prazo de
  interposição da Res. 957, se houver. Na falta, aplicar a Lei 9.784 como norma subsidiária
  (ver F4).

### F3 — Lei 7.998/1990, art. 11, e os artigos de elegibilidade

- **Trechos da v1:** "art. 11 (Lei) define valor e duração"; "art.2º e art.4º c/c MP 665/2014 …
  Define elegibilidade"; "Lei 7.998/1990 (art.4, art.7: condições de elegibilidade)".
- **Fonte:** o art. 11 lista as receitas do FAT. A **duração** está no art. 4º (3 a 5 meses, de
  forma contínua ou alternada, por período aquisitivo, com duração definida pelo Codefat, na
  redação da Lei nº 13.134/2015). O **valor** está no art. 5º (faixas salariais). Os
  **requisitos** estão no art. 3º. A MP 665/2014 foi convertida na Lei nº 13.134/2015: citá-la
  como fonte vigente é anacrônico.
- **A v2 deve:** refazer essas linhas da matriz com os artigos corretos.

### F4 — Lei 9.784/1999: nome, prazos e artigos errados

- **Trechos da v1:** "prazo 5 dias para recurso prévio, 30 dias para decisão"; "O Decreto
  9.784/1999 (art.49) dá 30 dias para decisão de recurso administrativo"; "arts.2º e 11 (direitos
  do administrado)".
- **Fonte:** é **Lei**, não decreto. O **art. 59** fixa **10 dias** para interpor recurso, salvo
  disposição legal específica, e o **§1º**, **30 dias** para decidir, quando a lei não fixar
  outro prazo. O art. 49 trata do prazo para decidir após a instrução, não do recurso. O direito
  de recorrer está no art. 56. O art. 11 trata da irrenunciabilidade da competência. Pelo art. 69,
  a Lei 9.784 só se aplica subsidiariamente a processos regidos por norma própria.
- **A v2 deve:** citar primeiro a regra específica (Res. 957) e, só depois, a Lei 9.784 como
  subsidiária, com os artigos corretos.

### F5 — Portaria MTE nº 1.013/2015 não é base da relação MTE–Caixa

- **Trechos da v1:** "Segundo Portaria MTE 1013/2015, a Caixa realiza os pagamentos obedecendo às
  cláusulas do contrato com o MTE"; P3: "Portaria MTE 1013/2015 menciona 'cláusulas de
  contrato'".
- **Fonte:** a Portaria 1.013/2015 tratava da compensação pecuniária do Programa de Proteção ao
  Emprego (PPE) e foi revogada pela Portaria MTP nº 671/2021. A base da Caixa como pagadora é o
  **art. 15 da Lei 7.998** (pagamento pelos bancos oficiais federais) combinado com o **art. 64,
  §1º, da Res. 957** (Caixa como agente pagador).
- **A v2 deve:** remover a portaria e usar essa base.

### F6 — Horário do 0800 726 0207

- **Trecho da v1:** "seg–sex 8h–22h, sáb 10h–16h"; "Se fora do horário de atendimento …, não
  haverá acesso".
- **Fonte:** a página de atendimento da Caixa informa atendimento humano de segunda a sexta,
  das **8h às 21h**, e aos sábados, das 10h às 16h. O **atendimento eletrônico funciona 24 horas,
  7 dias por semana**. O escopo declarado do número é "PIS, Benefícios Sociais, FGTS e Cartão
  Social".
- **A v2 deve:** corrigir o horário. Fora do horário humano a URA continua atendendo; o que falta
  é o transbordo para o atendente. Isso muda as etapas 5 e 6 e o fail point de disponibilidade.

### F7 — Decreto nº 11.034/2022 descrito de forma errada

- **Trechos da v1:** "Trata de requisitos para SAC de entidades públicas federais"; "Não foi
  encontrado link oficial do decreto na íntegra"; "fixaria algumas metas (como 80% chamadas
  atendidas em 60 seg.)".
- **Fonte:** o decreto regulamenta o Código de Defesa do Consumidor para fixar normas sobre o SAC
  dos **fornecedores dos serviços regulados pelo Poder Executivo federal**. O texto está no
  Planalto. O art. 5º remete o tempo máximo de espera a ato dos órgãos reguladores. Não existe
  meta de "80% em 60 segundos" no decreto. A Caixa tem SAC próprio (0800 726 0101), diferente do
  0800 726 0207.
- **A v2 deve:** corrigir a descrição e tratar a aplicabilidade do decreto ao 0800 726 0207 como
  pendência (P7), não como fato.

### F8 — O Acórdão TCU 1.621/2026 não auditou o 0800 da Caixa

- **Trechos da v1:** "TCU ressaltou que a URA atual é insuficiente para explicar bloqueios"; no
  fail point F3, "Acórdão TCU 1621/2026: identificou falhas de comunicação e orientação", com
  confiança "Alta" sobre o atendente da Caixa; "O TCU reconheceu esses problemas e recomendou
  melhor integração".
- **Fonte:** a auditoria (TC 015.553/2025-6, julgado em 24/6/2026)
  avaliou o **serviço digital** do MTE: Portal Emprega Brasil e Carteira de Trabalho Digital,
  além do Empregador Web e dos sistemas usados pelo Sine. A notícia do TCU **não menciona a Caixa,
  o 0800, a URA nem atendentes da Caixa**. Os achados foram: dados digitados duas vezes no
  Empregador Web e no eSocial; bloqueios, indeferimentos e recursos decorrentes; canais de
  atendimento com dificuldade de responder rapidamente e trabalhador encaminhado de um lugar para
  outro; falta de base única de conhecimento; análise de recursos demorada e imprevisível. A
  decisão divulgada é uma **determinação** ao MTE para, em 180 dias, integrar o serviço ao
  eSocial, e não uma recomendação.
- **A v2 deve:** separar o que o TCU constatou (canais do MTE e rede Sine) do que é inferência
  para o 0800 da Caixa; escrever "determinou"; rebaixar a confiança dos fail points F2 e F3 para
  "inferência por analogia".

### F9 — Nomes de documentos, sistemas e canais

- **"DSD":** a v1 dá três versões incompatíveis. O documento é "emitido pelo empregador"; o MTE
  "emite o DSD (impresso)"; há "emissão do DSD semanalmente" pelo art. 65 da Res. 957. O serviço
  no gov.br diz que o trabalhador recebe **do empregador** o **Requerimento do Seguro-Desemprego**.
- **Resíduos de texto e nomes errados:** "hebraico/protocolo"; "Cartão de Trabalho Digital" (o
  nome é Carteira de Trabalho Digital); "empenhador web"; "SINE/FGTS" (FGTS não é unidade de
  atendimento); "instrumentos do CadÚnico (Cartão Cidadão)"; "SPB, SIAPE"; "Softplan?";
  "(fatura)".
- **A v2 deve:** usar os nomes oficiais e remover os resíduos.

### F10 — Volumes incompatíveis com as fontes

- **Trechos da v1:** "cerca de 3,4 milhões de requerimentos foram apresentados em 2024"; "Em
  2024, foram pagas ~18 milhões de parcelas".
- **Fontes:**
  - em 2024 houve cerca de **7,44 milhões** de pedidos, segundo o MTE (Estado de Minas);
  - só em setembro de 2025 foram **648.165** requerimentos do trabalhador formal, **80,6% via
    web** (boletim do IJSN com dados da BGSD/MTE);
  - o documento de contratação do MTE estima **170.366.759 parcelas em 60 meses**, cerca de 34
    milhões por ano.
- Os dois números da v1 ficam em torno da metade do que as fontes indicam, e nenhum tem fonte.
- **A v2 deve:** substituir pelos números com fonte e data.

### F11 — O instrumento MTE–Caixa não é inteiramente sigiloso

- **Trechos da v1:** "Contrato MTE–Caixa (não disponível)"; "Não foi possível obter o texto do
  contrato ou convênio".
- **Fonte:** o MTE publicou documento de contratação cujo objeto é a "operacionalização dos
  pagamentos do benefício Seguro-Desemprego": 170.366.759 parcelas a R$ 2,25, total de
  R$ 383.325.207,75, prazo de 60 meses, com fundamento no art. 64, §1º, da Res. 957 c/c o art. 15
  da Lei 7.998.
- **A v2 deve:** usar o documento e dizer se ele trata também do atendimento ao cidadão (0800) ou
  só do pagamento. Se só do pagamento, a obrigação de atender por telefone vem de outro
  instrumento, e isso entra em P3.

---

## 2. Afirmações sem fonte e lacunas de evidência (L)

### L1 — Nenhuma URL no relatório

- A v1 termina dizendo que "Todas as citações de páginas governamentais ou oficiais foram
  referenciadas com link e linha de texto". Não há uma única URL. A coluna "Fonte (link)" da
  matriz traz só rótulos como "Planalto (Lei 7.998/90)".
- **A v2 deve:** dar URL completa e data de acesso para toda fonte.

### L2 — Roteiros de URA inventados

- **Trechos da v1:** "Bem-vindo ao Caixa Cidadão. Para seguro-desemprego, pressione X";
  "Pressione 1 para saber se seu benefício já foi habilitado"; "Pressione 2 para receber
  orientações gerais"; "pressione 9 para falar com atendente".
- Isso contradiz a própria Parte VIII, que classifica a árvore da URA como "NÃO VERIFICADO".
- **A v2 deve:** remover os roteiros e descrever a URA como hipótese, com o mínimo verificado:
  atendimento eletrônico 24h e escopo de PIS, benefícios sociais, FGTS e cartão social (F6).

### L3 — Números e nomes de empresas sem fonte

- "até 250 mil chamadas/dia no lançamento do serviço"; "a Caixa citou 1.500 operadores em 2012";
  "Caixa (contrato com Speedmais/Prosegur)"; "dezenas de manifestações" no Fala.BR; "relatos de
  usuários em fóruns"; processamento "em até alguns dias úteis".
- **A v2 deve:** dar fonte ou retirar. Nome de empresa contratada sem fonte não pode ficar: é
  afirmação sobre terceiros que pode ser falsa.

### L4 — Comportamento do atendente e acesso a sistemas apresentados como fato

- "sistemas de voice-over-IVR acessam bases da Caixa para autenticar cidadão (por CPF, PIS)";
  "o atendente pesquisa no sistema de pagamento do seguro-desemprego (via Dataprev/Caixa)"; "ele
  pode dizer 'seu benefício está bloqueado pelo MTE' … (conforme relatos)"; "Não faz nenhum
  cadastro em nome do cidadão".
- **A v2 deve:** marcar cada item como hipótese a validar (P3), não como fato.

### L5 — Normas citadas sem transcrição

- Res. 957, arts. 8º, 13 a 15 e 64 a 66; Lei 14.129/2021, arts. 14 e 20–21; Lei 13.460/2017,
  art. 5º, VI e VII; LGPD, art. 7º, III.
- Na Lei 13.460, o art. 5º traz **diretrizes** de atendimento (VI, cumprimento de prazos e normas
  procedimentais; VII, definição, publicidade e observância de horários). Os **direitos básicos**
  do usuário estão no art. 6º.
- **A v2 deve:** transcrever um trecho curto de cada dispositivo que usar.

---

## 3. Inferências indevidas (I)

### I1 — O trabalhador não é passivo: falta a ação central da jornada

- **Trechos da v1:** "o cidadão acompanha passivamente"; "Se o empregador não concluir o
  processo, o trabalhador não tem ação a essa altura, aguardando"; "Trabalhador recebe
  documentos, aguarda conclusão do requerimento".
- **Fontes:** pelo serviço no gov.br, o trabalhador recebe do empregador o Requerimento do
  Seguro-Desemprego e **ele mesmo solicita** o benefício pela Carteira de Trabalho Digital ou pelo
  gov.br, ou presencialmente na SRT ou no Sine (Res. 957, art. 5º). O prazo de 7 a 120 dias do
  art. 41 é do trabalhador.
- **Efeito:** o blueprint perde a ação mais importante do cidadão. A etapa 3 tem de ser
  "Trabalhador solicita o benefício", com seus canais e evidências.

### I2 — Gravidade e confiança mal calibradas

- A v1 diz: "não identificamos caso de perda total de direito". Perder o prazo de 120 dias impede
  a habilitação daquela dispensa. É o caso mais grave da jornada e deve ser **crítico**.
- A confiança "Alta" de F1 e F3 apoia-se no TCU, que não auditou o 0800 (F8). F6 é classificado
  como gravidade "Alta" com base em "relatos".
- **A v2 deve:** usar escala explícita (crítica, alta, média, baixa) e ligar a confiança ao tipo
  de evidência: norma, auditoria, dado oficial, inferência ou hipótese.

### I3 — "O 0800 só serve para informação" é afirmado e perguntado ao mesmo tempo

- **Trecho da v1:** "(saiba que só serve para informação, não oficial)". A pergunta 1 da Parte X
  pergunta exatamente isso.
- **As fontes divergem:** a página de perguntas frequentes do Seguro-Desemprego na Caixa inclui o
  0800 726 0207 entre os canais indicados para requerer, ao lado do CAIXA Tem e do Portal Cidadão.
  Já a Res. 957, art. 5º, lista como canais o gov.br, a Carteira de Trabalho Digital e o
  atendimento presencial na SRT ou no Sine.
- **A v2 deve:** não afirmar nem uma coisa nem outra; registrar a divergência como P6 e como
  possível fail point (informação oficial contraditória sobre onde requerer).

### I4 — Notificação: "poderão" virou "só"

- **Trecho da v1:** o fail point F4 transcreve que as notificações "poderão ser realizadas
  exclusivamente por meio digital", mas a descrição diz que "o normativo permite **só** envio por
  portal/app, sem carta".
- **A v2 deve:** transcrever o art. 8º da Res. 957 e dizer se é regra ou faculdade. O efeito no
  blueprint (o cidadão que não acessa o gov.br descobre a pendência ligando) continua válido como
  hipótese.

---

## 4. Omissões (O)

### O1 — Backstage e processos de suporte omitidos

- O **Empregador Web**, com transmissão por certificado ICP-Brasil (Res. 957, art. 40, §1º).
- A **unidade gestora** no MTE (o TCU apontou, em 2024, a CGGB, dentro da SPPT) e a
  **Secretaria que julga o recurso** (Res. 957, art. 28).
- A **Dataprev** como processadora dos requerimentos, contratada pelo MTE.
- A **operação de pagamento da Caixa**, que tem três modalidades: crédito em conta indicada na
  Caixa ou em outro banco por TED; crédito em conta Caixa selecionada automaticamente; crédito em
  Poupança Social Digital, movimentada pelo CAIXA Tem (Lei nº 14.075/2020), para quem não tem
  conta na Caixa.
- A **base de conhecimento** do atendimento (o TCU apontou falta de base única nos canais do MTE).
- A **BGSD** como base estatística do programa.

### O2 — Evidências físicas omitidas ou genéricas

- Faltam:
  - o **Requerimento do Seguro-Desemprego** entregue pelo empregador, com seu número;
  - o termo de rescisão;
  - a tela de solicitação na Carteira de Trabalho Digital;
  - a notificação na conta gov.br;
  - o eventual protocolo do atendimento no 0800 (a verificar);
  - o extrato do crédito no CAIXA Tem ou no banco;
  - o cartão ou a biometria para saque.
- "Gravação da ligação" e "anotações do atendente" não são evidências físicas: o cidadão não as
  vê. Evidência física é o que o cidadão vê, ouve ou guarda.

### O3 — Fail points não identificados

| Fail point omitido | Etapa e camada | Evidência |
|---|---|---|
| Perda do prazo de 120 dias para solicitar | Solicitação; ação do cidadão | Res. 957, art. 41 (crítico) |
| Recurso demorado e imprevisível | Recurso; backstage do MTE | TCU, Ac. 1.621/2026 |
| Trabalhador encaminhado de um canal a outro (Caixa, MTE, Sine) | Atendimento; frontstage | TCU para os canais do MTE; inferência para o 0800 |
| Informação oficial contraditória sobre onde requerer | Informação; frontstage | FAQ da Caixa × Res. 957, art. 5º (I3) |
| Atendimento humano só das 8h às 21h, URA 24h | Ligação; frontstage | Caixa (F6) |
| Crédito em conta não reconhecida ou não encontrada pelo cidadão | Pagamento; suporte da Caixa | Hipótese, a partir das três modalidades de crédito (O1) |
| Notificação digital não vista | Acompanhamento; suporte | Res. 957, art. 8º (I4) |

### O4 — Normativos omitidos

- Lei 7.998/1990, arts. 3º (requisitos), 4º (duração), 5º (valor) e 15 (pagamento pelos bancos
  oficiais).
- Res. 957/2022, arts. 5º (canais), 28 (recurso), 40, §1º (Empregador Web), 41 (prazo) e 64, §1º
  (agente pagador).
- Lei nº 14.075/2020 (Poupança Social Digital).
- Lei nº 14.129/2021, art. 3º, XVI (permanência do atendimento presencial), relevante para o
  trabalhador sem autonomia digital.
- Lei 9.784/1999, arts. 56 e 59, como norma subsidiária (F4).

### O5 — A pendência P5 ignorou o anexo

- O anexo do exercício 2.1 já trazia a CGGB/SPPT (documento do TCU de 2024) e o art. 28 da
  Res. 957. A v1 diz que "não foi possível obter" a unidade.
- **A v2 deve:** partir do anexo e verificar a estrutura vigente do MTE.

---

## 5. Falhas de método do blueprint (B)

### B1 — Linha de visibilidade inconsistente

- O cabeçalho da tabela diz "Frontstage (Caixa/URA)", mas nas etapas 2 e 4 o frontstage é o app
  do MTE.
- Na etapa 7, "Atendente consulta sistema interno" está no frontstage, enquanto o texto abaixo da
  tabela diz que essa consulta é backstage. A v1 chega a usar "semifront".
- **Regra para a v2:**
  - frontstage é o que o cidadão vê ou ouve de quem presta o serviço (pessoa, URA, app);
  - backstage é o que esse prestador faz sem o cidadão ver;
  - suporte são os sistemas e as unidades que apoiam sem contato com o cidadão.
- Cada etapa deve dizer qual é o canal: 0800 da Caixa, serviço digital do MTE, Sine ou empregador.

### B2 — Etapas misturadas e etapa de pagamento ausente

- A etapa 3 mistura a ação do empregador com a do trabalhador.
- A etapa 8 mistura correção, recurso e pagamento.
- O recebimento das parcelas, que é uma etapa visível para o cidadão, não existe como etapa
  própria.
- **Sequência sugerida:**
  1. dispensa e entrega do requerimento;
  2. busca de informação;
  3. solicitação do benefício;
  4. acompanhamento e descoberta da pendência;
  5. ligação ao 0800 e URA;
  6. atendente;
  7. correção ou recurso (caminho de exceção);
  8. recebimento das parcelas.

### B3 — Fail points fora do blueprint

- A tabela da Parte IV marca só F1 a F3. F4 a F6 não estão ancorados em etapa e camada, e F5 e F6
  apoiam-se em "relatos".
- **A v2 deve:** ancorar cada fail point em uma etapa, uma camada e um tipo de evidência.

---

## 6. Pendências (P)

| ID | Situação após esta auditoria | O que fazer |
|---|---|---|
| P1 — árvore da URA | Aberta. A v1 preencheu a lacuna com roteiros inventados (L2). | Manter como hipótese; validar no grill-me. |
| P2 — vínculo dos atendentes | Aberta. Nem a v1 nem esta auditoria acharam fonte. | Retirar nomes de empresas (L3). |
| P3 — integração Caixa–MTE–Dataprev | Parcial. O documento do MTE dá o objeto do pagamento (F11); o acesso do atendente a sistemas segue sem fonte (L4). | Ler o documento; manter o resto como hipótese. |
| P4 — volume e motivos das ligações | Parcial. Há volumes anuais de requerimentos (F10); não há dados de chamadas. | Usar os volumes com fonte; manter as chamadas como lacuna. |
| P5 — unidade do MTE | Parcial. O anexo já trazia CGGB/SPPT e o art. 28 (O5). | Confirmar a estrutura vigente. |
| **P6 (nova)** — o 0800 recebe requerimento? | Fontes oficiais divergem (I3). | Registrar a divergência; validar no grill-me. |
| **P7 (nova)** — o Decreto 11.034 se aplica ao 0800 726 0207? | Questão de interpretação (F7). | Tratar como pendência, não como fato. |

---

## 7. O que a v2 precisa fazer

1. Corrigir F1 a F11 em **todas** as partes em que aparecem: síntese, blueprint, fail points,
   matriz, tempos e perguntas.
2. Remover os roteiros de URA (L2) e os números e nomes sem fonte (L3).
3. Pôr URL completa e data de acesso em toda fonte (L1).
4. Reescrever as etapas com a solicitação feita pelo trabalhador e uma etapa própria de pagamento
   (I1, B2).
5. Refazer a linha de visibilidade, dizendo o canal de cada etapa (B1).
6. Incluir os fail points de O3, recalibrar gravidade e confiança (I2) e ancorar cada um em etapa e
   camada (B3).
7. Incluir os normativos de O4, com trecho transcrito (L5).
8. Trazer a tabela de pendências P1 a P7 atualizada.
9. Citar o identificador (F1, L2, I1, O3…) ao tratar cada achado.

---

## Fontes consultadas (acesso em 04/12/2026)

**Legislação**

- Lei nº 7.998/1990 (texto compilado): https://planalto.gov.br/ccivil_03/Leis/L7998.htm
- Lei nº 9.784/1999: https://www.planalto.gov.br/ccivil_03/leis/L9784.htm
- Lei nº 13.460/2017: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13460.htm
- Lei nº 14.075/2020: https://www.planalto.gov.br/CCIVIL_03/_Ato2019-2022/2020/Lei/L14075.htm
- Lei nº 14.129/2021: https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/Lei/L14129.htm
- Lei nº 14.261/2021 (criação do MTP, revogada): https://www.planalto.gov.br/ccivil_03/_Ato2019-2022/2021/Lei/L14261.htm
- Lei nº 14.600/2023: https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2023/lei/l14600.htm
- Decreto nº 11.034/2022: https://www.planalto.gov.br/ccivil_03/_Ato2019-2022/2022/Decreto/D11034.htm
- Res. CODEFAT nº 957/2022: https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm
- Res. CODEFAT nº 957/2022 (cópia do texto publicado no DOU): https://www.lex.com.br/resolucao-codefat-no-957-de-21-de-setembro-de-2022/
- Resoluções do Codefat sobre seguro-desemprego: https://portalfat.trabalho.gov.br/resolucoes-2/resolucoes-por-assunto/seguro-desemprego/
- Portaria MTE nº 1.013/2015: https://www.legisweb.com.br/legislacao/?id=287277

**Controle**

- TCU, notícia do Acórdão 1.621/2026: https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais
- TCU, sumário executivo da auditoria: https://portal.tcu.gov.br/publicacoes-institucionais/sumario-executivo/auditoria-seguro-desemprego-emprega-brasil
- TCU, Minuto do TCU (determinação de 180 dias): https://portal.tcu.gov.br/imprensa/minuto-do-tcu/ymsa6f08xc1prjuumv6xor8m
- TCU, ofício de 2024 que encaminha o Acórdão 135/2024 (CGGB/SPPT e Dataprev): https://www2.camara.leg.br/atividade-legislativa/comissoes/comissoes-permanentes/cssf/arquivos/12-02-2024-aviso-50-gp-tcu

**Caixa, MTE e gov.br**

- Caixa, canais de atendimento e horários: https://www.caixa.gov.br/atendimento
- Caixa, perguntas frequentes do Seguro-Desemprego: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx
- Caixa, pagamento em Poupança Social Digital: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes-poupanca-social-digital/Paginas/default.aspx
- gov.br, Solicitar o seguro-desemprego: https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego
- MTE, documento de contratação da Caixa para os pagamentos: https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf

**Dados**

- IJSN, boletim do Seguro-Desemprego (BGSD, setembro de 2025): https://ijsn.es.gov.br/Media/IJSN/PublicacoesAnexos/boletins/Seguro_desemprego/Seguro%20Desemprego%20-%20Setembro%20de%202025.pdf
- Estado de Minas, 7,44 milhões de pedidos em 2024: https://www.em.com.br/emfoco/2025/02/26/um-direito-ameacado-pela-crise-e-pelas-novas-regras-confira/
