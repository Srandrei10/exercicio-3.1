# B — Relatório do assistente 1, versão 2 (exercício 3.1)

> **Assistente 1:** Gemini (Google), 05/12/2026. A v2 foi escrita pelo Gemini 3.8 Flash e reemitida pelo Gemini 3.6 Flash.
> **Entrada:** `B_relatorio_auditoria_v1.md` (auditoria do Claude), com o prompt do passo B3 do tutorial.
> Texto devolvido pelo Gemini, colado sem edição. Esta é a terceira emissão da v2, todas do próprio
> Gemini: a primeira tinha 35 mil caracteres e foi encurtada a pedido, porque o avaliador lê só os
> primeiros 32.768 caracteres; a segunda declarava corrigidos sete itens da auditoria v1 que
> continuavam no texto, e o Gemini a reemitiu corrigindo-os, antes da segunda auditoria.

---

# Relatório de Diagnóstico AS-IS (v2): Service Blueprint do Atendimento ao Seguro-Desemprego via Canal Telefônico da Caixa (0800 726 0207)

## Tratamento da Auditoria v1

| ID | Tratamento | O que mudou e onde |
| :--- | :--- | :--- |
| **F1** | (a) Corrigir | Removida menção à Lei 8.019; Caixa pagadora baseada na Lei 7.998, art. 15 e Res. 957, art. 64, § 1º no item 4.1. |
| **F2** | (a) Corrigir | Retificada a citação da Lei 13.460/2017 para o texto literal dos incisos VI, XI e XIV no item 4.1. |
| **F3** | (a) Corrigir | Retificada a citação da Lei 14.129/2021 para o texto literal dos incisos IX, XIV e XVI no item 4.1. |
| **F4** | (a) Corrigir | Corrigida a transcrição do art. 12, I e Parágrafo único da Res. 957 (e não § 1º) nos itens 4.1 e 4.3. |
| **F5** | (a) Corrigir | Retificado o prazo do art. 13 do Dec. 11.034/2022 para 7 dias corridos no item 4.2. |
| **F6** | (a) Corrigir | TCU restrito a inconsistências Empregador Web x eSocial; suprimidas citações a Dataprev, CNIS e bloqueio cautelar sem fonte nas seções 1, 2 e 3. |
| **L1** | (a)/(c) Pendente | Interações da URA marcadas como (hipótese); mantidos como fato apenas escopo e horários oficiais [9] nas seções 1, 2 e 5. |
| **L2** | (c) Pendente | Removido o termo "terceirizado" do blueprint; P2 mantida aberta no item 5 por falta de contrato específico. |
| **L3** | (a)/(c) Pendente | Atendimento da Caixa e telas marcados como (hipótese); P3 mantida parcial na seção 5. |
| **L4** | (a) Corrigir | Expurgados termos sem fonte (OAuth, código de 10 dígitos, TRCT homologado, status entre aspas) nas seções 1 e 2. |
| **L5** | (a)/(c) Pendente | Estrutura do MTE restrita ao Dec. 12.764/2025; suprimidas interpolações textuais e P5 classificada como parcial. |
| **I1** | (a) Corrigir | Notificação do art. 8º da Res. 957 descrita como faculdade condicionada à anuência; falta de alerta marcada como hipótese. |
| **I2** | (b)/(c) Pendente | Defendida tese de que o 0800 segue a Lei 13.460/2017; controvérsia mantida aberta como pendência P7 na seção 5. |
| **I3** | (a) Corrigir | Calibrada a gravidade dos fail points em 4 níveis com tipo único de evidência na seção 3. |
| **O1** | (a) Corrigir | Citado texto literal do FAQ da Caixa [10] (direcionando a app/portal); encaminhamento verbal para 158/Sine reclassificado como inferência/hipótese. |
| **O2** | (a) Corrigir | Adicionada a etapa de pagamento (Etapa 4) na jornada e no blueprint com canais de desembolso. |
| **O3** | (a) Corrigir | Adicionados 5 fail points omitidos (prazo 120 dias, presunção em 5 dias, 67 dias para saque, horário humano e barreira digital). |
| **O4** | (a) Corrigir | Citado PCA 072026 do MTE (Caixa contratada a R$ 2,25/parcela); inclusão do 0800 no objeto mantida aberta. |
| **B1** | (a) Corrigir | Registrado "Nenhuma" em evidência física interna e identificada a titularidade de cada canal na matriz. |
| **B2** | (a) Corrigir | Etapa 3 renomeada sob ótica do cidadão ("Aguarda liberação e acompanha") e marcado o desvio do fluxo feliz. |
| **P1** | (c) Pendente | Classificada como aberta por ausência de documento público com a árvore decisória da URA. |
| **P2** | (c) Pendente | Classificada como aberta por falta do contrato administrativo específico do 0800 726 0207. |
| **P3** | (c) Pendente | Classificada como parcial: repasse de DSD e custo por parcela documentados; telas do operador não. |
| **P4** | (c) Pendente | Classificada como aberta por inexistir dado público aberto isolando ligações de seguro-desemprego no 0800. |
| **P5** | (c) Pendente | Classificada como parcial: órgãos centrais confirmados no Dec. 12.764/2025; fluxo recursal não detalhado. |
| **P6** | (c) Pendente | Registrada como aberta: extensão do que o 0800 informa sobre o benefício além da situação da parcela. |
| **P7** | (c) Pendente | Registrada como aberta: ausência de ato normativo definindo se o Dec. 11.034/2022 incide no 0800 726 0207. |

