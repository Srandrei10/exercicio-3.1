# A — Meta-prompt (exercício 3.1)

> Enviado ao assistente 1 (ChatGPT, OpenAI) para que ele elaborasse o prompt da pesquisa
> profunda (deep research) da Parte B. Anexos enviados junto: `C_mapa_atores.md` e
> `B_relatorio_assistente_v3.md`, ambos do exercício 2.1.

## Meta-prompt

Preciso que você **elabore um prompt** para uma pesquisa profunda que vou rodar em seguida aqui
mesmo, no modo de pesquisa profunda. Não faça a pesquisa agora: quero só o prompt, o mais
completo possível.

**Quem sou e o que já fiz.** Sou servidor público federal e aluno de mestrado no IDP, na
disciplina Governo Digital e Transformação de Serviços Públicos no Brasil. No exercício anterior
mapeei os atores do serviço abaixo; anexo o mapa de atores (20 atores, com matriz poder ×
interesse) e o relatório final daquela pesquisa. Agora preciso retratar **como o serviço opera
hoje**, num **Service Blueprint AS-IS** no modelo de G. Lynn Shostack (1984): cinco camadas
(evidências físicas, ações do cidadão, frontstage, backstage e processos de suporte) separadas
pelas linhas de interação, de visibilidade e de interação interna, com os fail points marcados.
É diagnóstico, não redesenho: o retrato tem de ser fiel, com as falhas à mostra.

**O serviço (escopo fechado).** Atendimento do Seguro-Desemprego do **trabalhador formal
dispensado sem justa causa** no canal telefônico **Atendimento CAIXA ao Cidadão, 0800 726 0207**
(URA com transbordo para atendente), operado pela **Caixa Econômica Federal**, que é o agente
pagador. O benefício é gerido pelo **Ministério do Trabalho e Emprego (MTE)** e custeado pelo
**FAT**, com normas do **CODEFAT**. A jornada começa na **dispensa** (o empregador emite o
requerimento no Empregador Web) e termina no **crédito da última parcela** ou na **decisão do
recurso administrativo**. O foco é o que acontece antes, durante e depois da ligação ao 0800.
Doméstico, resgatado, pescador e bolsa de qualificação ficam fora.

**O problema.** Minha hipótese, sustentada pelo Acórdão TCU nº 1.621/2026-Plenário, é de
**demanda por falha**: o cidadão liga para quem paga (Caixa), mas quem decide habilitação,
bloqueio e recurso é o MTE; a dupla digitação entre Empregador Web e eSocial gera bloqueios; e a
notificação é exclusivamente digital (art. 8º da Res. CODEFAT nº 957/2022). O blueprint precisa
mostrar **onde a falha nasce nos bastidores e onde ela aparece para o cidadão**.

**O que o prompt deve pedir, organizado para virar blueprint:**

1. **Etapas na ótica do cidadão**, começando antes do contato com o governo (quando ele recebe o
   requerimento do empregador e descobre o prazo), com a ordem e o gatilho de cada etapa. Pelo
   menos 8 etapas candidatas, incluindo as tentativas fracassadas e os retornos.
2. Para **cada etapa**: as **evidências físicas** (documentos, telas, mensagens, gravações da
   URA, comprovantes, cartão), as **ações do cidadão**, o que acontece no **frontstage** (URA,
   atendente, aplicativo, posto), o que acontece no **backstage** (quem faz o quê fora da vista:
   retaguarda da Caixa, área gestora do MTE, Dataprev, regras automáticas de bloqueio) e os
   **processos de suporte** (sistemas, bases de dados, contratos, normas), com os pontos de
   passagem entre organizações.
3. **Linha de visibilidade**: o que o cidadão vê e ouve e o que não vê. Em especial, o que a
   URA informa e o que não informa (por exemplo, o motivo do bloqueio) e se o 0800 só informa ou
   também recebe requerimento (o FAQ da Caixa lista o 0800 entre os canais de requerimento).
4. **Normativos de cada etapa**, com ato, artigo e link: Lei nº 7.998/1990, Res. CODEFAT nº
   957/2022 e alterações, Lei nº 13.460/2017 (direitos do usuário), Lei nº 14.129/2021 (governo
   digital), LGPD e o contrato do MTE com a Caixa para operacionalizar o pagamento. Verificar se
   o Decreto nº 11.034/2022 (SAC) se aplica ao 0800 da Caixa, sem presumir.
5. **Fail points conhecidos**: onde o cidadão espera, repete informação, é encaminhado, desiste
   ou não entende; com evidência (TCU, CGU, ouvidorias, Fala.BR, notícias de instabilidade de
   sistemas). Classificar por gravidade.
6. **Tempos e volumes**: horário do 0800, tempo de espera, prazos legais entre etapas (7 a 120
   dias, 30 dias para a 1ª parcela, prazo de recurso), quantidade de requerimentos e de
   ligações, quando houver fonte.

