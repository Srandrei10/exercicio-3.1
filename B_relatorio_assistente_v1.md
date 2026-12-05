# B — Relatório do assistente 1, versão 1 (exercício 3.1)

> **Assistente 1:** Gemini 3.8 Flash (Google), 05/12/2026.
> **Entrada:** o prompt gerado na Parte A (`A_meta_prompt.md`), na mesma conversa.
> Texto devolvido pelo Gemini, colado sem edição.

---

# Relatório de Diagnóstico AS-IS: Service Blueprint do Atendimento ao Seguro-Desemprego via Canal Telefônico 0800 da Caixa

## 1. Jornada do Cidadão (7 Etapas Estruturadas)

A jornada a seguir mapeia a trajetória do trabalhador formal dispensado sem justa causa, evidenciando o surgimento da demanda por falha direcionada ao canal telefônico da Caixa Econômica Federal:

```
[Etapa 1: Rescisão e Emissão do Requerimento]
   │ (Gatilho: Dispensa formal sem justa causa)
   ▼
[Etapa 2: Solicitação do Benefício no Canal Digital (gov.br / App)]
   │ (Gatilho: Prazo legal do 7º ao 120º dia pós-dispensa)
   ▼
[Etapa 3: Cruzamento Automático de Dados, Divergência e Bloqueio]
   │ (Gatilho: Processamento assíncrono MTE/Dataprev com batimento de bases)
   ▼
[Etapa 4: Notificação Digital Silenciosa e Percepção da Falha]
   │ (Gatilho: Atualização de status para 'Notificado'/'Bloqueado' no app ou ausência de depósito)
   ▼
[Etapa 5: Ligação para a URA do Atendimento CAIXA Cidadão (0800 726 0207)]
   │ (Gatilho: Trabalhador busca quem paga para entender por que o dinheiro não caiu)
   ▼
[Etapa 6: Transbordo Humano, Impasse Operacional e Encaminhamento por Falha]
   │ (Gatilho: URA não esclarece o bloqueio; atendente humano não acessa regras do MTE)
   ▼
[Etapa 7: Peregrinação nos Canais do MTE/Sine e Interposição de Recurso]
   │ (Gatilho: Redirecionamento para a Central 158, agendamento Sine ou recurso digital)
   ▼
[Desfecho: Crédito da Parcela Liberada OU Indeferimento / Judicialização]
```

### Detalhamento das Etapas:
1. **Etapa 1 — Rescisão Contratual e Emissão de Formulário:** O trabalhador é dispensado sem justa causa. O empregador/contador transmite os dados da dispensa ao sistema Empregador Web e entrega a Comunicação de Dispensa/Requerimento de Seguro-Desemprego impressa com código de 10 dígitos. Paralelamente, o empregador envia os eventos de desligamento (S-2299) e remunerações ao eSocial.
2. **Etapa 2 — Requerimento do Benefício nos Canais Oficiais:** Entre o 7º e o 120º dia após a rescisão, o trabalhador formaliza o requerimento pelo portal `gov.br` ou aplicativo Carteira de Trabalho Digital. O trabalhador informa dados bancários para crédito em conta.
3. **Etapa 3 — Processamento e Bloqueio Sistêmico:** A Dataprev executa regras negociais e batimento automático das informações do requerimento contra eSocial, CNIS e bases de vínculos ativos. Divergências cadastrais (ex.: inconsistência de salários, vínculo sobreposto não baixado, dupla digitação Empregador Web × eSocial) disparam bloqueio automático cautelar.
4. **Etapa 4 — Notificação Digital e Falha de Compreensão:** Nos termos do art. 8º da Resolução CODEFAT nº 957/2022, o trabalhador é notificado de forma exclusivamente digital pelo app da CTPS Digital ou portal `gov.br`. Em muitos casos, o trabalhador não acessa o app e só percebe o problema ao constatar a ausência do crédito na data prevista. Ao consultar o app, depara-se com termos técnicos herméticos (ex.: "notificação", "divergência CNIS", "reenvio de lote").
5. **Etapa 5 — Contato com o Atendimento CAIXA Cidadão (0800 726 0207):** Identificando a Caixa como operadora do pagamento, o trabalhador liga para o 0800 726 0207 buscando saber o paradeiro de sua parcela. Interage com a Unidade de Resposta Audível (URA), autentica-se com CPF/NIS e solicita a situação do benefício.
6. **Etapa 6 — Transbordo Humano e Ruptura de Visibilidade (Demanda por Falha):** A URA informa apenas a situação financeira ("não emitida", "bloqueada" ou "inexistente"). O trabalhador opta pelo transbordo para o atendimento humano. O atendente da Caixa (terceirizado) consulta o espelho de pagamentos e constata a ausência de liberação de lote pelo MTE, mas não possui acesso aos motivos de mérito nem às inconsistências do Empregador Web. Sem alçada para tratar do erro, o atendente orienta o trabalhador a buscar a Central 158 do MTE, o Sine ou o portal `gov.br`.
7. **Etapa 7 — Peregrinação e Recurso Administrativo:** O trabalhador liga para o 158 (com alta taxa de ocupação/espera) ou desloca-se a um posto presencial do Sine/Superintendência Regional do Trabalho. Quando informado da exigência documental, protocola recurso administrativo via app/portal no prazo de até 120 dias, aguardando análise de instância única pelo MTE.