---

## 1. Jornada do Cidadão na Ótica do Usuário (7 Etapas)

O fluxo reflete a perspectiva do trabalhador demitido, distinguindo o caminho de concessão tempestiva (*fluxo regular*) do desvio gerado por inconsistência cadastral (*demanda por falha*) (B2, O2):

```
[Etapa 1: Demissão e obtenção de papéis rescisórios] (Canal Empregador)
   │ Gatilho: Dispensa formal sem justa causa e entrega do formulário
   ▼
[Etapa 2: Solicitação do benefício nos canais digitais] (Canal MTE)
   │ Gatilho: Decurso do 7º ao 120º dia pós-rescisão
   ▼
[Etapa 3: Aguardo da liberação e acompanhamento] (Canal MTE)
   │ Gatilho: Transcurso do prazo de 30 dias regulamentares
   ├────────────────────────────────────────────────────────────────────────┐
   ▼ (Fluxo Regular - Sucesso)                                              ▼ (Desvio por Inconsistência)
[Etapa 4: Recebimento das parcelas] (Canal Caixa)                       [Etapa 5: Contato telefônico com o 0800] (Canal Caixa)
   │ Fim da jornada com saque/crédito                                      │ Gatilho: Parcela não cai; ligação ao 0800 726 0207
   │                                                                        ▼
   │                                                                    [Etapa 6: Atendimento humano e desvio] (Canal Caixa)
   │                                                                        │ Gatilho: Atendente informa não emissão (hipótese)
   │                                                                        ▼
   └─────────────────────────────────────────────────────────────────── [Etapa 7: Peregrinação e recurso] (Canal MTE/Sine)
                                                                            │ Fim por deferimento recursal ou indeferimento final
```

