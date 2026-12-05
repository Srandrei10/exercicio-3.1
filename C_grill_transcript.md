# C — Transcript da sessão grill-me (exercício 3.1)

> **Ferramenta:** skill `grill-me`, conduzida pelo Claude (Anthropic) em 04/12/2026.
> **Entrevistado:** Andrei Rodrigues (aluno).
> **Objeto:** decisões do Service Blueprint AS-IS do atendimento ao Seguro-Desemprego (trabalhador
> formal) pelo 0800 726 0207 da Caixa, a partir de `B_relatorio_assistente_v3.md`.
> **Regra da sessão:** uma pergunta por rodada, sempre com a resposta recomendada pelo
> entrevistador; o entrevistado confirma, corrige ou decide.
> **PII:** a sessão não cita nomes de servidores, empregados ou atendentes.

---

## Rodada 1 — Recorte do blueprint

**Claude:**

O v3 descreve oito etapas (dispensa, busca de informação, solicitação, acompanhamento, ligação e
URA, atendente, correção ou recurso, pagamento), com o 0800 como ramificação eventual. O serviço do
exercício, porém, é o "Atendimento ao Seguro-Desemprego pela URA da Caixa". Qual recorte o
blueprint usa?

- a) Jornada inteira em oito etapas, com o 0800 como ramificação destacada e as etapas 5 e 6 em
  mais detalhe.
- b) Só o contato com o 0800 (ligação, URA, atendente, encerramento), com o resto como contexto
  fora do blueprint.
- c) Jornada inteira, sem destaque para o 0800.

**Recomendação: (a).** A hipótese central do trabalho, desde o meta-prompt, é que a demanda do
0800 nasce de falhas em outras etapas: prazo, dado do empregador, notificação, pagamento. Recortar
só o telefonema esconde a origem da demanda e, sem a árvore da URA verificada (P1), deixaria o
blueprint quase todo em hipótese.

**Andrei:**

a

---

## Rodada 2 — Persona da raia "ações do cidadão"

**Claude:**

Com a jornada inteira decidida, a raia de ações do cidadão precisa seguir uma pessoa só. No mapa de
atores do exercício 2.1 você dividiu o usuário em dois subgrupos: trabalhador com autonomia digital
e trabalhador com baixa autonomia digital. Quem o blueprint segue?

- a) Trabalhador formal com **baixa autonomia digital**: solicita presencialmente no SINE ou na
  SRT, não acompanha a conta gov.br e descobre pendência ou pagamento ligando para o 0800.
- b) Trabalhador formal com **autonomia digital**: o caminho majoritário (80,6% dos requerimentos
  via web em setembro de 2025, BGSD/MTE).
- c) Os dois, em duas raias paralelas de ações do cidadão.

**Recomendação: (a).** O objeto do blueprint é o 0800, e o mapa 2.1 já apontou esse subgrupo como o
que a notificação digital (Res. 957, art. 8º) empurra para o telefone. O caminho digital majoritário
fica registrado como contexto nas etapas 3 e 4, sem raia própria; duas raias (c) dobrariam o
blueprint sem mudar os fail points.

**Andrei:**

a

---

## Rodada 3 — Etapas e pontos de entrada no 0800

**Claude:**

Com a persona de baixa autonomia digital, as oito etapas do v3 ficam assim, na visão do cidadão:

1. Dispensa: recebe do empregador o Requerimento do Seguro-Desemprego e o TRCT.
2. Busca informação sobre onde e até quando pedir.
3. Solicita o benefício presencialmente no SINE ou na SRT (documento com foto, CPF e NIS).
4. Aguarda o resultado, sem acompanhar a conta gov.br.
5. Liga para o 0800 726 0207 e passa pelo atendimento eletrônico (URA).
6. Fala com o atendente da Caixa.
7. Corrige o dado com o empregador e/ou recorre (caminho de exceção).
8. Recebe as parcelas.

A dúvida é por onde o cidadão entra no 0800.

- a) Oito etapas nessa ordem, com **dois gatilhos** para as etapas 5 e 6: pendência na habilitação
  (vindo da etapa 4) e problema com a parcela (vindo da etapa 8). No diagrama, as duas entradas
  aparecem como setas de retorno.