**Formato de saída que o prompt deve exigir:** (a) lista ordenada de etapas; (b) tabela etapa ×
camada com as cinco camadas; (c) tabela de fail points (etapa, descrição, evidência, gravidade);
(d) normativos por etapa; (e) lacunas marcadas como "NÃO VERIFICADO"; (f) de 10 a 15 perguntas
para a sessão de entrevista (`grill-me`) em que vou decidir o blueprint.

**Regras de evidência:** fontes primárias e oficiais (planalto.gov.br, DOU, gov.br/trabalho-e-
emprego, caixa.gov.br, portal do FAT, TCU, CGU); link completo e data de acesso em toda
afirmação; separar fato documentado de inferência; escrever "NÃO VERIFICADO" quando não houver
fonte, em vez de completar; não identificar servidores ou empregados pelo nome; conferir, e não
copiar, o que vem dos anexos.

**Pendências herdadas do exercício anterior, que a pesquisa deve tentar fechar:** árvore atual da
URA do 0800 (P1); vínculo do atendente do 0800, próprio ou terceirizado (P2); integração entre
Caixa e MTE/Dataprev, isto é, o que a URA e o atendente conseguem consultar (P3); volume e motivo
das ligações sobre seguro-desemprego (P4); unidades atuais do MTE que gerem o programa e julgam
recursos (P5).

Me devolva somente o prompt pronto para colar na pesquisa profunda.

---

## Prompt gerado a partir do meta-prompt

> Resposta do ChatGPT ao meta-prompt acima, colada sem edição. Foi este o prompt executado na
> pesquisa profunda para produzir `B_relatorio_assistente_v1.md`.

````markdown
# PROMPT — PESQUISA PROFUNDA
## Service Blueprint AS-IS do atendimento telefônico do Seguro-Desemprego (trabalhador formal) — CAIXA 0800 726 0207

### 1. PAPEL E OBJETIVO DA PESQUISA

Atue como pesquisador sênior especializado em Governo Digital, Transformação de Serviços Públicos, desenho de serviços (*Service Design*), políticas públicas de trabalho e emprego, administração pública federal e avaliação de serviços públicos.

Realize uma pesquisa documental aprofundada para produzir um diagnóstico fiel do funcionamento atual do serviço de atendimento telefônico do Seguro-Desemprego destinado ao trabalhador formal dispensado sem justa causa, prestado pelo canal **Atendimento CAIXA ao Cidadão — 0800 726 0207**, operado pela Caixa Econômica Federal.

O produto central da pesquisa será a base documental para construção de um **Service Blueprint AS-IS**, conforme o modelo de G. Lynn Shostack (1984).

A pesquisa deve retratar o serviço como ele efetivamente funciona, e não como deveria funcionar segundo os normativos ou os modelos institucionais. É indispensável identificar as diferenças entre o procedimento formalmente previsto e a experiência concreta do cidadão.

**Não proponha soluções, melhorias, redesenhos ou recomendações de transformação nesta etapa.** O objetivo é diagnóstico. As falhas, os conflitos de competência, as rupturas de informação, os tempos de espera e as dificuldades enfrentadas pelo cidadão devem aparecer explicitamente no retrato.

### 2. CONTEXTO ACADÊMICO E ANEXOS

O trabalho integra a disciplina Governo Digital e Transformação de Serviços Públicos no Brasil, do mestrado no Instituto Brasileiro de Ensino, Desenvolvimento e Pesquisa (IDP).

Foram anexados dois documentos produzidos no exercício anterior:

- `C_mapa_atores.md`: mapeamento de 20 atores envolvidos no serviço, incluindo matriz poder × interesse.
- `B_relatorio_assistente_v3.md`: relatório da pesquisa anterior.

Utilize esses documentos como referências iniciais para orientar a investigação, identificar atores, relações institucionais, hipóteses e pendências.

Entretanto:

1. Não considere automaticamente verdadeiras as informações dos anexos.
2. Confira as afirmações relevantes em fontes primárias e oficiais.
3. Identifique informações desatualizadas, incompletas ou contraditórias.
4. Preserve os atores relevantes identificados no exercício anterior, acrescentando ou retirando atores somente quando houver justificativa documental.
5. Procure resolver expressamente as pendências herdadas do exercício anterior, descritas na seção 10 deste prompt.

### 3. DELIMITAÇÃO DO SERVIÇO

O escopo é fechado e deve ser rigorosamente respeitado.

**Serviço analisado:** atendimento telefônico do Seguro-Desemprego para trabalhador formal dispensado sem justa causa.

**Canal:** Atendimento CAIXA ao Cidadão — 0800 726 0207, incluindo URA e eventual transbordo para atendente humano.

**Organização que opera o canal:** Caixa Econômica Federal.

**Agente pagador:** Caixa Econômica Federal.

**Órgão gestor do benefício:** Ministério do Trabalho e Emprego (MTE).

**Fonte de custeio:** Fundo de Amparo ao Trabalhador (FAT).

**Instância normativa:** Conselho Deliberativo do Fundo de Amparo ao Trabalhador (CODEFAT).

**Participação tecnológica:** investigar o papel efetivo da Dataprev nos sistemas, integrações, processamento e disponibilização de informações.