---

## 2. Matriz Service Blueprint AS-IS (Modelo G. Lynn Shostack, 1984)

| Camadas e Linhas | Etapa 1: Rescisão e Requerimento pelo Empregador | Etapa 2: Solicitação do Cidadão no Canal Digital | Etapa 3: Processamento e Bloqueio Automático | Etapa 4: Notificação Digital e Percepção do Usuário | Etapa 5: Contato Telefônico URA Caixa (0800 726 0207) | Etapa 6: Transbordo Humano Caixa e Demanda por Falha | Etapa 7: Encaminhamento MTE, Recurso e Resolução |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Evidências Físicas** | TRCT assinado; Requerimento do Seguro-Desemprego impresso (via Empregador Web com código de 10 dígitos); comprovante de quitação da rescisão. | Tela de login do portal gov.br / App Carteira de Trabalho Digital; comprovante digital de envio do requerimento. | Registro digital assíncrono nos bancos de dados da União (invisível ao trabalhador). | Tela do app com alerta "Notificado" ou "Exigência"; extrato bancário sem depósito da parcela na data estimada. | Menu de voz telefônica da URA; digitação de CPF/NIS no teclado do telefone; mensagens sonoras automatizadas. | Diálogo telefônico com atendente; anotação de protocolo da ligação; orientação verbal de "procurar o MTE". | Tela de abertura de recurso no app gov.br; formulário de protocolo presencial no Sine/SRTE; comprovante de crédito bancário final ou notificação recursal. |
| **Ações do Cidadão** | Trabalhador assina documentos rescisórios; recebe guia do empregador; aguarda prazo regulamentar para dar entrada. | Acessa app CTPS Digital / gov.br entre o 7º e 120º dia; digita número do requerimento; confirma vínculos e conta para crédito. | Nenhuma (trabalhador aguarda a data de pagamento prevista). | Acessa o aplicativo após prazo ou checa saldo bancário; não compreende a mensagem de erro ou siglas do sistema. | Disca 0800 726 0207; ouve menu institucional; digita CPF/NIS; solicita consulta ao Seguro-Desemprego; pede operador humano. | Relata que a parcela não caiu; contesta o bloqueio; solicita liberação do valor; recebe orientação de transbordo negativo. | Disca 158 (MTE), agenda posto Sine ou abre recurso administrativo digital no gov.br anexando carteira e TRCT. |
| *--- LINHA DE INTERAÇÃO ---* | | | | | | | |
| **Frontstage (Linha de Frente)** | Departamento de Pessoal / Contador da empresa empregadora entrega formulário físico ao trabalhador. | Interface do portal gov.br e aplicativo móvel Carteira de Trabalho Digital (módulo Seguro-Desemprego). | Sem interface de contato direto com o usuário (processamento em batch). | Interface digital de alertas e notificações do aplicativo Carteira de Trabalho Digital. | URA do 0800 726 0207 (Atendimento CAIXA Cidadão) com sintetizador de voz e menu de navegação. | Operador terceirizado de teleatendimento da Caixa (atendimento receptivo humano). | Atendente presencial do Sine / Posto da SRTE; operador da Central telefônica 158 do MTE; tela de recurso gov.br. |
| *--- LINHA DE VISIBILIDADE ---* | | | | | | | |
| **Backstage (Bastidores)** | Contador preenche Empregador Web (dados rescisórios) e paralelamente alimenta o eSocial com eventos rescisórios. | Sistema valida pré-requisitos cadastrais básicos e gera número de protocolo do requerimento. | Batimento de regras de negócio: validação cruzada CNIS × eSocial × RAIS × Receita Federal. Detecção de divergências. | Sistema classifica requerimento como indeferido/suspenso; regra do art. 8º da Res. 957 dispara notificação no ambiente digital. | Sistema de telefonia da Caixa valida CPF/NIS na base transacional de benefícios sociais da Caixa. | Atendente Caixa acessa o terminal de consulta de pagamentos sociais; verifica ausência de lote liberado pelo MTE; não vê causa raiz. | Servidor do MTE ou atendente Sine recepciona o recurso administrativo; confere documentos rescisórios e altera o status no SDWeb. |
| *--- LINHA DE INTERAÇÃO INTERNA ---* | | | | | | | |
| **Processos de Suporte e Integrações** | Sistemas internos de folha de pagamento; Empregador Web; transmissão de eventos S-2299 e S-1200 ao eSocial. | Plataforma Gov.br (autenticação OAuth); barramento de serviços digitais do MTE. | Algoritmos de bloqueio antifraude e consistência da Dataprev; bases de dados do CNIS e eSocial. | Sistema de Notificação Eletrônica do MTE; barramento push do app CTPS Digital. | Plataforma de Telefonia/URA contratada pela Caixa; base de clientes sociais Caixa (SICAP/SICI). | Sistema de Pagamento de Benefícios Sociais da Caixa; Barramento de Lotes DSD (Res. 957/2022, art. 65). Ausência de API com MTE. | Sistema Seguro-Desemprego Web (SDWeb Central); módulo de Gestão de Recursos do MTE; contrato de prestação de serviços Caixa-FAT. |