- b) Oito etapas lineares, com o 0800 só depois da etapa 4.
- c) Nove etapas, duplicando o 0800: uma ligação antes da habilitação e outra no pagamento.

**Recomendação: (a).** A própria página da Caixa apresenta o 0800 como canal para consultar a
liberação de parcelas, e o Termo de Referência do Contrato 07/2026 (item 5.3.23.5) obriga a Caixa a
atender beneficiário com benefício bloqueado. Ou seja, o pagamento é provavelmente o gatilho mais
comum do 0800. A opção (b) perde esse gatilho; a (c) repete etapas iguais.

**Andrei:**

a

---

## Rodada 4 — Como a persona fica sabendo do resultado (etapa 4)

**Claude:**

Há uma contradição entre a persona e a norma. A Res. 957, art. 5º, caput, manda o trabalhador se
cadastrar no gov.br e só abre o atendimento presencial (§2º) para quem não consegue usar as
plataformas. O art. 8º permite notificação exclusivamente digital, mas "mediante anuência do
segurado e cadastramento". E o art. 27, §4º, presume a ciência cinco dias depois de a notificação
ser disponibilizada no sistema, o que começa a contar o prazo de recurso. Não achei fonte que diga
como é notificado quem pediu presencialmente e não tem conta gov.br ativa. Como o blueprint trata a
etapa 4?

- a) Assumir que a persona criou a conta gov.br no atendimento presencial e deu a anuência, mas não
  a acessa: a notificação existe, ela não vê (FP4).
- b) Não assumir nada: na etapa 4 o frontstage fica **vazio** ("nenhum contato ativo do serviço com
  o cidadão"), FP4 entra como hipótese e o mecanismo de notificação do requerente presencial vira a
  pendência **P8**.
- c) Assumir que o SINE ou a SRT avisa o resultado pessoalmente.

**Recomendação: (b).** (a) e (c) preenchem uma lacuna com suposição. O frontstage vazio é, ele
próprio, o achado: nessa etapa o serviço não fala com o cidadão, e é esse silêncio que o leva ao
0800. P8 vai para a lista de validação, junto com P1 a P7.

**Andrei:**

b

---

## Rodada 5 — Como desenhar a URA sem a árvore verificada (etapa 5, P1)

**Claude:**

Você decidiu, antes da pesquisa, não ligar para o 0800 ("vamos chutar"). O que está verificado na
etapa 5 é pouco: o número, o escopo declarado (PIS, benefícios sociais, FGTS e cartão social) e o
atendimento eletrônico 24 horas, 7 dias por semana. Menu, autenticação, protocolo e regra de
transbordo não foram verificados. Como o blueprint desenha a URA?

- a) Uma caixa única no frontstage, "Atendimento eletrônico 24h — árvore não verificada (P1)", com
  **três saídas** marcadas como hipótese: resolve sozinho e encerra; transborda para o atendente
  (etapa 6), só no horário humano; o cidadão desiste ou liga de novo.
- b) Um menu plausível, "chutado" (opção 1 seguro-desemprego, opção 9 atendente etc.), marcado como
  hipótese.
- c) Caixa-preta, sem saídas.

**Recomendação: (a).** As três saídas existem em qualquer URA e são elas que ligam a etapa 5 aos
fail points (FP5, FP6) e à etapa 6; o conteúdo do menu não muda nenhuma conclusão. Um menu chutado
(b) pode ser lido como fato pelo professor e repete o erro L2 da v1, que a auditoria mandou
retirar. A caixa-preta (c) quebra o fluxo do blueprint.

**Andrei:**

a

---

## Rodada 6 — O que acontece com o atendente (etapa 6)

**Claude:**

O que se sabe da etapa 6: existe atendimento humano nos horários publicados (segunda a sexta, 8h às
21h; sábado, 10h às 16h), e o Termo de Referência do Contrato 07/2026 (item 5.3.23.5) obriga a
Caixa a atender beneficiário com benefício bloqueado, sem dizer o canal. O que o atendente vê nos
sistemas não foi verificado (P3). Como o blueprint organiza a etapa?