A jornada começa na dispensa do trabalhador, incluindo a emissão do requerimento pelo empregador no Empregador Web, e termina com um dos seguintes eventos:

- crédito da última parcela do benefício; ou
- decisão do recurso administrativo, quando houver controvérsia sobre habilitação, bloqueio, suspensão ou cancelamento.

O atendimento telefônico deve ser analisado dentro dessa jornada mais ampla, considerando o que acontece antes, durante e depois da ligação.

**Excluir expressamente:**

- Seguro-Desemprego do empregado doméstico;
- Seguro-Desemprego do trabalhador resgatado;
- Seguro-Desemprego do pescador artesanal;
- Bolsa de Qualificação Profissional;
- outras modalidades que não correspondam ao trabalhador formal dispensado sem justa causa.

Não misture procedimentos específicos dessas modalidades com o fluxo principal. Caso alguma regra seja compartilhada, identifique-a expressamente como regra geral.

### 4. REFERENCIAL METODOLÓGICO: SERVICE BLUEPRINT DE SHOSTACK

Utilize como referência o modelo de Service Blueprint proposto por G. Lynn Shostack (1984), especialmente a representação das interações entre usuário, atendimento visível, operações internas e infraestrutura de suporte.

O blueprint deverá conter cinco camadas:

1. **Evidências físicas (*Physical Evidence*):** tudo aquilo que o cidadão recebe, vê, utiliza, ouve ou pode guardar como evidência da prestação do serviço.
2. **Ações do cidadão (*Customer Actions*):** comportamentos, decisões, tentativas, consultas, deslocamentos, ligações, fornecimento de informações e acompanhamento do benefício.
3. **Frontstage (*Visible Contact Employee Actions*):** atividades visíveis ao cidadão, realizadas pela URA, atendentes humanos, aplicativos, canais digitais ou atendimento presencial.
4. **Backstage (*Invisible Contact Employee Actions*):** atividades operacionais que ocorrem fora da visão do cidadão, incluindo processamento, análise, validação, consultas internas e decisões administrativas.
5. **Processos de suporte (*Support Processes*):** sistemas, bases de dados, integrações tecnológicas, contratos, estruturas organizacionais, normas e demais recursos que sustentam a operação.

Representar claramente três linhas divisórias:

- **Linha de interação:** separa as ações do cidadão das ações do prestador de serviço.
- **Linha de visibilidade:** separa as atividades visíveis ao cidadão das atividades internas.
- **Linha de interação interna:** separa as atividades de frontstage e backstage dos processos de suporte.

Não confundir as linhas. Explicar a função de cada uma na representação.

Os *fail points* devem ser identificados em qualquer camada, sempre que houver evidência de ruptura, erro, espera, retrabalho, informação incompleta, encaminhamento indevido ou frustração da jornada.

Adote uma representação visual ou textual que permita identificar a sequência temporal, os pontos de contato e as passagens entre organizações.

### 5. HIPÓTESE CENTRAL DA PESQUISA: DEMANDA POR FALHA

Investigue criticamente a hipótese de que parte relevante da demanda direcionada ao 0800 decorre de falhas do próprio serviço, e não de uma necessidade natural de orientação do cidadão.

A hipótese inicial é que existe uma fragmentação entre a experiência do trabalhador e a arquitetura institucional do benefício:

- O cidadão liga para a Caixa, que é o agente pagador e opera o atendimento telefônico.
- Entretanto, a gestão do benefício, as regras de habilitação e as decisões administrativas estão vinculadas ao MTE.
- A análise de requerimentos, os bloqueios e os recursos podem envolver diferentes sistemas e unidades organizacionais.
- A relação entre Empregador Web e eSocial pode produzir inconsistências de dados, duplicidade de informações ou bloqueios.
- A comunicação de notificações pode ocorrer exclusivamente por meios digitais, conforme interpretação do art. 8º da Resolução CODEFAT nº 957/2022, hipótese que precisa ser verificada com precisão.
- O cidadão pode não compreender por que seu benefício está bloqueado, suspenso ou pendente, nem identificar claramente qual órgão tem competência para resolver o problema.

A pesquisa deverá verificar cada componente dessa hipótese.

**Não trate a hipótese como conclusão antecipada.** Confirme, qualifique ou refute cada afirmação com evidências.

O objetivo é demonstrar, quando comprovado, onde a falha se origina nos bastidores, por qual mecanismo chega ao cidadão e como pode provocar uma nova ligação, repetição de informações, deslocamento, reclamação ou recurso.

### 6. RECONSTRUÇÃO DA JORNADA DO CIDADÃO

Reconstrua a jornada em ordem cronológica, começando antes do primeiro contato com o governo.

Identifique pelo menos oito etapas, preferencialmente entre dez e quinze, desde a dispensa até o encerramento da jornada.

Considere, entre outras, as seguintes etapas candidatas:

1. Dispensa sem justa causa e recebimento do requerimento do Seguro-Desemprego emitido pelo empregador.
2. Orientação inicial sobre prazo, requisitos e canais de atendimento.
3. Tentativa de requerimento do benefício por canal digital ou outro canal oficialmente disponível.
4. Consulta ao andamento e identificação de pendência, inconsistência, bloqueio ou ausência de parcela.
5. Primeira ligação ao 0800 726 0207.
6. Navegação pela URA, seleção de opções e eventual tentativa frustrada de resolução automatizada.
7. Transbordo para atendente humano, quando disponível.
8. Consulta do atendente aos sistemas e informações acessíveis à Caixa.
9. Orientação, encaminhamento ou impossibilidade de resolução no primeiro contato.
10. Nova tentativa de ligação ou busca por atendimento em outro canal.
11. Eventual deslocamento a unidade de atendimento ou posto do MTE, quando aplicável.
12. Regularização de pendências e reprocessamento do requerimento.
13. Recebimento de notificações e acompanhamento da habilitação.
14. Interposição e acompanhamento de recurso administrativo, quando necessário.
15. Recebimento das parcelas até o crédito da última ou encerramento por decisão administrativa.

A lista é uma referência, não uma sequência obrigatória. Investigue a jornada real e reorganize, elimine ou acrescente etapas conforme as evidências.

Para cada etapa, identifique:

- posição na jornada;
- evento que desencadeia a etapa;
- objetivo do cidadão;
- ação efetivamente realizada;
- resultado esperado;
- resultado efetivamente observado, quando documentado;
- canal utilizado;
- organização responsável;
- etapa seguinte;
- possibilidade de retorno, repetição ou abandono.

Diferencie os caminhos alternativos. Não apresente como universal uma situação que ocorre apenas em casos de bloqueio ou inconsistência.

### 7. PREENCHIMENTO DAS CINCO CAMADAS EM CADA ETAPA

Para cada etapa identificada, investigue e descreva as cinco camadas do blueprint.

**7.1. Evidências físicas**

Identifique os elementos concretos com os quais o cidadão interage ou que recebe:

- requerimento do Seguro-Desemprego;
- documentos da rescisão;
- número do requerimento;
- mensagens de confirmação;
- telas de consulta;
- notificações;
- gravações e mensagens da URA;
- protocolos de atendimento;
- comprovantes;
- extratos;
- cartão ou instrumento de recebimento;
- informações no aplicativo Carteira de Trabalho Digital;
- registros de recurso;
- comunicações de indeferimento ou bloqueio.

Indique quais evidências são digitais, físicas, sonoras ou documentais.

**7.2. Ações do cidadão**

Descreva as ações realizadas pelo trabalhador, incluindo:

- busca de informações;
- consulta a aplicativos;
- apresentação de documentos;
- digitação de dados;
- ligações;
- espera;
- repetição de informações;
- tentativas em outros canais;
- deslocamentos;
- apresentação de recursos;
- acompanhamento de resultados.

Diferencie ações obrigatórias de ações provocadas por dificuldades do serviço.

**7.3. Frontstage**

Descreva o que efetivamente acontece diante do cidadão:

- informações apresentadas pela URA;
- opções de navegação;
- autenticação;
- mensagens automáticas;
- transferência para atendente;
- atendimento humano;
- consultas realizadas pelo atendente;
- orientações fornecidas;
- limites de atuação do atendente;
- encaminhamentos;
- atendimento digital ou presencial complementar.

Identifique especificamente o que a Caixa pode resolver diretamente e o que depende de outra organização.

**7.4. Backstage**

Reconstrua as atividades internas, mesmo quando invisíveis ao cidadão:

- recepção e processamento do requerimento;
- validações cadastrais;
- cruzamento de informações;
- análise de requisitos;
- identificação de inconsistências;
- aplicação de regras automáticas;
- bloqueio ou suspensão;
- análise administrativa;
- liberação de parcelas;
- processamento de pagamentos;
- tratamento de recursos;
- atuação das áreas gestoras do MTE;
- atividades de retaguarda da Caixa;
- processamento e disponibilização de informações pela Dataprev.

Para cada atividade, indique a organização responsável e o grau de certeza da informação.

**7.5. Processos de suporte**

Identifique os elementos que viabilizam a operação:

- Empregador Web;
- eSocial;
- sistemas de gestão do Seguro-Desemprego;
- sistemas da Caixa;
- sistemas e bases da Dataprev;
- Carteira de Trabalho Digital;
- sistemas de pagamento;
- bases cadastrais;
- mecanismos de autenticação;
- contratos administrativos;
- acordos de cooperação;
- instrumentos de governança;
- normas legais e infralegais;
- estruturas de atendimento e suporte tecnológico.

Explique as relações de dependência e as passagens de informação entre MTE, Caixa, Dataprev, empregadores e demais atores efetivamente envolvidos.

Não atribua à Dataprev, à Caixa ou ao MTE funcionalidades específicas sem comprovação documental.

### 8. LINHA DE VISIBILIDADE E EXPERIÊNCIA DO CIDADÃO

Esta dimensão é especialmente importante.

Investigue o que o trabalhador efetivamente consegue perceber durante o atendimento telefônico e o que permanece oculto.

Responder, no mínimo, às seguintes questões:

1. O que a URA informa ao cidadão sobre o Seguro-Desemprego?
2. Quais opções de navegação estão disponíveis?
3. A URA identifica o motivo específico de um bloqueio?
4. A URA informa se o benefício está em análise, habilitado, suspenso ou indeferido?
5. A URA fornece protocolo?
6. A URA permite chegar a um atendente humano?
7. Em quais situações ocorre o transbordo?
8. O atendente humano consegue consultar o requerimento individual?
9. Quais informações o atendente consegue visualizar?
10. O atendente consegue identificar a causa de um bloqueio?
11. Consegue corrigir ou apenas orientar?
12. Consegue abrir uma solicitação interna?
13. Consegue encaminhar o cidadão ao MTE ou a outro canal?
14. O cidadão recebe explicação clara sobre quem tem competência para resolver seu problema?
15. O 0800 é efetivamente um canal de requerimento do benefício ou apenas de consulta e orientação?

A última questão merece atenção especial: há referência a FAQ da Caixa que lista o 0800 entre os canais de requerimento. Investigue se essa informação corresponde à operação atual e o que significa concretamente realizar um requerimento pelo telefone.

Diferencie:

- canal de informação;
- canal de consulta;
- canal de requerimento;
- canal de reclamação;
- canal de resolução;
- canal de recurso administrativo.

Não presuma que essas funções sejam equivalentes.

Quando não houver documentação pública suficiente sobre a árvore da URA, os sistemas consultados pelo atendente ou os procedimentos internos, registre expressamente a limitação.

### 9. NORMATIVOS E FUNDAMENTAÇÃO JURÍDICA

Levante os normativos aplicáveis a cada etapa da jornada.

A pesquisa deverá contemplar, no mínimo:

**9.1. Seguro-Desemprego**

- Lei nº 7.998/1990, com alterações posteriores.
- Resolução CODEFAT nº 957/2022, incluindo alterações e disposições específicas sobre requerimento, habilitação, notificação, suspensão, cancelamento e recurso.
- Demais resoluções do CODEFAT que alterem ou complementem a disciplina do benefício.

**9.2. Direitos dos usuários de serviços públicos**

- Lei nº 13.460/2017.
- Decreto nº 9.094/2017, quando aplicável.
- Carta de Serviços ao Usuário e demais instrumentos pertinentes.

**9.3. Governo Digital**

- Lei nº 14.129/2021.
- Regulamentos e instrumentos relacionados à digitalização, interoperabilidade, simplificação e prestação de serviços digitais.

**9.4. Proteção de dados**

- Lei nº 13.709/2018 (LGPD).
- Regras específicas sobre tratamento e compartilhamento de dados entre órgãos públicos e entidades executoras.
- Identificação das responsabilidades de controlador e operador, quando documentalmente possível.

**9.5. Relação MTE–Caixa**

Localize o contrato, convênio, acordo ou instrumento vigente entre o MTE e a Caixa para operacionalização do pagamento do Seguro-Desemprego.

Identifique:

- número e objeto do instrumento;
- vigência;
- atribuições da Caixa;
- atribuições do MTE;
- obrigações relativas ao atendimento;
- obrigações relativas ao pagamento;
- tratamento de reclamações e inconsistências;
- responsabilidades por sistemas e informações;
- mecanismos de fiscalização e acompanhamento.

Se houver instrumentos sucessivos, identifique qual estava vigente na data da pesquisa.

**9.6. Decreto nº 11.034/2022 — Serviço de Atendimento ao Consumidor (SAC)**

Investigue se o Decreto nº 11.034/2022 se aplica ao atendimento do 0800 726 0207 quando utilizado para tratar de Seguro-Desemprego.

Não presuma sua aplicação ou inaplicabilidade pelo simples fato de a Caixa ser instituição financeira.

Analise:

- âmbito subjetivo e material do decreto;
- natureza do serviço prestado;
- condição da Caixa como agente pagador;
- eventual enquadramento do atendimento como SAC;
- existência de regulamentação específica;
- consequências práticas para tempo de espera, acessibilidade, protocolo, transferência, resolução e registro de reclamações.

Apresente conclusão fundamentada e ressalvas, caso haja controvérsia jurídica.

**Exigência para todos os normativos:** informar número, data, dispositivo aplicável, conteúdo relevante, etapa da jornada a que se relaciona e link oficial completo.

Não basta listar leis. Relacione cada dispositivo à operação concreta do serviço.

### 10. PENDÊNCIAS DO EXERCÍCIO ANTERIOR — INVESTIGAÇÃO OBRIGATÓRIA

A pesquisa anterior identificou cinco questões ainda não resolvidas. Elas devem ser tratadas como objetivos específicos de investigação.

**P1 — Árvore atual da URA**

Reconstruir a árvore de navegação do 0800 726 0207, com as opções, mensagens e caminhos relativos ao Seguro-Desemprego.

Verificar:

- opções iniciais;
- opções específicas do benefício;
- possibilidade de falar com atendente;
- caminhos de consulta;
- mensagens de indisponibilidade;
- horários de atendimento;
- encerramento automático da ligação.