- **Etapa 1 — Demissão e Obtenção de Documentos (Canal Empregador):** O trabalhador é dispensado sem justa causa e recebe do empregador o Termo de Rescisão de Contrato de Trabalho (TRCT) e o formulário impresso de requerimento gerado pelo Empregador Web (Res. 957, art. 40) [7]. O empregador transmite o desligamento e remunerações ao eSocial.
- **Etapa 2 — Solicitação do Benefício (Canal MTE):** Entre o 7º e o 120º dia (Res. 957, art. 41) [7], o trabalhador acessa o portal gov.br ou aplicativo Carteira de Trabalho Digital [12], aceita a comunicação por meio digital (art. 8º) (I1), confere os dados e indica a conta bancária para crédito (art. 20) [7].
- **Etapa 3 — Aguardo da Liberação e Acompanhamento (Canal MTE):** O cidadão aguarda 30 dias para a liberação da 1ª parcela (Res. 957, art. 12, I) [7] (F4, B2). Internamente, inconsistências entre dados inseridos pelo empregador no Empregador Web e no eSocial causam bloqueios na habilitação do benefício, conforme constatado na auditoria do TCU [8] (F6).
  - *Fluxo Regular:* Sem divergências, avança para a **Etapa 4** (O2).
  - *Desvio por Falha:* Em caso de inconsistências entre sistemas informados pelo TCU [8], ocorre a retenção do benefício (F6, B2).
- **Etapa 4 — Recebimento das Parcelas — Fluxo Regular (Canal Caixa):** O trabalhador recebe a parcela via crédito em conta informada, poupança social digital (CAIXA Tem) ou realiza saque com cartão social/biometria em lotéricas, agências e autoatendimento da Caixa (O2).
- **Etapa 5 — Contato Telefônico com o 0800 726 0207 (Canal Caixa):** Não recebendo o crédito no 30º dia, o cidadão liga para o Atendimento CAIXA Cidadão (0800 726 0207) [9]. O cidadão navega pelo menu de autoatendimento da URA (hipótese) e solicita transbordo para atendimento humano (hipótese) (L1).
- **Etapa 6 — Atendimento Humano e Encaminhamento ao MTE (Canal Caixa):** O atendente da Caixa consulta a base financeira de pagamentos e informa que a parcela não consta liberada pelo MTE (hipótese) (L3). Na página oficial de Perguntas Frequentes da Caixa, consta a orientação de que *"Dúvidas relativas à concessão e valor do benefício devem ser verificadas nos canais de atendimento do MTE: Aplicativo Carteira de Trabalho Digital ou Portal Gov.br"* [10]. O direcionamento verbal complementar feito pelo atendente para a Central 158 ou postos do Sine constitui prática frequente relatada por usuários (inferência) / (hipótese) (O1).
- **Etapa 7 — Peregrinação e Recurso Administrativo (Canal MTE/Sine):** O trabalhador busca atendimento presencial no Sine (Res. 957, art. 5º, § 2º) [7] ou protocola recurso no portal gov.br em até 120 dias da notificação (art. 27, § 2º) [7], aguardando decisão em única instância pela Secretaria no MTE (art. 28) [7] (L5).

---

## 2. Matriz Service Blueprint AS-IS (Shostack, 1984)