- a) Frontstage: atendente da Caixa no horário publicado. Backstage: consulta aos sistemas de
  pagamento da Caixa (hipótese). Suporte: Contrato 07/2026 e interface com MTE/Dataprev (P3). A
  etapa se divide pela **natureza do problema**: se é bloqueio ou dúvida de **pagamento** (Caixa), o
  atendente resolve ou orienta e o fluxo segue para a etapa 8; se é **impedimento de habilitação**
  (MTE), o atendente não decide e encaminha o cidadão ao gov.br ou ao SINE, e o fluxo segue para a
  etapa 7. Esse encaminhamento é o FP7, como hipótese para o 0800.
- b) Assumir que o atendente vê o status da habilitação no MTE e explica o motivo do impedimento.
- c) Deixar o backstage da etapa 6 em branco.

**Recomendação: (a).** A bifurcação pagamento × habilitação é o núcleo da etapa e tem apoio
documental: o TR trata de bloqueio de cartão, senha e parcela, e a Res. 957 deixa habilitação e
recurso com o MTE. A opção (b) volta à afirmação sem fonte que a auditoria v1 marcou como L4.

**Andrei:**

a

---

## Rodada 7 — Onde fica o empregador (etapas 1 e 7)

**Claude:**

O empregador não é parte do serviço público, mas produz o dado de que tudo depende. No mapa 2.1
você o classificou como "coprodutor obrigado do dado", com alto impacto causal. Ele aparece em duas
etapas: na 1, entregando o Requerimento e transmitindo os dados pelo Empregador Web (Res. 957, art.
40, §§1º e 3º); na 7, quando o trabalhador precisa pedir a ele a correção do dado (art. 27, §7º).
Onde ele entra no blueprint?

- a) No **frontstage** das etapas 1 e 7, porque é quem o cidadão vê e com quem fala. A transmissão
  pelo Empregador Web fica no backstage; eSocial, CNIS e Dataprev, no suporte.
- b) Numa raia própria, "coprodutor", acima do frontstage, fora das cinco camadas.
- c) Fora do blueprint, como antecedente do serviço.

**Recomendação: (a).** As cinco camadas de Shostack não têm raia extra, e a regra do frontstage
decidida no v3 é "o que o cidadão vê ou ouve de quem presta o serviço". Na etapa 1 e na etapa 7, é
o empregador. Tirá-lo do blueprint (c) apagaria a origem de FP2 e FP12.

**Andrei:**

a

---

## Rodada 8 — Quem julga o recurso no blueprint (etapa 7, P5)

**Claude:**

Para a persona, o recurso entra presencialmente no SINE ou na SRT (Res. 957, art. 27, §1º, admite
o presencial), no prazo de 120 dias da notificação (art. 27, §2º). O art. 28 manda julgar em única
instância pela "Secretaria de Trabalho", unidade que não existe na estrutura do Decreto 12.764/2025.
O decreto põe a Secretaria de Proteção ao Trabalhador e, dentro dela, o Departamento de Gestão de
Benefícios, que coordena habilitação, concessão e pagamento. Como o blueprint nomeia o julgador?

- a) Backstage da etapa 7: "MTE — unidade julgadora a confirmar (P5)". SPT e DGB ficam no suporte,
  como unidades gestoras do programa.
- b) Nomear o DGB como julgador, por inferência da competência do decreto.
- c) Usar literalmente "Secretaria de Trabalho", como na Res. 957.

**Recomendação: (a).** Coordenar habilitação e concessão não é o mesmo que julgar recurso; a
competência pode estar delegada a outra unidade, e só o regimento interno ou uma portaria
resolveriam. A opção (c) nomeia uma unidade que não existe mais, e a (b) é inferência apresentada
como fato.

**Andrei:**

a

---

## Rodada 9 — Quais fail points entram no blueprint e com que identificação

**Claude:**

O v3 fechou com onze fail points: FP1 a FP10 e FP12 (o FP11 saiu por ser lacuna documental). Dois
deles são hipóteses para o 0800: FP5 (a URA não leva ao atendente) e FP7 (encaminhamento entre
Caixa, MTE e SINE). Como o blueprint os apresenta?

- a) Os onze, **com os IDs do v3**, cada um ancorado em etapa e camada. Os de confiança baixa ou não
  avaliada (FP5, FP7 no 0800, FP10) levam marca de hipótese. Uma nota explica a ausência do FP11.