Buscar documentos oficiais, manuais, gravações institucionais, vídeos, orientações da Caixa e registros públicos.

Se não houver evidência suficiente, registrar: **NÃO VERIFICADO — árvore atual da URA não localizada em fonte pública.**

**P2 — Vínculo dos atendentes**

Investigar se os atendentes humanos do 0800 são:

- empregados próprios da Caixa;
- trabalhadores terceirizados;
- empregados de empresa contratada;
- ou uma composição de diferentes vínculos.

Buscar contratos, editais, termos de referência, documentos de fiscalização, informações de transparência e estrutura de atendimento.

Diferenciar o vínculo empregatício da responsabilidade institucional pela prestação do serviço.

**P3 — Integração Caixa–MTE–Dataprev**

Investigar a arquitetura de integração e, principalmente, o que o atendente do 0800 consegue efetivamente consultar.

Identificar:

- sistemas utilizados;
- dados disponíveis;
- interfaces de consulta;
- frequência de atualização;
- eventuais limitações;
- compartilhamento de dados;
- responsabilidades pela manutenção e qualidade das informações.

Distinguir claramente integração tecnológica comprovada de mera cooperação institucional.

**P4 — Volume e motivos das ligações**

Buscar dados de:

- quantidade de ligações recebidas;
- quantidade de ligações atendidas;
- ligações abandonadas;
- tempo médio de espera;
- duração média;
- taxa de resolução no primeiro contato;
- motivos de contato relacionados ao Seguro-Desemprego;
- sazonalidade;
- reclamações relativas ao canal.

Buscar informações da Caixa, MTE, TCU, CGU, Fala.BR, painéis públicos, relatórios de gestão e documentos de contratação.

Se não houver dados específicos do Seguro-Desemprego, não utilizar o volume total do 0800 como se fosse volume de ligações sobre o benefício.

**P5 — Unidades atuais do MTE responsáveis pela gestão e pelos recursos**

Identificar a estrutura organizacional atual do MTE responsável por:

- gestão da política de Seguro-Desemprego;
- administração das regras de habilitação;
- monitoramento dos requerimentos;
- tratamento de inconsistências;
- análise de bloqueios;
- julgamento de recursos administrativos;
- supervisão da operação e dos agentes executores.

Verificar a estrutura vigente, as competências regimentais e os eventuais processos de descentralização ou alteração organizacional.

Diferenciar a unidade que executa atividades operacionais daquela que possui competência decisória formal.

### 11. FAIL POINTS — PONTOS DE FALHA DO SERVIÇO

Identifique os pontos em que a jornada pode falhar ou produzir esforço adicional para o cidadão.

Considere, entre outros:

- dificuldade para compreender os requisitos;
- dificuldade para localizar o requerimento;
- inconsistências entre Empregador Web e eSocial;
- demora no processamento;
- bloqueios automáticos;
- ausência de justificativa compreensível;
- notificações exclusivamente digitais;
- falta de acesso à informação;
- URA que não oferece caminho adequado;
- impossibilidade de falar com atendente;
- tempo excessivo de espera;
- atendente sem acesso à informação necessária;
- transferência entre organizações;
- orientações contraditórias;
- necessidade de repetir informações;
- deslocamentos desnecessários;
- falta de clareza sobre o órgão responsável;
- dificuldade de interpor ou acompanhar recurso;
- demora na liberação de parcelas;
- indisponibilidade de sistemas.

Para cada *fail point*, apresentar:

1. etapa da jornada;
2. descrição objetiva da falha;
3. camada do blueprint em que se origina;
4. manifestação percebida pelo cidadão;
5. organização ou sistema envolvido;
6. evidência documental;
7. classificação de gravidade;
8. grau de confiança da constatação.

Adote a seguinte escala de gravidade:

- **Crítica:** impede o acesso ao benefício, pode provocar perda de direito ou comprometer a subsistência do trabalhador.
- **Alta:** impede ou atrasa significativamente a resolução, exige repetição de procedimentos ou gera risco relevante de prejuízo.
- **Média:** produz retrabalho, espera, encaminhamentos ou dificuldade de compreensão, mas existe alternativa de resolução.
- **Baixa:** gera inconveniência ou esforço adicional limitado, sem comprometimento relevante da jornada.

Diferencie falhas estruturais, falhas operacionais, falhas tecnológicas, falhas de comunicação e falhas de coordenação interorganizacional.

### 12. TEMPOS, PRAZOS E VOLUMES

Investigue os tempos associados à jornada.

**12.1. Prazos legais e administrativos**

Verificar, com base nos normativos vigentes:

- prazo mínimo e máximo para requerer o benefício;
- prazo de processamento e habilitação;
- prazo para pagamento da primeira parcela;
- periodicidade das parcelas;
- prazo para apresentação de recurso;
- prazo para análise e decisão do recurso;
- prazos para regularização de pendências;
- prazos de notificação.

A referência inicial de 7 a 120 dias para requerimento e de 30 dias para a primeira parcela deverá ser conferida, contextualizada e corrigida se necessário.

Não confundir prazo legal, prazo administrativo, prazo operacional e prazo efetivamente observado.

**12.2. Atendimento telefônico**

Investigar:

- horário de funcionamento do 0800;
- dias de atendimento;
- tempo médio de espera;
- tempo médio de atendimento;
- taxa de abandono;
- disponibilidade de atendentes;
- tempo de transferência;
- eventuais indisponibilidades.

**12.3. Volumes**

Buscar:

- quantidade anual de requerimentos de Seguro-Desemprego;
- quantidade de beneficiários;
- quantidade de parcelas pagas;
- valores pagos;
- quantidade de ligações relacionadas ao benefício;
- reclamações e manifestações sobre o atendimento.

Sempre informar período, unidade de medida, fonte e metodologia de apuração.

Não misturar números nacionais de requerimentos com números de ligações do 0800.

### 13. FONTES E REGRAS DE EVIDÊNCIA

Priorize fontes primárias, oficiais e atualizadas.

**Fontes prioritárias:**

1. Portal da Legislação — Planalto: https://www.planalto.gov.br/
2. Diário Oficial da União: https://www.in.gov.br/
3. Ministério do Trabalho e Emprego: https://www.gov.br/trabalho-e-emprego/
4. Caixa Econômica Federal: https://www.caixa.gov.br/
5. Portal do FAT: https://portalfat.mte.gov.br/
6. Conselho Deliberativo do FAT e suas resoluções.
7. Tribunal de Contas da União: https://portal.tcu.gov.br/
8. Controladoria-Geral da União: https://www.gov.br/cgu/
9. Portal da Transparência: https://portaldatransparencia.gov.br/
10. Fala.BR: https://falabr.cgu.gov.br/
11. Dataprev: https://www.dataprev.gov.br/

Utilize também relatórios oficiais de gestão, auditorias, contratos, editais, termos de referência, documentos de fiscalização e manifestações de ouvidoria.

Fontes jornalísticas podem ser utilizadas como evidência complementar de instabilidades e problemas operacionais, mas não substituem a documentação oficial.

**Regras obrigatórias:**

- Apresente link completo para cada fonte utilizada.
- Informe a data de publicação ou atualização, quando disponível.
- Informe a data de acesso.
- Associe a fonte à afirmação que ela sustenta.
- Não utilize referências genéricas à página inicial de um órgão quando houver documento específico disponível.
- Não invente números, prazos, procedimentos, contratos, sistemas ou competências.
- Não atribua declarações a instituições sem fonte identificável.
- Não identifique servidores ou empregados pelo nome.
- Não trate documentos antigos como descrição automática da operação atual.
- Indique expressamente quando uma fonte não permite confirmar a situação vigente.

**Classifique as afirmações em três categorias:**

- **FATO DOCUMENTADO:** informação diretamente sustentada por fonte oficial ou evidência documental identificável.
- **INFERÊNCIA:** conclusão analítica derivada de fatos documentados, com explicação do raciocínio.
- **NÃO VERIFICADO:** informação sem evidência suficiente para confirmação.

A expressão **NÃO VERIFICADO** deve aparecer explicitamente sempre que a documentação disponível não permitir uma conclusão segura.

Não preencha lacunas com suposições para deixar o blueprint visualmente completo.

### 14. FORMATO OBRIGATÓRIO DO RELATÓRIO FINAL

Organize o relatório nas seguintes seções:

**PARTE I — Síntese executiva**

Apresente:

- descrição do serviço;
- delimitação do escopo;
- principais organizações envolvidas;
- resumo da jornada;
- principais achados;
- principais pontos de falha;
- limitações documentais.

**PARTE II — Arquitetura institucional e atores**

Apresente a estrutura de responsabilidades entre MTE, Caixa, Dataprev, FAT, CODEFAT, empregadores e demais atores relevantes.

Utilize o mapa de atores do exercício anterior como referência, mas atualize-o criticamente.

Identifique quem formula, regulamenta, financia, executa, processa, atende, paga, fiscaliza e decide.

**PARTE III — Jornada cronológica do cidadão**

Apresente a lista ordenada das etapas, com gatilhos, ações, canais, resultados e possibilidades de retorno.

**PARTE IV — Service Blueprint AS-IS**

Apresente uma tabela central com as seguintes colunas:

| Etapa | Evidências físicas | Ações do cidadão | Frontstage | Backstage | Processos de suporte |
|---|---|---|---|---|---|

A tabela deve contemplar todas as etapas identificadas.

As cinco camadas devem conter informações concretas e específicas. Evite descrições genéricas como "o sistema processa a informação".

Identifique expressamente as organizações envolvidas em cada atividade.

Marque os pontos de passagem entre organizações e as linhas de interação, visibilidade e interação interna.

Utilize marcadores para identificar *fail points* e indique o código correspondente na tabela específica de falhas.

**PARTE V — Fail points**

Apresente tabela própria:

| ID | Etapa | Camada | Descrição da falha | Manifestação para o cidadão | Evidência | Gravidade | Confiança |
|---|---|---|---|---|---|---|---|

Diferencie falhas documentadas de hipóteses ainda não confirmadas.

**PARTE VI — Matriz normativa por etapa**

Apresente:

| Etapa | Norma | Dispositivo | Obrigação ou regra | Organização responsável | Link oficial |
|---|---|---|---|---|---|

Inclua os normativos legais, infralegais e contratuais pertinentes.

**PARTE VII — Tempos e volumes**

Apresente tabela com indicadores, valores, período, fonte e limitações.

Diferencie prazos legais de tempos operacionais observados.

**PARTE VIII — Resolução das pendências P1 a P5**

Apresente uma tabela:

| Pendência | Resultado da investigação | Evidência encontrada | Situação |
|---|---|---|---|

Utilize as situações:

- Resolvida;
- Parcialmente resolvida;
- NÃO VERIFICADO.

**PARTE IX — Lacunas documentais**

Liste tudo o que não foi possível verificar e explique por que a informação é importante para o blueprint.

Não esconda limitações decorrentes de falta de transparência sobre procedimentos internos da Caixa, do MTE ou da Dataprev.

**PARTE X — Perguntas para validação do blueprint**

Elabore de 10 a 15 perguntas específicas para uma sessão posterior de entrevista e validação (*grill-me*).

As perguntas devem ser formuladas para que o pesquisador possa decidir, questionar e corrigir o blueprint.

Priorize questões que:

- tenham mais de uma interpretação plausível;
- envolvam decisões sobre a sequência das etapas;
- dependam de confirmação de procedimentos internos;
- revelem possíveis divergências entre norma e operação;
- envolvam a delimitação das responsabilidades;
- esclareçam o que o atendente efetivamente consegue fazer;
- identifiquem retornos, ciclos de retrabalho e caminhos alternativos;
- permitam distinguir uma falha do sistema de uma dificuldade individual do cidadão.

Evite perguntas genéricas. Cada pergunta deve indicar o ponto específico do blueprint que precisa ser validado e, quando possível, apresentar as alternativas em disputa.

### 15. CRITÉRIOS DE QUALIDADE E RIGOR

O relatório será utilizado em trabalho acadêmico de mestrado. Portanto, observe os seguintes critérios:

1. **Fidelidade ao AS-IS:** representar o serviço como funciona hoje, não como deveria funcionar.
2. **Rastreabilidade:** cada afirmação factual relevante deve estar vinculada a uma fonte.
3. **Precisão institucional:** não confundir atribuições da Caixa, MTE e Dataprev.
4. **Precisão normativa:** não confundir obrigação legal com procedimento operacional.
5. **Perspectiva do cidadão:** priorizar a experiência concreta do trabalhador.
6. **Visibilidade das falhas:** não suavizar problemas nem transformar dificuldades em etapas normais.
7. **Distinção entre fato e inferência:** deixar claro o que está comprovado e o que é interpretação.
8. **Atualidade:** privilegiar documentos vigentes e dados recentes, indicando a data de referência.
9. **Ausência de invenções:** lacunas devem ser explicitadas, nunca preenchidas artificialmente.
10. **Coerência metodológica:** respeitar as cinco camadas e as três linhas do modelo de Shostack.
11. **Separação de caminhos:** não misturar a jornada normal com situações excepcionais sem identificá-las.
12. **Neutralidade diagnóstica:** não antecipar propostas de solução ou redesenho.

A pesquisa deverá ser suficientemente detalhada para que outro pesquisador consiga reconstruir o blueprint sem precisar inferir, por conta própria, quem executa cada atividade, em que momento, por qual sistema e com qual resultado para o cidadão.

### 16. ORIENTAÇÃO FINAL

Faça uma pesquisa profunda, abrangente e crítica. Não se limite aos primeiros resultados de busca ou às páginas institucionais de apresentação do serviço.

Investigue documentos normativos, relatórios de auditoria, contratos, instrumentos de governança, bases públicas, registros de ouvidoria e evidências de problemas operacionais.

Dê atenção especial ao Acórdão TCU nº 1.621/2026-Plenário, indicado como referência central para a hipótese de demanda por falha. Localize o inteiro teor, confirme seu objeto, escopo, data, achados e determinações. Não atribua ao acórdão conclusões que não estejam expressamente documentadas.

Se a referência não puder ser localizada ou se seu conteúdo não sustentar determinada hipótese, informe isso expressamente.

**O resultado esperado não é um texto institucional sobre o Seguro-Desemprego. É uma reconstrução analítica, cronológica, documentada e crítica da prestação do serviço, centrada na experiência do trabalhador e nas operações que a sustentam.**

O relatório deve permitir visualizar claramente:

- o que o cidadão faz;
- o que o cidadão vê e ouve;
- o que a Caixa faz;
- o que o MTE faz;
- o que a Dataprev faz;
- quais sistemas e normas sustentam essas atividades;
- onde as informações passam de uma organização para outra;
- onde surgem as falhas;
- como essas falhas chegam ao cidadão;
- por que o cidadão volta a ligar ou precisa buscar outros canais.

**Entregue o relatório completo, com tabelas, links, citações documentais e as 10 a 15 perguntas finais para a sessão de validação (*grill-me*).**
````