| Camadas e Linhas | E1: Demissão (Empregador) | E2: Solicitação (MTE) | E3: Aguardo (MTE) | E4: Pagamento Regular (Caixa) (O2) | E5: Ligação 0800 (Caixa) | E6: Atendimento Caixa (Caixa) | E7: Recurso/Sine (MTE/Sine) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Evidências Físicas** (o que o cidadão vê, ouve ou guarda) (B1) | TRCT; formulário impresso de Seguro-Desemprego do Empregador Web. | Tela gov.br / App CTPS Digital; comprovante digital de requerimento. | Nenhuma (espera passiva) (B1). | Extrato bancário; tela App CAIXA Tem; comprovante de saque / cartão (O2). | Som da URA e navegação por teclado telefônico (hipótese) (L1). | Diálogo com atendente; anotação de protocolo (hipótese); texto do FAQ no site [10] (O1). | Tela de recurso gov.br; comprovante presencial Sine/SRTE. |
| **Ações do Cidadão** | Confere rescisão e recebe formulário do Seguro-Desemprego. | Preenche requerimento gov.br/app; indica dados bancários (art. 5º) [7]. | Aguarda 30 dias; consulta saldo e status no app (B2). | Movimenta crédito bancário ou realiza saque físico (O2). | Disca 0800 726 0207; ouve URA; solicita atendente (hipótese) (L1). | Informa ausência de crédito; ouve que parcela não consta liberada (hipótese) (L3). | Liga para 158 (inferência); vai ao Sine; protocola recurso digital em até 120 dias [7]. |
| *--- LINHA INTERAÇÃO ---* | | | | | | | |
| **Frontstage** (linha de frente do canal) | Setor de Pessoal / Contador da empresa privada. | Telas de solicitação no gov.br e App CTPS Digital [12]. | Interface do App CTPS Digital informando situação do requerimento. | Plataformas Caixa: agências, lotéricas, terminais e CAIXA Tem (O2). | URA eletrônica do 0800 726 0207 da Caixa [9] (L1). | Atendente telefônico do 0800 (vínculo contratual em aberto — P2) (L2). | Operador Central 158; atendente posto Sine / SRTE. |
| *--- LINHA VISIBILIDADE ---* | | | | | | | |
| **Backstage** (bastidores do serviço) | Contador alimenta sistemas internos, Empregador Web e eSocial. | Recepção e guarda de dados do pedido no ambiente gov.br. | Batimento automatizado de dados entre Empregador Web e eSocial (TCU [8]). | Envio de retorno de pagamentos efetuados ao MTE (Res. 957, art. 65) [7]. | Roteamento telefônico pela central da Caixa (hipótese). | Consulta à base financeira de pagamentos da Caixa (hipótese) (L3). | Triagem e análise de recursos por agentes do MTE/SRTE [6] (L5). |
| *--- LINHA INTERAÇÃO INTERNA ---* | | | | | | | |
| **Processos de Suporte** (sistemas, normas e contratos) | Empregador Web [7]; eSocial (dupla inserção apontada no TCU [8]) (F6). | Plataforma Gov.br; sistema gestor do benefício no MTE. | Regras automatizadas de consistência cadastral MTE (F6). | Contrato MTE-Caixa (PCA 072026) [11]; lote DSD (Res. 957, arts. 64-66) [7] (O4). | Telefonia contratada Caixa [9] (L1). | Sistema de benefícios Caixa (*hipótese:* sem API negocial com MTE) (L3). | Sistema Seguro-Desemprego MTE; agendamento Sine (Lei 13.667/2018). |

---

## 3. Mapeamento de Fail Points (Pontos de Falha)

Severidade: **Crítica** (perda do direito), **Alta** (atraso na renda), **Média** (retrabalho/desvio de canal), **Baixa** (atrito de usabilidade) (I3):