- b) Os onze, renumerados de FP1 a FP11, para o blueprint ficar mais limpo.
- c) Só os de confiança alta ou média, cortando FP5, FP7 e FP10.

**Recomendação: (a).** Manter os IDs do v3 permite ao professor rastrear cada fail point até a
evidência da Parte B; renumerar (b) quebra essa ligação. Cortar as hipóteses (c) esconde
justamente os pontos do 0800 que a validação precisa testar.

**Andrei:**

a

---

## Rodada 10 — A tese da "demanda por falha": quais fail points geram ligação ao 0800

**Claude:**

A hipótese do trabalho desde o meta-prompt é que parte das ligações ao 0800 nasce de falhas em
outras etapas. Sem os motivos de ligação da Caixa (P4), isso não se mede. Como o blueprint e o
diagrama mostram essa relação?

- a) Setas explícitas, rotuladas "gera ligação ao 0800 (hipótese)", saindo de seis fail points que
  levam o cidadão ao telefone para saber o que está acontecendo: FP2 (dado divergente trava a
  habilitação), FP3 (não entende o motivo), FP4 (não percebe a notificação), FP8 (recurso demora),
  FP9 (informação desatualizada sobre onde pedir) e FP10 (não acha o crédito). FP1, FP5, FP6, FP7 e
  FP12 não geram a primeira ligação: ou acontecem dentro do 0800, ou o telefone não resolve.
- b) Sem setas; a tese fica só no texto.
- c) Setas de todos os onze fail points para o 0800.

**Recomendação: (a).** A tese é o fio condutor do trabalho e o diagrama da Parte D é avaliado pelas
relações explícitas. Só texto (b) perde isso; ligar todos (c) dilui a tese e inclui casos em que a
ligação não faz sentido, como o prazo de 120 dias já perdido. O rótulo "hipótese" e a remissão a P4
deixam claro que é tese a validar.

**Andrei:**

a

---

## Rodada 11 — Gravidade do FP4 para a persona escolhida

**Claude:**

No v3, o FP4 (notificação digital não percebida) é de gravidade alta e confiança média. Para a
persona de baixa autonomia digital, ele pesa mais: pelo art. 27, §4º, da Res. 957, a ciência é
presumida cinco dias depois de a notificação ser disponibilizada, e a partir daí correm os 120 dias
de recurso (art. 27, §2º). Quem não acessa a conta pode perder o prazo de recurso sem saber que foi
indeferido. A escala do próprio v3 define "crítica" como o que "pode comprometer o acesso ao
benefício ou ocasionar perda da janela regulamentar". Qual gravidade o FP4 recebe?

- a) **Crítica** para a persona, com confiança **média**: a presunção de ciência é norma (alta), mas
  o não acesso é característica da persona e o mecanismo de notificação do requerente presencial
  está em P8.
- b) Manter **alta**, como no v3.
- c) Rebaixar para **média**, porque não se sabe se a notificação chega a existir para quem pediu
  presencialmente (P8).

**Recomendação: (a).** Pela escala do v3, a perda da janela de recurso é exatamente o critério de
"crítica". O v3 classificou o FP4 pensando no usuário médio; a decisão da rodada 2 mudou a
persona, e a gravidade tem de acompanhar. Rebaixar por causa de P8 (c) confunde gravidade com
confiança: P8 afeta a confiança, não o dano.

**Andrei:**

a

---

## Rodada 12 — Como a persona recebe as parcelas (etapa 8)

**Claude:**

O Termo de Referência do Contrato 07/2026 (itens 5.3.8.1 a 5.3.8.16) fixa uma ordem de pagamento:
conta indicada no lote; conta Caixa selecionada automaticamente; Poupança Social Digital, aberta
automaticamente e movimentada pelo CAIXA Tem (Lei 14.075/2020); e, por exceção, pagamento em
agência, lotérica, CAIXA Aqui ou autoatendimento. Para a persona há uma tensão: a modalidade padrão
de quem não tem conta é uma conta **digital**. Não há fonte que diga qual modalidade a persona
recebe. O que o blueprint mostra na etapa 8?