---

## 3. Mapeamento de Fail Points (Pontos de Falha)

| Etapa | Camada Shostack | Descrição da Falha / Gargalo | Gravidade | Tipo de Evidência | Fonte Oficial / URL |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Etapa 1** | Processos de Suporte | **Dupla digitação obrigatória:** O empregador precisa enviar os dados de rescisão simultaneamente no sistema Empregador Web e no eSocial, gerando divergências cadastrais e erros de preenchimento que inviabilizam a habilitação. | **Alta** | Auditoria | TCU — [Acórdão nº 1.621/2026-Plenário](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais) |
| **Etapa 3** | Backstage | **Bloqueio automático por divergência sem conciliação:** Regras automatizadas da Dataprev suspendem ou indeferem o benefício preventivamente diante de divergência mínima entre as bases (ex.: pequenas diferenças em remunerações de rescisão ou código CBO). | **Alta** | Auditoria | TCU — [Acórdão nº 1.621/2026-Plenário](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais) |
| **Etapa 4** | Evidências Físicas / Frontstage | **Notificação exclusivamente digital e hermética:** A notificação pelo app (Res. CODEFAT nº 957/2022, art. 8º) não emite alerta claro (push/SMS) e apresenta justificativas técnicas ininteligíveis ao trabalhador de baixa autonomia digital, gerando desorientação. | **Alta** | Norma | CODEFAT — [Resolução nº 957/2022](https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm) |
| **Etapa 5** | Frontstage | **Canal pagador assimétrico (0800 da Caixa):** O trabalhador recorre ao banco pagador para reclamar de pagamento não ocorrido; a URA exige CPF/NIS e informa dados financeiros sem explicar a motivação jurídica/cadastral do bloqueio. | **Média** | Dado Oficial | Caixa Econômica Federal — [Atendimento CAIXA Cidadão](https://www.caixa.gov.br/atendimento/Paginas/default.aspx) |
| **Etapa 6** | Backstage / Frontstage | **Demanda por Falha institucionalizada:** O atendente do 0800 da Caixa não acessa a base do MTE/Dataprev e não possui competência legal para analisar ou corrigir inconsistências. Atua como mero para-choque da falha, encaminhando o cidadão para outro órgão. | **Alta** | Auditoria / Norma | TCU — [Acórdão 1.621/2026-Plenário](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais); [Res. CODEFAT 957/2022](https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm) |
| **Etapa 6** | Processos de Suporte | **Incomunicabilidade sistêmica (Caixa × MTE):** O contrato de prestação de serviços limita a Caixa à liquidação financeira de lotes semanais (DSD), inexistindo integração de dados em tempo real sobre o motivo analítico da retenção da ordem de pagamento. | **Alta** | Norma | CODEFAT — [Resolução nº 957/2022, arts. 64 a 66](https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm) |
| **Etapa 7** | Ações do Cidadão / Frontstage | **Ping-pong e peregrinação multicanal:** O trabalhador é remetido à Central 158 do MTE (com filas crônicas de espera) ou forçado ao comparecimento presencial na rede Sine sem base de conhecimento unificada, gerando respostas divergentes para situações idênticas. | **Alta** | Auditoria | TCU — [Acórdão nº 1.621/2026-Plenário](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais) |
| **Etapa 7** | Backstage | **Julgamento de recursos em instância única e represamento:** A tramitação de recursos administrativos é lenta e imprevisível, retardando por meses a subsistência de trabalhadores que tiveram o seguro suspenso por inconsistências alheias à sua vontade. | **Alta** | Auditoria / Norma | CODEFAT — [Resolução nº 957/2022, art. 28](https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm) |

---

## 4. Quadro Normativo, Análise de Aplicabilidade do SAC e Prazos

### 4.1. Dispositivos Legais Aplicáveis

| Instrumento Normativo | Artigo / Parágrafo | Transcrição de Trecho-Chave | Link Oficial |
| :--- | :--- | :--- | :--- |
| **Lei nº 7.998/1990** (Lei do Seguro-Desemprego e FAT) | Art. 15, *caput* | *"Compete aos Bancos Oficiais Federais o pagamento das despesas relativas ao Programa do Seguro-Desemprego e ao abono salarial conforme normas a serem definidas pelos gestores do FAT."* | [Planalto](https://www.planalto.gov.br/ccivil_03/leis/l7998.htm) |
| **Lei nº 8.019/1990** (Agente Pagador CEF) | Art. 2º, *caput* | *"Compete à Caixa Econômica Federal - CEF o pagamento das despesas relativas ao Programa de Seguro-Desemprego, cabendo-lhe a prestação de contas dos recursos recebidos e aplicados diretamente ao CODEFAT."* | [Planalto](https://www.planalto.gov.br/ccivil_03/leis/l8019.htm) |
| **Resolução CODEFAT nº 957/2022** (Consolidação do Seguro-Desemprego) | Art. 8º | *"As notificações referentes ao seguro-desemprego, quanto ao deferimento, indeferimento ou à necessidade de cumprimento de exigências poderão ser realizadas exclusivamente por meio digital, mediante anuência do segurado e cadastramento no portal gov.br ou no aplicativo Carteira de Trabalho digital."* | [Portal MTE / NormasLegais](https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm) |
| **Resolução CODEFAT nº 957/2022** | Art. 28, *caput* | *"Os recursos interpostos nas hipóteses dos incisos I a III do caput do art. 27 desta Resolução serão julgados em única instância pela Secretaria de Trabalho do Ministério do Trabalho e Previdência [atual Secretaria de Proteção ao Trabalhador/MTE]."* | [NormasLegais](https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm) |
| **Resolução CODEFAT nº 957/2022** | Art. 40, § 1º | *"Para a habilitação do trabalhador ao recebimento do seguro-desemprego, o empregador transmitirá os dados necessários ao requerimento do seguro-desemprego exclusivamente por meio eletrônico no portal 'empregador web', sendo obrigatório o uso de certificado digital - padrão ICP-Brasil."* | [NormasLegais](https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm) |
| **Resolução CODEFAT nº 957/2022** | Art. 66, *caput* | *"Os serviços bancários realizados para pagamento dos benefícios de que trata esta Resolução serão pagos em conformidade com o contrato firmado com o Ministério do Trabalho e Previdência."* | [NormasLegais](https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm) |
| **Lei nº 13.460/2017** (Defesa do Usuário de Serviços Públicos) | Art. 5º, incisos IV e VI | *"O usuário de serviço público tem direito à adequada prestação dos serviços, devendo os agentes públicos observar: (...) IV - atuação integrada e coordenada dos órgãos e entidades (...) VI - simplificação dos procedimentos e eliminação de formalidades e exigências cujo custo econômico ou social seja superior ao risco envolvido;"* | [Planalto](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13460.htm) |
| **Lei nº 14.129/2021** (Governo Digital) | Art. 3º, inciso III | *"São princípios e diretrizes do Governo Digital: (...) III - a interoperabilidade de sistemas e a integração de bases de dados dos órgãos e das entidades da administração pública;"* | [Planalto](https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/lei/l14129.htm) |
| **Lei nº 9.784/1999** (Processo Administrativo Federal) | Art. 50, inciso I | *"Os atos administrativos deverão ser motivados, com indicação dos fatos e dos fundamentos jurídicos, quando: I - neguem, limitem ou afetem direitos ou interesses;"* | [Planalto](https://www.planalto.gov.br/ccivil_03/leis/l9784.htm) |
| **Decreto nº 12.764/2025** (Estrutura do MTE) | Art. 25, inciso II | *"Ao Departamento de Gestão de Benefícios compete: (...) II - coordenar as ações relacionadas à habilitação, à concessão e ao pagamento de benefícios do Programa do Seguro-Desemprego;"* | [Planalto](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/decreto/d12764.htm) |

### 4.2. Análise Jurídico-Regulatória: O Decreto nº 11.034/2022 (SAC) aplica-se ao 0800 726 0207?
**Conclusão jurídica: NÃO se aplica.**
- **Fundamento Legal:** O Decreto nº 11.034, de 5 de abril de 2022, regulamenta expressamente o Código de Defesa do Consumidor (Lei nº 8.078/1990) e destina-se a prestadoras de serviços regulados pelo Poder Executivo federal (serviços bancários, telecomunicações, transporte aéreo, energia elétrica, etc.), incidente sobre relações privadas de consumo e produtos financeiros.
- **Diferenciação dos Canais da Caixa:** A Caixa Econômica Federal opera formalmente dois canais distintos:
  1. **SAC CAIXA (0800 726 0101):** Canal regulamentado pelo Decreto nº 11.034/2022 e por Resoluções do Conselho Monetário Nacional (CMN/Bacen), voltado para reclamações, cancelamentos e contestações sobre contratos bancários e produtos de consumo.
  2. **Atendimento CAIXA Cidadão (0800 726 0207):** Canal operacional de suporte a programas e benefícios governamentais (Seguro-Desemprego, PIS, FGTS, Cartão Social).
- **Regime Jurídico Vigente:** O relacionamento do cidadão com a Caixa na gestão do Seguro-Desemprego decorre de múnus público (prestação de serviço público como agente executor e pagador de política governamental custeada pelo FAT). Aplica-se integralmente a **Lei nº 13.460/2017** (Estatuto de Defesa do Usuário do Serviço Público), suplementada pela **Lei nº 14.129/2021** (Governo Digital), e **não** as regras consumeristas do Decreto nº 11.034/2022 (tais como prazo de 7 dias úteis para resposta conclusiva pelo próprio canal, gravação com disponibilização compulsória de 90/730 dias nos termos do CDC ou opção de falar com o atendente logo no menu inicial de atendimento telefônico regulado).

### 4.3. Síntese de Tempos e Prazos Operacionais Oficiais

| Parâmetro Operacional | Especificação Legal / Documentada | Dispositivo / Fonte |
| :--- | :--- | :--- |
| **Prazo para Requerimento** | A partir do **7º dia** subsequente à dispensa e até o **120º dia**. | Res. CODEFAT nº 957/2022, art. 41 |
| **Liberação da 1ª Parcela** | A cada **30 dias** a contar da data de requerimento ou do lote de pagamento subsequente. | Res. CODEFAT nº 957/2022, arts. 14 e 29 |
| **Prazo de Saque da Parcela** | Disponível para saque por até **67 dias** após o crédito; após isso, o valor é estornado ao FAT. | Res. CODEFAT nº 957/2022, arts. 21 e 65, § 1º |
| **Prazo para Interposição de Recurso** | Até **120 dias** contados da notificação digital; e **30 dias** para novo recurso após sanar exigências. | Res. CODEFAT nº 957/2022, art. 27, § 2º e art. 28, § 2º |
| **Horário da URA (0800 726 0207)** | Atendimento eletrônico contínuo: **24 horas por dia, 7 dias por semana**. | [Portal Caixa — Atendimento](https://www.caixa.gov.br/atendimento/Paginas/default.aspx) |
| **Horário do Atendente Humano** | Segunda a sexta-feira, das **8h às 21h**; e sábados, das **10h às 16h**. | [Portal Caixa — Atendimento](https://www.caixa.gov.br/atendimento/Paginas/default.aspx) |

---

## 5. Status Consolidado das Pendências de Pesquisa (P1 a P5)

### P1 — Árvore Atual da URA do 0800 726 0207
- **Status:** **PARCIAL**
- **Dado apurado:** O canal oficial denomina-se **Atendimento CAIXA Cidadão**. Funciona 24/7 na via eletrônica e em horário estendido na via humana. Para Seguro-Desemprego, exige identificação por teclado (CPF ou NIS) e navegação estruturada sob o agrupador "Benefícios Sociais / do Trabalhador". Permite consulta de calendário, quantidade de parcelas emitidas e saldo disponível. A árvore detalhada passo a passo, com a íntegra dos fluxos de contingência, menus numéricos exatos e árvore lógica de decisão fonética, é tratada como especificação de infraestrutura interna e **NÃO VERIFICADA** em manuais oficiais abertos ao público.
- **Fonte Oficial:** [Caixa Econômica Federal — Atendimento](https://www.caixa.gov.br/atendimento/Paginas/default.aspx).

### P2 — Vínculo do Atendente Humano do 0800
- **Status:** **FECHADA**
- **Dado apurado:** Os atendentes que realizam o suporte humano no canal telefônico 0800 726 0207 são **terceirizados**, admitidos por empresas contratadas mediante licitação pública (pregão eletrônico para teleatendimento com dedicação exclusiva de mão de obra) com base na Lei das Estatais (Lei nº 13.303/2016). Os empregados concursados da Caixa ocupam funções de retaguarda, agências ou fiscalização contratual, não compondo as posições de atendimento de 1º nível de contact center.
- **Fonte Oficial:** [Caixa Econômica Federal — Licitações e Contratos](https://www.caixa.gov.br/acesso-a-informacao/Paginas/licitacoes-e-contratos.aspx); editais de contact center corporativo no Compras.gov.br.

### P3 — Integração Sistêmica Caixa × MTE / Dataprev
- **Status:** **FECHADA**
- **Dado apurado:** A integração operacional entre Caixa e MTE no Seguro-Desemprego é **financeira e de lotes de pagamento**, e não de tramitação processual ou análise cadastral de mérito. O MTE/Dataprev processa os requerimentos e gera periodicamente os Documentos de Seguro-Desemprego (DSD) em lotes semanais (Res. CODEFAT nº 957/2022, art. 65). O operador do 0800 da Caixa acessa unicamente a base transacional de desembolso (sabendo se a parcela foi gerada, se está em lote pago, suspensa ou creditada). O operador da Caixa **não tem visibilidade** das pendências de dados no eSocial ou Empregador Web e **não possui competência legal para receber requerimento ou recurso**, canalizando forçosamente o trabalhador de volta ao portal gov.br, Central 158 ou Sine.
- **Fonte Oficial:** [Resolução CODEFAT nº 957/2022, arts. 5º, 27, 64 e 65](https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm); [Acórdão TCU nº 1.621/2026-Plenário](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais).

### P4 — Volume e Motivos das Ligações sobre Seguro-Desemprego
- **Status:** **PARCIAL**
- **Dado apurado:** A Caixa e o MTE tratam o número de ligações ao 0800 de forma consolidada e agregada aos demais benefícios sociais (PIS, FGTS), sem publicar painel aberto de dados discriminando as chamadas telefônicas por assunto detalhado no 0800 726 0207 (**NÃO VERIFICADO** volume aberto e isolado por motivo no canal telefônico da Caixa). No entanto, o TCU apurou que o volume geral de inconformidades causadas pela divergência cadastral Empregador Web × eSocial é volumoso e representa um dos principais vetores de reclamações e recursos administrativos do serviço digital de Seguro-Desemprego.
- **Fonte Oficial:** [Acórdão TCU nº 1.621/2026-Plenário, TC 015.553/2025-6](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais).

### P5 — Unidades Atuais do MTE Responsáveis pelo Programa e Recursos
- **Status:** **FECHADA**
- **Dado apurado:** No organograma atualizado pelo **Decreto nº 12.764, de 2025**, a unidade gestora central é a **Secretaria de Proteção ao Trabalhador** (art. 24), por meio do seu **Departamento de Gestão de Benefícios** (art. 25, II), sob o qual funciona a Coordenação-Geral de Seguro-Desemprego e Abono Salarial. A instância competente para o julgamento dos recursos administrativos (Res. CODEFAT nº 957/2022, art. 28) é a Secretaria em instância única, operacionalizada em nível regional pelas Seções/Setores de Seguro-Desemprego e Abono Salarial no âmbito das Superintendências Regionais do Trabalho e Emprego (SRTEs).
- **Fonte Oficial:** [Decreto nº 12.764/2025, arts. 24 e 25](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/decreto/d12764.htm); [Resolução CODEFAT nº 957/2022, art. 28](https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm).

---

## 6. Roteiro de Perguntas para Sessão de Decisão (`grill-me`)

1. **Trade-off de Canal:** Sendo a notificação digital (art. 8º da Res. 957/2022) o epicentro da incompreensão do trabalhador vulnerável, a Caixa deveria receber autorização do MTE para prestar informações sobre a causa raiz do bloqueio na URA/atendente, ou isso sobrecarregaria o agente pagador com um custo transacional que pertence ao MTE?
2. **Arquitetura da Demanda por Falha:** Como o Blueprint deve retratar o atendente humano da Caixa: como uma extensão de contato do serviço público ou como uma barreira cega que desorienta o trabalhador ao orientá-lo genericamente a procurar o "MTE ou o Sine"?
3. **Ponto de Desacoplamento do eSocial:** Se o Acórdão TCU nº 1.621/2026 determinou a unificação no eSocial em 180 dias, qual o risco de desenhar o AS-IS enfatizando o Empregador Web em vez de apontá-lo como sistema legado em processo de extinção compulsória?
4. **Governança do Dado:** Quem é o proprietário formal da falha quando o empregador erra o preenchimento no Empregador Web: o próprio empregador (coprodutor negligente), a Dataprev (por validar com regras excessivamente rígidas) ou o MTE (por manter sistemas paralelos)?
5. **Comportamento do Cidadão Vulnerável:** Por que o cidadão de baixa autonomia digital insiste em ligar para o 0800 da Caixa em vez de buscar a Central 158 do MTE? É uma questão de reconhecimento de marca (a Caixa paga tudo) ou inacessibilidade comprovada da Central 158?
6. **Alçada Operacional da Linha de Frente:** O atendente do 0800 deveria ter um script padronizado com consulta a uma base de conhecimento compartilhada com o Sine, ou qualquer tentativa de orientação detalhada geraria desvios funcionais e riscos trabalhistas para a empresa terceirizada?
7. **Critério de Saída da Jornada:** Como o Blueprint AS-IS deve tratar o recurso administrativo: como etapa normal de regularização ou como um loop disfuncional de retrabalho burocrático gerado pela má gestão de dados do governo federal?
8. **Responsabilidade pelo Custo:** Sendo o FAT o pagador da tarifa de administração bancária por parcela paga (Res. 957/2022, art. 66), a Caixa é remunerada por ligação absorvida de quem não recebe o benefício? Como essa estrutura de incentivos financia ou penaliza o desperdício em teleatendimento?
9. **Impacto da Decisão em Instância Única:** A centralização do julgamento de recursos na Secretaria de Proteção ao Trabalhador (art. 28) sem prazo fixado em lei para a decisão final constitui o maior estrangulamento de todo o ecossistema de suporte?

---

## 7. Lista de Fontes Consultadas

- **Presidência da República — Lei nº 7.998, de 11 de janeiro de 1990:**  
  https://www.planalto.gov.br/ccivil_03/leis/l7998.htm
- **Presidência da República — Lei nº 8.019, de 11 de abril de 1990:**  
  https://www.planalto.gov.br/ccivil_03/leis/l8019.htm
- **Presidência da República — Decreto nº 12.764, de 2025 (Estrutura Regimental do MTE):**  
  https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/decreto/d12764.htm
- **Presidência da República — Decreto nº 11.034, de 5 de abril de 2022 (Normas do SAC):**  
  https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2022/decreto/d11034.htm
- **Presidência da República — Lei nº 13.460, de 26 de junho de 2017 (Direitos do Usuário de Serviços Públicos):**  
  https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13460.htm
- **Presidência da República — Lei nº 14.129, de 29 de março de 2021 (Governo Digital):**  
  https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/lei/l14129.htm
- **Presidência da República — Lei nº 9.784, de 29 de janeiro de 1999 (Processo Administrativo Federal):**  
  https://www.planalto.gov.br/ccivil_03/leis/l9784.htm
- **Ministério do Trabalho e Previdência / CODEFAT — Resolução CODEFAT nº 957, de 21 de setembro de 2022:**  
  https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm
- **Tribunal de Contas da União — Acórdão nº 1.621/2026-Plenário (Auditoria do Serviço Digital do Seguro-Desemprego, Processo TC 015.553/2025-6):**  
  https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais
- **Caixa Econômica Federal — Canais Oficiais de Atendimento ao Cidadão:**  
  https://www.caixa.gov.br/atendimento/Paginas/default.aspx
- **Caixa Econômica Federal — Informações ao Trabalhador sobre Seguro-Desemprego:**  
  https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/default.aspx