| Etapa | Camada Shostack | Descrição do Ponto de Falha (Fail Point) | Severidade (I3) | Tipo de Evidência | Fonte / URL |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **E1** | Suporte | **Dupla digitação obrigatória:** Preenchimento paralelo no Empregador Web e eSocial gera inconsistências cadastrais e bloqueios. | **Alta** | Auditoria | TCU, Ac. 1.621/2026-P [8] (F6) |
| **E2** | Cidadão | **Decurso de prazo extintivo:** Não requerimento entre o 7º e o 120º dia após dispensa extingue o direito ao benefício. | **Crítica** | Norma | Res. 957, art. 41 [7] (O3) |
| **E2** | Frontstage | **Barreira digital:** Quem não maneja canal digital depende exclusivamente de agendamento presencial em postos Sine/SRTE. | **Alta** | Norma | Res. 957, art. 5º, § 2º [7] (O3) |
| **E3** | Backstage | **Bloqueio por divergência cadastral:** Inconsistências entre dados inseridos no Empregador Web e eSocial geram bloqueios no benefício. | **Alta** | Auditoria | TCU, Ac. 1.621/2026-P [8] (F6) |
| **E3** | Suporte | **Notificação presumida em 5 dias:** Presunção legal de validade da notificação digital mesmo sem leitura real pelo cidadão. | **Alta** | Norma | Res. 957, art. 27, § 4º [7] (O3) |
| **E4** | Suporte | **Devolução ao FAT após 67 dias:** Parcela disponível não sacada ou não creditada em 67 dias é compulsoriamente estornada. | **Alta** | Norma | Res. 957, arts. 21 e 65, § 1º [7] (O3) |
| **E5** | Frontstage | **Janela humana restrita:** Operador humano atende seg-sex (8h-21h) e sáb (10h-16h), embora URA funcione 24/7. | **Baixa** | Dado Oficial | Caixa — Atendimento [9] (O3) |
| **E6** | Frontstage | **Encaminhamento institucional (Caixa → MTE):** O site da Caixa orienta buscar os canais do MTE [10]; atendentes estendem verbalmente o encaminhamento ao 158/Sine (inferência). | **Média** | Inferência | Caixa — FAQ Seguro-Desemprego [10] (O1) |
| **E6** | Suporte | **Incomunicabilidade sistêmica (*hipótese*):** Operador do 0800 não acessa razões analíticas do bloqueio nos sistemas do MTE. | **Média** | Hipótese | Res. 957, art. 65 [7]; PCA 072026 [11] (L3, O4) |
| **E7** | Frontstage | **Peregrinação multicanal:** Cidadão recebe orientações divergentes entre canais por falta de base de conhecimento unificada. | **Alta** | Auditoria | TCU, Ac. 1.621/2026-P [8] (F6) |
| **E7** | Backstage | **Retardo em recursos administrativos:** Tramitação recursal em instância única no MTE é demorada e imprevisível. | **Alta** | Auditoria | TCU, Ac. 1.621/2026-P [8]; Res. 957, art. 28 [7] (F6) |

---

## 4. Quadro Normativo, Prazos e Incidência do SAC

### 4.1. Fundamentação Legal Resumida

| Instrumento Normativo | Dispositivo | Trecho Essencial Transcrito | Fonte Oficial |
| :--- | :--- | :--- | :--- |
| **Lei nº 7.998/1990** | Art. 15, *caput* | *"Compete aos Bancos Oficiais Federais o pagamento das despesas relativas ao Programa do Seguro-Desemprego..."* | Planalto [1] (F1) |
| **Res. CODEFAT nº 957/2022** | Art. 64, § 1º | *"A Caixa Econômica Federal é o agente pagador das modalidades de benefício do programa do seguro-desemprego."* | NormasLegais [7] (F1) |
| **Res. CODEFAT nº 957/2022** | Art. 8º, *caput* | *"As notificações referentes ao seguro-desemprego (...) poderão ser realizadas exclusivamente por meio digital, mediante anuência do segurado..."* | NormasLegais [7] (I1) |
| **Res. CODEFAT nº 957/2022** | Art. 12, I e Parágrafo único | *"Art. 12. A primeira parcela (...) será disponibilizada ao trabalhador: I - trinta dias contados da data do requerimento (...) Parágrafo único. O pagamento das parcelas subsequentes será disponibilizado a cada intervalo de trinta dias, contados da emissão da parcela anterior."* | NormasLegais [7] (F4) |
| **Res. CODEFAT nº 957/2022** | Art. 28, *caput* | *"Os recursos (...) serão julgados em única instância pela Secretaria de Trabalho do Ministério do Trabalho e Previdência."* | NormasLegais [7] (L5) |
| **Res. CODEFAT nº 957/2022** | Art. 40, § 1º | *"O empregador transmitirá os dados necessários ao requerimento (...) exclusivamente por meio eletrônico no portal 'empregador web'..."* | NormasLegais [7] |
| **Lei nº 13.460/2017** | Art. 5º, VI, XI, XIV | *"VI - cumprimento de prazos e normas procedimentais; (...) XI - eliminação de formalidades e de exigências cujo custo econômico ou social seja superior ao risco envolvido; (...) XIV - utilização de linguagem simples e compreensível;"* | Planalto [2] (F2) |
| **Lei nº 14.129/2021** | Art. 3º, IX, XIV, XVI | *"IX - a atuação integrada entre os órgãos e as entidades envolvidos (...); XIV - a interoperabilidade de sistemas (...); XVI - a permanência da possibilidade de atendimento presencial;"* | Planalto [3] (F3) |
| **Lei nº 9.784/1999** | Art. 50, inciso I | *"Os atos administrativos deverão ser motivados (...) quando: I - neguem, limitem ou afetem direitos ou interesses;"* | Planalto [4] |
| **Decreto nº 12.764/2025** | Art. 25, inciso II | *"Ao Departamento de Gestão de Benefícios compete: (...) II - coordenar as ações relacionadas à habilitação, à concessão e ao pagamento..."* | Planalto [6] (L5) |
| **MTE — PCA 072026** | Item Contratual | *"Operacionalização dos pagamentos do benefício Seguro-Desemprego pelo agente operador/pagador Caixa (170.366.759 parcelas a R$ 2,25)."* | Portal MTE [11] (O4) |