- a) A **ordem do TR** no frontstage, destacando o caminho provável da persona: Poupança Social
  Digital aberta automaticamente, movimentada pelo CAIXA Tem; sem o aplicativo, saque em lotérica,
  agência ou CAIXA Aqui. O FP10 (não acha ou não consegue movimentar o crédito) fica ancorado
  nesse ponto, como hipótese.
- b) Assumir que a persona indicou uma conta no requerimento.
- c) Assumir saque com cartão em lotérica.

**Recomendação: (a).** A ordem do TR é a regra documentada, e a tensão entre persona sem
autonomia digital e conta digital é exatamente onde o FP10 acontece. As opções (b) e (c) escolhem
uma modalidade sem evidência e apagam o fail point.

**Andrei:**

a

---

## Rodada 13 — Formato do diagrama da Parte D

**Claude:**

A Parte D pede um diagrama mermaid com relações explícitas. O blueprint decidido tem oito etapas,
cinco camadas, onze fail points, dois gatilhos de entrada no 0800, a bifurcação da etapa 6 e seis
setas de "gera ligação". Como desenhar?

- a) **Dois diagramas** no mesmo arquivo, ambos com setas rotuladas: D1, o **fluxo da jornada**
  (etapas, gatilhos, bifurcação pagamento × habilitação, setas de retorno e setas dos fail points
  para o 0800); D2, o **blueprint em camadas** (cinco blocos, um por camada, com as linhas de
  interação, visibilidade e interação interna como fronteiras, e ligações verticais por etapa).
- b) Um diagrama único com tudo.
- c) Um diagrama do tipo `journey` do mermaid, com notas.

**Recomendação: (a).** Um diagrama único passaria de cinquenta nós e ficaria ilegível; o tipo
`journey` não tem setas entre elementos, e a rubrica pede relações explícitas. Separar fluxo e
camadas segue a própria lógica do blueprint: a sequência no eixo horizontal, a profundidade no
vertical.

**Andrei:**

a

---

## Rodada 14 — Validação das pendências e a decisão de não ligar

**Claude:**

O blueprint fecha com oito pendências: P1 (árvore da URA), P2 (vínculo dos atendentes), P3
(sistemas e poderes do atendente), P4 (volume e motivos das ligações), P5 (unidade que julga o
recurso), P6 (o 0800 recebe requerimento?), P7 (o Decreto 13.135 se aplica ao 0800?) e P8 (como é
notificado quem pediu presencialmente). O serviço do exercício é, literalmente, a URA, e o
frontstage da etapa 5 está todo em hipótese. Você decidiu não ligar. Mantém?

- a) **Ligar agora, uma vez, cerca de 10 minutos**, sem informar dados pessoais reais: anotar o
  menu, se a URA exige CPF ou NIS antes de qualquer opção, se há opção de seguro-desemprego, se
  oferece atendente e se informa protocolo. Isso resolve P1, avança P6 e testa FP5 e FP6.
- b) Manter a decisão de não ligar: P1 a P8 ficam como pendências do AS-IS, cada uma com o
  instrumento de validação (ligação de teste para P1 e P6; pedido de acesso à informação à Caixa
  pelo Fala.BR para P2, P3 e P4; ao MTE para P5 e P8; parecer jurídico para P7).
- c) Deixar as pendências sem instrumento nem responsável.

**Recomendação: (a).** É a lacuna mais visível do blueprint e a mais barata de fechar: dez minutos
trocam uma caixa de hipótese por observação direta no exato objeto do exercício. Se você mantiver a
decisão, a (b) é aceitável, desde que cada pendência saia com instrumento e responsável; a (c) não.

**Andrei:**

a

---

## Rodada 15 — Roteiro da ligação de teste ao 0800 726 0207

**Claude:**

Decisão tomada: ligar uma vez. Para a observação valer como evidência, ela precisa seguir um
roteiro fixo e não pode expor dado pessoal (o repositório é público).

- **Hora:** são quase 21h de sexta-feira. Se a ligação for depois das 21h, ela testa exatamente o
  cenário fora do horário humano (FP6): anote o que a URA diz sobre atendente.
- **Não digite CPF, NIS ou senha.** Se a URA exigir CPF antes de qualquer opção, pare aí: isso já é
  o achado (autenticação antes do menu e do transbordo).
- **Anote, em ordem:**
  1. data e hora exatas da ligação;
  2. a mensagem inicial e as opções do primeiro menu, com o número de cada uma;
  3. se existe opção específica de seguro-desemprego e em que nível ela aparece;
  4. o que a URA pede antes de informar algo (CPF, NIS, data de nascimento, nada);
  5. se existe opção de falar com atendente e o que acontece ao escolhê-la a esta hora;
  6. se algum número de protocolo é informado;
  7. o tempo total até desligar.

Depois, cole aqui as anotações. As respostas viram a resposta desta rodada no transcript e
substituem a hipótese da etapa 5 pelo que for observado.

**Andrei:**

crie anotações fictícias, não vou ligar

---

## Rodada 16 — Sem ligação: instrumento, responsável e prazo de cada pendência

**Claude:**

Não vou criar anotações de uma ligação que não aconteceu: elas entrariam no blueprint como
observação, e seria exatamente o erro L2 que as duas auditorias mandaram corrigir. A decisão da
rodada 14 volta, portanto, para a opção (b): a etapa 5 fica como decidido na rodada 5 (caixa única,
três saídas como hipótese) e as pendências saem com instrumento, responsável e prazo.

Proposta:

| Pendência | Instrumento | Responsável | Prazo |
|---|---|---|---|
| P1 (árvore da URA) e P6 (o 0800 recebe requerimento?) | Ligação de teste com o roteiro da rodada 15, sem dados pessoais | Andrei | Antes de começar o exercício 4.1 (TO-BE) |
| P2 (vínculo dos atendentes), P3 (sistemas e poderes), P4 (volume e motivos) | Pedido de acesso à informação à Caixa, pelo Fala.BR | Andrei | Protocolar até 11/12/2026; resposta em 20 dias, prorrogáveis por 10 (Lei 12.527/2011, art. 11) |
| P5 (unidade que julga o recurso) e P8 (notificação do requerente presencial) | Pedido de acesso à informação ao MTE, pelo Fala.BR | Andrei | Protocolar até 11/12/2026 |
| P7 (Decreto 13.135 e o 0800) | Fica como questão jurídica registrada, sem parecer neste exercício | — | Fora do escopo do 3.1 |

- a) Aceitar a tabela.
- b) Aceitar com outro prazo (diga qual).
- c) Deixar só o instrumento, sem responsável nem prazo.

**Recomendação: (a).** A ligação de teste é o que mais muda o blueprint, e o TO-BE do 4.1 vai
precisar dela; os pedidos pelo Fala.BR têm prazo legal de resposta, então protocolá-los na
próxima semana deixa as respostas a tempo das próximas entregas. Sem responsável e prazo (c), a
pendência não é verificável.

**Andrei:**

a

---

## Rodada 17 — Backstage e suporte do pagamento (etapa 8) e a linha de interação interna

**Claude:**

Última decisão de camada. Na etapa 8, três coisas acontecem sem o cidadão ver: o MTE processa e
emite os Documentos de Seguro-Desemprego (DSD) em lotes semanais e os entrega à Caixa (Res. 957,
art. 65); a Caixa credita e devolve ao MTE os arquivos de pagos e não pagos (art. 65, §4º; TR,
item 5.3.21); a parcela não sacada em 67 dias volta ao FAT (art. 21). Onde cada uma fica?

- a) **Backstage:** emissão dos DSD pelo MTE e crédito e retorno de arquivos pela Caixa, porque são
  atos dos prestadores. **Suporte**, abaixo da linha de interação interna: FAT, Contrato 07/2026 e
  sistemas de pagamento. A devolução ao FAT entra como regra no suporte e reforça o FP10 (parcela
  não sacada no prazo).
- b) Tudo no suporte, porque nada disso tem contato com o cidadão.
- c) Omitir o DSD, por ser detalhe técnico.

**Recomendação: (a).** É o mesmo critério usado nas outras etapas: o backstage guarda o que o
prestador faz, e o suporte guarda o que sustenta o prestador (fundo, contrato, sistema). Pôr tudo
no suporte (b) deixaria a etapa 8 sem backstage, e omitir o DSD (c) desfaz a correção C3 da
auditoria v2.

**Andrei:**

a

---

## Fechamento da sessão

**Claude:**

Todas as ramificações do blueprint estão resolvidas. Resumo:

### Decisões tomadas

1. Recorte: jornada inteira em oito etapas, com o 0800 destacado e as etapas 5 e 6 em mais detalhe
   (rodada 1).
2. Persona: trabalhador formal com baixa autonomia digital (rodada 2).
3. Etapas: (1) dispensa e recebimento do Requerimento; (2) busca de informação; (3) solicitação
   presencial no SINE ou na SRT; (4) espera do resultado; (5) ligação ao 0800 e URA; (6) atendente
   da Caixa; (7) correção com o empregador e/ou recurso; (8) recebimento das parcelas. Dois gatilhos
   de entrada no 0800: pendência (da etapa 4) e problema com a parcela (da etapa 8) (rodada 3).
4. Etapa 4: frontstage vazio ("o serviço não procura o cidadão"); FP4 como hipótese; nova pendência
   P8 (rodada 4).
5. Etapa 5: URA como caixa única, "árvore não verificada (P1)", com três saídas como hipótese
   (rodada 5).
6. Etapa 6: bifurcação pagamento (Caixa, segue para a etapa 8) × impedimento de habilitação (MTE,
   segue para a etapa 7); FP7 como hipótese para o 0800 (rodada 6).
7. Empregador no frontstage das etapas 1 e 7; Empregador Web no backstage; eSocial, CNIS e Dataprev
   no suporte (rodada 7).
8. Julgador do recurso: "MTE — unidade julgadora a confirmar (P5)"; SPT e DGB no suporte
   (rodada 8).
9. Onze fail points com os IDs do v3; hipóteses marcadas; nota sobre o FP11 (rodada 9).
10. Setas "gera ligação ao 0800 (hipótese)" a partir de FP2, FP3, FP4, FP8, FP9 e FP10 (rodada 10).
11. FP4 com gravidade crítica e confiança média para a persona (rodada 11).
12. Etapa 8: ordem de pagamento do TR, com o caminho provável da persona (Poupança Social Digital e
    CAIXA Tem; sem o aplicativo, lotérica, agência ou CAIXA Aqui); FP10 ancorado aí (rodada 12).
13. Parte D: dois diagramas, fluxo da jornada e blueprint em camadas (rodada 13).
14. Sem ligação de teste: a opção (a) da rodada 14 foi escolhida, mas a ligação não foi feita; as
    pendências saem com instrumento, responsável e prazo (rodadas 14 a 16).
15. Etapa 8: emissão dos DSD e retorno de arquivos no backstage; FAT, Contrato 07/2026 e sistemas
    de pagamento no suporte (rodada 17).

### Premissas assumidas sem verificação

- A persona não acessa a conta gov.br e pede presencialmente.
- O pagamento é um gatilho frequente de ligação ao 0800 (inferido da página da Caixa e do TR, sem
  dado de motivos de ligação).
- A URA tem as três saídas genéricas (encerrar, transbordar, desistir).
- O atendente consulta os sistemas de pagamento da Caixa.
- A persona recebe por Poupança Social Digital.

### Pendências

| Pendência | Instrumento | Responsável | Prazo |
|---|---|---|---|
| P1, P6 | Ligação de teste com o roteiro da rodada 15 | Andrei | Antes do exercício 4.1 |
| P2, P3, P4 | Pedido de acesso à informação à Caixa (Fala.BR) | Andrei | Protocolar até 11/12/2026 |
| P5, P8 | Pedido de acesso à informação ao MTE (Fala.BR) | Andrei | Protocolar até 11/12/2026 |
| P7 | Questão jurídica registrada, sem parecer | — | Fora do escopo do 3.1 |

### Riscos principais

- O frontstage da etapa 5, que é o objeto nominal do exercício (a URA), fica inteiro em hipótese
  enquanto P1 não for validada.
- A gravidade crítica do FP4 depende de como o requerente presencial é notificado (P8).
- O 0800 também atende PIS, FGTS e cartão social; sem os motivos de ligação (P4), a tese de que as
  falhas do seguro-desemprego geram as ligações pode estar superdimensionada.
- A página antiga da Caixa (FP9) pode continuar orientando o cidadão a procurar agência para
  requerer.

As decisões serão aplicadas em `C_blueprint_asis.md` e `D_diagrama_asis.md`.