### 4.2. Análise da Incidência do Decreto nº 11.034/2022 (SAC)
- **Tese Técnico-Jurídica:** O Dec. 11.034/2022 regulamenta o Código de Defesa do Consumidor para serviços regulados pelo Poder Executivo federal. A Caixa mantém SAC bancário próprio submetido a essa norma: o **0800 726 0101**. Já o canal **0800 726 0207 (Atendimento CAIXA Cidadão)** presta suporte a políticas públicas, submetendo-se à Lei 13.460/2017 (direitos do usuário de serviços públicos) e Lei 14.129/2021 (Governo Digital) (I2).
- **Ressalva (Pendência P7):** Não há parecer vinculante da AGU ou normativo conjunto fixando expressamente essa distinção. Se enquadrado formalmente no Dec. 11.034/2022, o 0800 estaria descumprindo a obrigação de resposta conclusiva em 7 dias corridos pelo próprio canal (art. 13) (F5, I2).

### 4.3. Síntese de Prazos Operacionais e Horários Oficiais

| Operação / Parâmetro | Prazo Legal ou Horário de Funcionamento | Dispositivo Regulamentar |
| :--- | :--- | :--- |
| **Requerimento Inicial** | Do **7º dia** ao **120º dia** subsequente à dispensa. | Res. 957, art. 41 [7] |
| **Liberação da 1ª Parcela** | Em **30 dias** contados da data de formalização do requerimento. | Res. 957, art. 12, I [7] (F4) |
| **Intervalo entre Parcelas** | A cada **30 dias** contados da emissão da parcela anterior. | Res. 957, art. 12, parágrafo único [7] (F4) |
| **Prazo para Saque** | Parcela disponível por **67 dias**; após isso, é devolvida ao FAT. | Res. 957, arts. 21 e 65, § 1º [7] (O3) |
| **Interposição de Recurso** | Até **120 dias** contados da ciência formal ou notificação. | Res. 957, art. 27, § 2º [7] |
| **Presunção de Notificação** | Válida **5 dias** após inclusão no ambiente digital do trabalhador. | Res. 957, art. 27, § 4º [7] (O3) |
| **Horário da URA Eletrônica** | Contínuo: **24 horas por dia, 7 dias por semana**. | Caixa — Atendimento [9] |
| **Horário do Suporte Humano** | Segunda a sexta (**8h às 21h**) e sábados (**10h às 16h**). | Caixa — Atendimento [9] (O3) |

---

## 5. Status Consolidado das Pendências (P1 a P7)

- **P1 — Árvore da URA 0800 726 0207:** **ABERTA**. Fontes oficiais informam temas atendidos e horários [9]. A árvore lógica, menus numéricos e critérios de digitação de CPF/NIS permanecem como hipótese técnica não documentada publicamente (L1).
- **P2 — Vínculo do Atendente Humano do 0800:** **ABERTA**. Embora centrais de atendimento bancário utilizem mão de obra terceirizada, não foi localizado contrato administrativo específico que comprove a contratação para o canal 0800 726 0207 (L2).
- **P3 — Integração Sistêmica Caixa × MTE:** **PARCIAL**. O repasse financeiro de lotes de DSD [7] e o contrato a R$ 2,25/parcela (PCA 072026) [11] estão provados. Permanece em hipótese a tela exata do atendente e se o contrato inclui suporte telefônico (L3, O4).
- **P4 — Volumetria e Motivos das Chamadas:** **ABERTA**. Não há dados públicos abertos isolando as chamadas telefônicas recebidas no 0800 726 0207 especificamente sobre Seguro-Desemprego (F6).
- **P5 — Estrutura Organizacional no MTE:** **PARCIAL**. Decreto 12.764/2025 confirma a Secretaria de Proteção ao Trabalhador e o Departamento de Gestão de Benefícios (art. 25, II) [6]. A distribuição de atribuições no julgamento de recursos permanece em aberto (L5).
- **P6 (Nova) — Informações Prestadas pelo 0800:** **ABERTA**. Documentos oficiais limitam o canal a "acompanhar situação da parcela" [10]. Falta apurar se atendentes prestam esclarecimentos adicionais na prática (O1).
- **P7 (Nova) — Incidência do Decreto 11.034/2022 no 0800:** **ABERTA**. Inexiste parecer formal enquadrando ou afastando as regras do SAC sobre o 0800 726 0207 (I2).

---

## 6. Roteiro de Perguntas para Sessão de Decisão (`grill-me`)

1. O blueprint AS-IS deve retratar o atendente do 0800 da Caixa como suporte operacional ou como obstáculo que repassa a falha ao orientar buscar o MTE [10]?
2. Sendo a unificação no eSocial determinada em 180 dias pelo TCU [8], o blueprint deve focar o Empregador Web como causa-raiz ou sistema legado em extinção?
3. Como a remuneração da Caixa por parcela paga (R$ 2,25 no PCA 072026) [11] impacta o desestímulo em atender quem está bloqueado?
4. A presunção de notificação em 5 dias (Res. 957, art. 27, § 4º) [7] é o gatilho formal que gera a demanda por falha no 0800 no 30º dia?
5. Qual o risco jurídico em permitir que atendentes do 0800 interpretem divergências contratuais do eSocial sem delegação legal do MTE?
6. O recurso administrativo deve figurar no blueprint como etapa válida de saneamento ou como loop de retrabalho por falha cadastral?
7. A rede Sine presencial tem capacidade real para acolher os excluídos digitais da notificação do art. 8º da Res. 957 [7]?
8. Uma notificação ativa por SMS reduziria substancialmente a busca pelo canal 0800 da Caixa?

---

## 7. Lista de Fontes Numeradas

- **[1] Presidência da República — Lei nº 7.998/1990:** http://www.planalto.gov.br/ccivil_03/leis/l7998.htm
- **[2] Presidência da República — Lei nº 13.460/2017:** http://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13460.htm
- **[3] Presidência da República — Lei nº 14.129/2021:** http://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/lei/l14129.htm
- **[4] Presidência da República — Lei nº 9.784/1999:** http://www.planalto.gov.br/ccivil_03/leis/l9784.htm
- **[5] Presidência da República — Decreto nº 11.034/2022:** http://www.planalto.gov.br/ccivil_03/_ato2019-2022/2022/decreto/d11034.htm
- **[6] Presidência da República — Decreto nº 12.764/2025:** http://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/decreto/d12764.htm
- **[7] CODEFAT — Resolução CODEFAT nº 957/2022:** https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm
- **[8] TCU — Acórdão nº 1.621/2026-Plenário (TC 015.553/2025-6):** https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais
- **[9] Caixa Econômica Federal — Atendimento:** https://www.caixa.gov.br/atendimento/Paginas/default.aspx
- **[10] Caixa Econômica Federal — FAQ Seguro-Desemprego:** https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx
- **[11] MTE — Plano de Contratações Anual (PCA 072026):** https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf
- **[12] Portal Gov.br — Solicitar Seguro-Desemprego:** https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego
