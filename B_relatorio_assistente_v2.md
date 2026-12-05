# B — Relatório do assistente 1, versão 2 (exercício 3.1)

> **Assistente 1:** ChatGPT (OpenAI), 04/12/2026.
> **Entrada:** `B_relatorio_auditoria_v1.md` (auditoria do Claude), anexada ao chat com o prompt do passo B3 do tutorial.
> Texto exportado pelo ChatGPT e colado sem edição.

---

# RELATÓRIO DE PESQUISA --- VERSÃO 2

## Blueprint AS-IS do atendimento telefônico do Seguro-Desemprego --- CAIXA 0800 726 0207

**Data de referência normativa e documental:** 04/12/2026\
**Objeto:** jornada do trabalhador formal dispensado sem justa causa,
com foco no atendimento telefônico CAIXA Cidadão --- 0800 726 0207.\
**Escopo:** modalidade trabalhador formal. As modalidades doméstica,
pescador artesanal, trabalhador resgatado e bolsa de qualificação são
mencionadas apenas para delimitar diferenças.\
**Método:** revisão do relatório v1 à luz dos achados F1--F11, L1--L5,
I1--I4, O1--O5, B1--B3 e P1--P7 da auditoria de 04/12/2026; conferência
de legislação, páginas oficiais da CAIXA e do MTE, documentos
contratuais e auditoria do TCU.\
**Data de acesso das fontes listadas:** 04/12/2026.

------------------------------------------------------------------------

# PARTE I --- Síntese executiva

Este relatório reconstrói a jornada do trabalhador formal dispensado sem
justa causa, desde a comunicação da dispensa e a entrega do formulário
de requerimento até a solicitação pelo próprio trabalhador, a análise do
benefício, o eventual contato com a CAIXA pelo número 0800 726 0207, o
recurso administrativo e o recebimento das parcelas.

A correção mais importante em relação à v1 é que **o empregador não
requer o benefício em nome do trabalhador**. O empregador transmite
eletronicamente os dados necessários ao requerimento pelo Empregador Web
e disponibiliza ao trabalhador o formulário com o número do
requerimento. **O trabalhador solicita o benefício**, pelo gov.br ou
pelo aplicativo Carteira de Trabalho Digital, ou presencialmente nas
unidades das Superintendências Regionais do Trabalho ou do SINE quando
não puder utilizar os meios digitais. Para o trabalhador formal, a
janela regulamentar é do 7º ao 120º dia contado da data subsequente à
dispensa. (I1, O1, O4; Resolução CODEFAT nº 957/2022, arts. 5º, 40 a
42.)

O 0800 726 0207 é oficialmente identificado pela CAIXA como Atendimento
CAIXA Cidadão, para PIS, benefícios sociais, FGTS e Cartão Social. A
página da CAIXA informa atendimento eletrônico 24 horas por dia, sete
dias por semana, e atendimento humano de segunda a sexta-feira, das 8h
às 21h, e aos sábados, das 10h às 16h. A árvore da URA, suas opções
específicas para Seguro-Desemprego, a existência de protocolo e as
regras de transbordo para atendente humano **não foram comprovadas**.
Portanto, o blueprint descreve apenas a ligação, a existência de
atendimento eletrônico e os horários publicados, sem reproduzir falas ou
opções de menu não verificadas. (F6, L2, P1.)

A função do 0800 também exige cautela. A página de perguntas frequentes
da CAIXA lista o telefone entre os canais para consultar a liberação de
parcelas; já a orientação oficial do MTE e a própria seção "Onde
requerer" da CAIXA indicam gov.br, Carteira de Trabalho Digital e
atendimento presencial como canais de requerimento. Não há base
suficiente para afirmar que uma ligação ao 0800 formalize um
requerimento. A divergência deve permanecer registrada e ser esclarecida
em validação. (I3, P6.)

O Acórdão TCU nº 1.621/2026-Plenário avaliou o serviço **digital do
MTE** --- Portal Emprega Brasil, Carteira de Trabalho Digital,
Empregador Web e sistemas usados pela rede SINE. Não auditou a URA, o
0800 ou os atendentes da CAIXA. O TCU constatou, entre outros pontos,
duplicidade de lançamento de dados, comunicação insuficiente sobre
impedimentos, dificuldades de atendimento nos canais avaliados e
demora/imprevisibilidade na análise de recursos. Determinou ao MTE a
integração do serviço ao eSocial em 180 dias e formulou recomendações.
Esses achados podem contextualizar a jornada e sugerir hipóteses para a
demanda que chega ao 0800, mas **não provam falha específica da operação
telefônica da CAIXA**. (F8, I2, O3.)

A auditoria permitiu ainda confirmar a unidade gestora atual no MTE: a
estrutura publicada em 2026 situa a Secretaria de Proteção ao
Trabalhador (SPT), o Departamento de Gestão de Benefícios (DGB) e a
Coordenação-Geral do Seguro-Desemprego, Abono Salarial e Identificação
Profissional (CGSAP). A nomenclatura histórica CGGB/SPPT deve ser
atualizada para a estrutura vigente, sem apagar o contexto do documento
do TCU de 2024. (O5.)

O instrumento contratual MTE--CAIXA identificado é o Contrato nº
07/2026, cujo objeto é a operacionalização dos **pagamentos** do
Seguro-Desemprego. Estima 170.366.759 parcelas em cinco anos, ao valor
unitário de R\$ 2,25 e total estimado de R\$ 383.325.207,75. O objeto
contratual localizado não descreve, por si só, a operação do 0800. A
obrigação, o escopo e o instrumento específico que sustentariam o
atendimento telefônico permanecem pendentes. (F11, P3.)

**Conclusão:** o 0800 deve ser representado como canal de
informação/consulta e atendimento CAIXA cuja operação detalhada ainda
não está documentada publicamente. O blueprint abaixo separa o fluxo
oficial do benefício, a experiência telefônica efetivamente comprovada e
as hipóteses a validar. A perda do prazo de 120 dias para solicitar é
classificada como crítica; a demora recursal e o encaminhamento entre
canais são pontos relevantes, mas a evidência do TCU se refere ao
serviço digital do MTE e à rede SINE, não ao 0800 da CAIXA.

------------------------------------------------------------------------

# PARTE II --- Arquitetura institucional e atores

## 2.1 Atores e papéis

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------
  Ator                 Categoria              Tipo                  Papel comprovado ou  Poder                     Interesse/incentivo            Evidência
                                                                    delimitado                                                                    
  -------------------- ---------------------- --------------------- -------------------- ------------------------- ------------------------------ ----------------
  Trabalhador formal   Usuário/beneficiário   Humano                Recebe o formulário  Alto sobre seus atos e    Acessar o benefício no prazo,  Res. 957, arts.
                                                                    do empregador,       documentos; não controla  entender decisões e receber    5º, 27, 40--42;
                                                                    solicita o           os sistemas públicos.     corretamente.                  gov.br.
                                                                    benefício,                                                                    
                                                                    acompanha, recorre                                                            
                                                                    quando cabível e                                                              
                                                                    recebe parcelas.                                                              

  Empregador           Originador de dados    Humano/organização    Comunica a dispensa  Alto na qualidade e       Cumprir obrigações             Res. 957, art.
                                                                    ao MTE por meio      tempestividade dos dados  trabalhistas e reduzir         40, §§1º--3º;
                                                                    eletrônico no        de origem.                retrabalho.                    TCU 1.621/2026.
                                                                    Empregador Web e                                                              
                                                                    disponibiliza o                                                               
                                                                    formulário ao                                                                 
                                                                    trabalhador.                                                                  

  Ministério do        Gestor público         Organização           Gere a política e o  Alto.                     Conceder corretamente o        Lei 7.998/1990;
  Trabalho e Emprego                                                processamento do                               benefício, cumprir a           Res. 957/2022;
  (MTE)                                                             Seguro-Desemprego,                             legislação e gerir o FAT.      TCU.
                                                                    define e aplica                                                               
                                                                    regras, emite                                                                 
                                                                    notificações e                                                                
                                                                    decide recursos por                                                           
                                                                    sua unidade                                                                   
                                                                    competente.                                                                   

  Secretaria de        Unidade gestora        Organização           Unidade da estrutura Alto no plano             Gestão e execução da política. Organograma MTE
  Proteção ao                                                       atual do MTE         institucional.                                           2026.
  Trabalhador (SPT)                                                 relacionada à                                                                 
                                                                    política de proteção                                                          
                                                                    ao trabalhador.                                                               

  Departamento de      Unidade gestora        Organização           Unidade subordinada  Alto na gestão            Gestão de benefícios e         Organograma MTE
  Gestão de Benefícios                                              à SPT; integra a     operacional.              monitoramento.                 2026.
  (DGB)                                                             estrutura atual de                                                            
                                                                    gestão de                                                                     
                                                                    benefícios.                                                                   

  Coordenação-Geral do Unidade gestora        Organização           Unidade identificada Alto no plano             Processamento e governança dos Organograma e
  Seguro-Desemprego,                                                na estrutura atual   técnico-administrativo,   benefícios.                    página
  Abono Salarial e                                                  do MTE para          conforme competências                                    institucional
  Identificação                                                     Seguro-Desemprego e  regimentais.                                             MTE, 2026.
  Profissional (CGSAP)                                              abono salarial.                                                               

  Secretaria de        Autoridade             Organização           A Res. 957 atribui o Alto quanto à decisão do  Aplicação uniforme dos         Res. 957, arts.
  Trabalho / unidade   administrativa                               julgamento dos       recurso.                  critérios e correção de        27--31.
  julgadora                                                         recursos, em única                             indeferimentos.                
                                                                    instância, à                                                                  
                                                                    Secretaria de                                                                 
                                                                    Trabalho; a                                                                   
                                                                    denominação deve ser                                                          
                                                                    lida em conjunto com                                                          
                                                                    a estrutura vigente                                                           
                                                                    do MTE.                                                                       

  Caixa Econômica      Agente pagador e canal Organização           Agente pagador das   Alto no pagamento e nos   Executar pagamentos e prestar  Lei 7.998, art.
  Federal              de atendimento                               modalidades do       serviços bancários; não   serviços                       15; Res. 957,
                                                                    programa; mantém o   decide elegibilidade nem  bancários/atendimento.         art. 64, §1º;
                                                                    Atendimento CAIXA    recurso.                                                 páginas CAIXA.
                                                                    Cidadão 0800 726                                                              
                                                                    0207. A página                                                                
                                                                    pública lista o                                                               
                                                                    canal para consulta                                                           
                                                                    de liberação de                                                               
                                                                    parcelas.                                                                     

  Atendente humano     Prestador de           Humano                A existência de      Médio na orientação;      Responder à demanda e          Página CAIXA
  CAIXA                atendimento                                  atendimento humano e poder de decisão sobre    encaminhar corretamente.       confirma
                                                                    seu horário são      concessão/recurso não                                    horário;
                                                                    confirmados.         demonstrado.                                             detalhes
                                                                    Sistemas acessíveis,                                                          operacionais
                                                                    poderes, roteiro,                                                             pendentes
                                                                    autenticação e                                                                P1--P3.
                                                                    vínculo funcional                                                             
                                                                    não estão                                                                     
                                                                    comprovados.                                                                  

  URA/atendimento      Canal automatizado     Sistema               Atendimento          Baixo/médio, conforme     Autoatendimento e roteamento,  Página CAIXA;
  eletrônico CAIXA                                                  eletrônico 24/7.     funcionalidades não       se existentes.                 P1.
                                                                    Menus, dados         documentadas.                                            
                                                                    consultados, opções                                                           
                                                                    de transferência e                                                            
                                                                    protocolo não                                                                 
                                                                    verificados.                                                                  

  Dataprev             Operadora de           Organização/sistema   Participa da         Alto como suporte         Operação e evolução dos        TCU 1.621/2026 e
                       tecnologia pública                           arquitetura          tecnológico, não como     sistemas públicos.             documentação
                                                                    tecnológica e do     autoridade decisória do                                  institucional;
                                                                    processamento de     benefício.                                               P3.
                                                                    sistemas do MTE,                                                              
                                                                    conforme                                                                      
                                                                    documentação e                                                                
                                                                    auditoria do TCU. A                                                           
                                                                    interface exata com                                                           
                                                                    o atendente CAIXA                                                             
                                                                    não está                                                                      
                                                                    demonstrada.                                                                  

  Sistema Empregador   Sistema de origem      Sistema               Recebe do empregador Alto como etapa sistêmica Registrar dados do vínculo e   Res. 957, art.
  Web                                                               os dados necessários obrigatória do fluxo de   da dispensa.                   40; TCU
                                                                    e gera o número de   origem.                                                  1.621/2026.
                                                                    requerimento exigido                                                          
                                                                    no fluxo formal                                                               
                                                                    atualmente descrito                                                           
                                                                    pelo TCU.                                                                     

  eSocial/CNIS e bases Sistemas/base de dados Sistema               Fontes de dados      Alto sobre a consistência Registrar eventos              Res. 957, art.
  correlatas                                                        usadas para aferir   dos dados utilizados.     trabalhistas/previdenciários e 4º; TCU
                                                                    requisitos e                                   permitir validação.            1.621/2026.
                                                                    verificar vínculos;                                                           
                                                                    a duplicidade entre                                                           
                                                                    Empregador Web e                                                              
                                                                    eSocial foi apontada                                                          
                                                                    pelo TCU.                                                                     

  Portal gov.br        Canal digital          Sistema               Canal para           Alto na interação         Acesso digital ao serviço      Res. 957, arts.
                                                                    solicitação,         transacional do           público.                       5º, 27 e 31;
                                                                    acompanhamento e     trabalhador.                                             gov.br.
                                                                    recurso.                                                                      

  Carteira de Trabalho Canal digital          Sistema               Aplicativo para      Alto na interação         Facilitar acesso ao serviço.   Res. 957, arts.
  Digital                                                           solicitar,           transacional do                                          5º, 27 e 31.
                                                                    acompanhar e         trabalhador.                                             
                                                                    recorrer.                                                                     

  SINE e               Rede de atendimento    Organização/pessoas   Alternativa          Médio/alto no atendimento Garantir acesso presencial e   Res. 957, arts.
  Superintendências                                                 presencial para      e apoio à tramitação; não orientar o trabalhador.        5º, 27; TCU
  Regionais do                                                      requerimento e       substituem a autoridade                                  1.621/2026.
  Trabalho (SRT/SRTE)                                               recurso; atendentes  julgadora.                                               
                                                                    da rede SINE foram                                                            
                                                                    ouvidos pelo TCU.                                                             

  CODEFAT              Governança normativa   Colegiado             Delibera sobre       Alto na normatização.     Governança do FAT e do         Lei 7.998/1990;
                                                                    normas gerais e                                programa.                      Res. 957/2022.
                                                                    parâmetros do                                                                 
                                                                    programa. Não julga                                                           
                                                                    recurso individual                                                            
                                                                    do trabalhador.                                                               

  FAT                  Financiador            Fundo público         Financia o programa  Alto sobre recursos       Sustentabilidade financeira do Lei 7.998/1990;
                                                                    e transfere recursos financeiros, segundo      programa.                      Res. 957, art.
                                                                    ao agente pagador.   regras públicas.                                         64.

  TCU                  Controle externo       Organização           Fiscaliza e avalia o Alto no controle externo; Melhorar governança e          Acórdão
                                                                    serviço público      não executa o serviço.    desempenho da política.        1.621/2026.
                                                                    digital do MTE; não                                                           
                                                                    foi auditor da                                                                
                                                                    operação do 0800                                                              
                                                                    CAIXA.                                                                        
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------

**Correção F1/O5:** o órgão atual é o Ministério do Trabalho e Emprego.
A Lei nº 14.261/2021 criou o Ministério do Trabalho e Previdência, mas a
Lei nº 14.600/2023 revogou seus dispositivos organizacionais e
reorganizou os ministérios. A expressão "MTP" pode aparecer em citações
literais de atos históricos ou na redação ainda não atualizada de
dispositivos da Resolução 957; não deve ser usada como denominação atual
do órgão.

## 2.2 Limites de atribuição

-   **MTE:** habilitação, análise, notificações e decisão administrativa
    do recurso.
-   **CAIXA:** pagamento e atendimento do canal CAIXA Cidadão; não há
    evidência de que o 0800 possa alterar a decisão de habilitação ou
    julgar recurso.
-   **Dataprev:** suporte tecnológico e processamento conforme contratos
    e sistemas do MTE; não se presume acesso direto do atendente CAIXA
    às bases da Dataprev.
-   **Empregador:** transmissão de dados e entrega do formulário; não
    substitui o ato de solicitação do trabalhador.
-   **SINE/SRT:** atendimento presencial e apoio ao usuário nos limites
    normativos; não se confunde com a autoridade julgadora do recurso.

------------------------------------------------------------------------

# PARTE III --- Jornada cronológica do cidadão

A sequência abaixo é o fluxo principal da modalidade trabalhador formal.
O contato telefônico com a CAIXA é uma ramificação eventual, não uma
etapa obrigatória para todos os beneficiários.

## Etapa 1 --- Dispensa e entrega do formulário pelo empregador

**Gatilho:** dispensa sem justa causa.\
**Ação do empregador:** transmite eletronicamente ao MTE os dados
necessários ao requerimento pelo Empregador Web, com certificado digital
padrão ICP-Brasil; depois, disponibiliza ao trabalhador o formulário de
requerimento.\
**Ação do trabalhador:** recebe o Requerimento do Seguro-Desemprego e
guarda o número do requerimento, além do termo de rescisão e demais
documentos pertinentes.\
**Evidências do cidadão:** Requerimento do Seguro-Desemprego/formulário
entregue pelo empregador, número do requerimento e Termo de Rescisão do
Contrato de Trabalho (TRCT).\
**Canal:** empregador/Empregador Web.\
**Resultado esperado:** dados da dispensa transmitidos e formulário
disponibilizado ao trabalhador.\
**Ponto de atenção:** o TCU identificou que o fluxo depende do número
gerado no Empregador Web e que a duplicidade com o eSocial pode produzir
inconsistências. (O1, O2, O3; Res. 957, art. 40; TCU 1.621/2026.)

## Etapa 2 --- Busca de informação sobre requisitos, prazo e canal

**Gatilho:** trabalhador recebe a documentação e precisa saber como
solicitar.\
**Ação do trabalhador:** consulta o gov.br, a Carteira de Trabalho
Digital, a página do MTE/CAIXA ou busca atendimento presencial.\
**Informação oficial:** o pedido deve ser feito do 7º ao 120º dia
contado da data subsequente à dispensa.\
**Evidências:** páginas consultadas, orientações recebidas e formulário
com número do requerimento.\
**Canais:** gov.br, Carteira de Trabalho Digital, páginas
institucionais, SRT/SINE. O 0800 pode ser usado para
consulta/orientação, mas não está comprovado como canal de
requerimento.\
**Ponto de atenção:** a página da CAIXA inclui o 0800 entre canais para
consultar liberação de parcela, enquanto os canais formais de
requerimento são apresentados como digitais ou presenciais. (I3, P6.)

## Etapa 3 --- Solicitação do benefício pelo trabalhador

**Gatilho:** trabalhador tem o formulário e está dentro do prazo.\
**Ação do trabalhador:** solicita o benefício no serviço "Solicitar o
Seguro-Desemprego" pelo gov.br ou Carteira de Trabalho Digital. Se não
puder utilizar os meios digitais, pode requerer presencialmente em
unidade da SRT ou SINE.\
**Ação sistêmica:** o sistema afere automaticamente requisitos com base
nas informações do empregador e nas bases previstas na Resolução 957.\
**Evidências:** tela de solicitação, confirmação/protocolo do pedido e
número do requerimento.\
**Resultado:** requerimento do trabalhador formal registrado para
processamento.\
**Fail point crítico:** perder a janela do 7º ao 120º dia pode impedir a
solicitação administrativa referente àquela dispensa. Não se deve
afirmar que inexiste qualquer medida excepcional judicial, mas o prazo
regulamentar é decisivo. (I1, I2, O3, O4.)

## Etapa 4 --- Acompanhamento e identificação de pendência/decisão

**Gatilho:** pedido registrado.\
**Ação do trabalhador:** acompanha o status no gov.br ou na Carteira de
Trabalho Digital.\
**Backstage:** o sistema verifica informações cadastrais e trabalhistas;
inconsistências podem impedir a habilitação automática.\
**Notificação:** o art. 8º da Resolução 957 estabelece que as
notificações "poderão ser realizadas exclusivamente por meio digital",
mediante anuência do segurado e cadastramento no gov.br ou na Carteira
de Trabalho Digital. É faculdade normativa condicionada, não obrigação
exclusiva universal.\
**Evidências:** telas de acompanhamento, notificação disponibilizada no
ambiente digital e eventual mensagem de exigência/indeferimento.\
**Ponto de atenção:** a regra de notificação digital e a presunção de
ciência após cinco dias da disponibilização, prevista no art. 27, §4º,
tornam importante que o trabalhador acompanhe sua conta. (I4, O2, O3.)

## Etapa 5 --- Ligação ao 0800 726 0207 e atendimento eletrônico

**Gatilho:** dúvida sobre pagamento/liberação de parcela, necessidade de
orientação ou dificuldade em compreender o status.\
**Ação do trabalhador:** liga para o Atendimento CAIXA Cidadão --- 0800
726 0207.\
**Frontstage comprovado:** a CAIXA informa que o atendimento eletrônico
funciona 24 horas por dia, sete dias por semana.\
**Frontstage não comprovado:** opções de URA, frases gravadas, número de
teclas, opção de Seguro-Desemprego, autenticação, protocolo e
possibilidade de transferência.\
**Horários:** atendimento humano de segunda a sexta, 8h--21h; sábado,
10h--16h. O atendimento eletrônico permanece disponível fora desse
horário.\
**Fail point:** fora do horário humano, a pessoa pode continuar no
atendimento eletrônico, mas a disponibilidade de atendente não está
anunciada para aquele período. (F6, L2, P1.)

## Etapa 6 --- Atendimento humano CAIXA, se houver transbordo

**Gatilho:** usuário alcança atendimento humano, se essa opção estiver
disponível no menu ou por transferência.\
**Frontstage comprovado:** existe atendimento humano nos horários
publicados.\
**Hipóteses a validar:** como o atendente autentica o cidadão; se
consulta número do requerimento, CPF, NIS ou dados de pagamento; quais
telas e sistemas acessa; se consegue visualizar o motivo de impedimento;
se abre protocolo; se registra demanda; se transfere para outro setor.\
**Limite institucional:** a CAIXA é agente pagador. A decisão de
habilitação e o julgamento de recurso pertencem ao MTE. Não há evidência
pública de que o atendente da CAIXA possa decidir mérito, alterar
habilitação ou liberar administrativamente benefício bloqueado pelo
MTE.\
**Fail point potencial:** encaminhamento entre CAIXA, MTE e SINE sem
resolução na primeira interação. A auditoria do TCU constatou
encaminhamentos entre canais do serviço digital e rede SINE, mas isso
não prova a mesma ocorrência no 0800. (F8, L4, P2, P3.)

## Etapa 7 --- Correção, cumprimento de exigência ou recurso administrativo

**Gatilho:** pendência, indeferimento, suspensão, cancelamento ou
discordância quanto ao valor concedido.\
**Ação do trabalhador:** corrige a informação na base de origem,
apresenta documentos ou interpõe recurso pelo gov.br, Carteira de
Trabalho Digital ou presencialmente nas unidades da SRT/SINE.\
**Prazo do recurso:** 120 dias contados da notificação, conforme art.
27, §2º, da Resolução 957. Se o indeferimento indicar ausência de
elemento e o prazo principal já tiver passado, o art. 28, §2º, prevê
novo recurso em 30 dias contados da notificação, nas condições ali
descritas.\
**Autoridade julgadora:** Secretaria de Trabalho do MTE, em única
instância, nos termos do art. 28.\
**Evidências:** protocolo do recurso, documentos juntados, notificação e
resultado disponível no gov.br/Carteira de Trabalho Digital.\
**Ponto de atenção:** o TCU registrou demora e imprevisibilidade na
análise dos recursos do serviço digital do MTE; isso não pode ser
atribuído diretamente ao 0800 da CAIXA. (F2, F4, F8, O3, O4.)

## Etapa 8 --- Recebimento das parcelas

**Gatilho:** benefício deferido e parcela disponibilizada.\
**Ação do trabalhador:** consulta o cronograma e recebe/movimenta o
crédito.\
**Modalidades divulgadas pela CAIXA:** crédito em conta indicada (CAIXA
ou outra instituição via TED); crédito em conta CAIXA identificada
automaticamente; crédito em Poupança Social Digital CAIXA, movimentada
pelo CAIXA Tem; ou saque nos canais presenciais/bancários previstos.\
**Evidências:** extrato bancário, extrato CAIXA Tem, comprovante de
saque, Cartão Social e senha, ou registro de biometria previamente
cadastrada.\
**Prazo:** a primeira parcela do trabalhador formal é disponibilizada 30
dias contados da data do requerimento; as parcelas subsequentes, a cada
30 dias contados da emissão da parcela anterior. A parcela permanece
disponível por 67 dias, conforme art. 21 da Resolução 957.\
**Fail point potencial:** crédito em conta não reconhecida pelo
trabalhador, impossibilidade de acesso à conta digital ou parcela não
sacada dentro do prazo. A existência de três modalidades de crédito é
comprovada; a frequência desses problemas não é. (O1, O2, O3.)

------------------------------------------------------------------------

# PARTE IV --- Service Blueprint AS-IS

## 4.1 Critério de leitura

-   **Ação do cidadão:** aquilo que o trabalhador faz.
-   **Frontstage:** aquilo que o cidadão vê ou ouve diretamente do canal
    ou prestador.
-   **Backstage:** atividade do prestador que o cidadão não vê.
-   **Suporte:** sistemas, bases e unidades que apoiam o serviço sem
    contato direto com o cidadão.
-   Cada etapa identifica o canal responsável. Ações de empregador, MTE,
    CAIXA e rede SINE não são agrupadas sob um único "frontstage CAIXA".
    (B1, B2.)

  ------------------------------------------------------------------------------------------------------------------------------------------
  Etapa                        Evidências físicas para o Ação do cidadão   Frontstage --- canal  Backstage --- atividade   Suporte
                               cidadão                                     e interação visível   não visível               
  ---------------------------- ------------------------- ----------------- --------------------- ------------------------- -----------------
  1\. Dispensa e formulário    TRCT;                     Recebe e guarda   Empregador entrega    Empregador transmite      Empregador Web;
                               formulário/Requerimento   os documentos     formulário e informa  dados ao MTE no           eSocial; CNIS;
                               do Seguro-Desemprego;                       a dispensa            Empregador Web            MTE; Dataprev;
                               número do requerimento                                                                      normas

  2\. Busca de informação      Páginas do gov.br, MTE e  Verifica          Sites oficiais, app   Atualização e publicação  Portais
                               CAIXA; orientações        requisitos, prazo Carteira de Trabalho  das orientações           institucionais;
                               consultadas               e canal           Digital e atendimento                           Carta de
                                                                           presencial                                      Serviços; base
                                                                                                                           normativa

  3\. Solicitação              Tela de solicitação;      Solicita o        Serviço digital MTE   Sistema verifica          Empregador Web;
                               confirmação/protocolo;    benefício no      ou servidor da        requisitos e dados;       CNIS; eSocial;
                               número do requerimento    gov.br/CTPS       SRT/SINE recebe a     processamento da          sistemas do
                                                         Digital ou        solicitação           habilitação               MTE/Dataprev
                                                         presencialmente                                                   

  4\.                          Tela de status;           Consulta          gov.br e Carteira de  Sistema gera              MTE; Dataprev;
  Acompanhamento/notificação   notificação digital;      andamento e toma  Trabalho Digital      decisão/notificação e     bases de dados;
                               exigência/indeferimento   ciência de        exibem                atualiza o processo       regras da Res.
                                                         exigências        status/notificações                             957

  5\. Ligação/URA              Chamada telefônica;       Liga para 0800    CAIXA Cidadão:        Roteamento e consulta     Plataforma de
                               mensagem eletrônica ou    726 0207 e navega eletrônico 24/7.      automática, se houver;    telefonia CAIXA;
                               gravação, se existente    no atendimento    Conteúdo e árvore da  detalhes não documentados cadastro e
                                                         eletrônico        URA não verificados                             sistemas não
                                                                                                                           identificados

  6\. Atendimento humano       Conversa telefônica;      Expõe dúvida e    Atendente humano      Consulta a telas e        Sistemas CAIXA;
                               eventual número de        fornece dados     CAIXA, nos horários   sistemas internos;        eventuais
                               protocolo ou confirmação  solicitados       publicados            abertura de               interfaces com
                               --- a verificar                                                   protocolo/transferência   MTE/Dataprev ---
                                                                                                 --- hipóteses             não comprovadas

  7\. Correção/recurso         Protocolo de recurso;     Corrige dados,    gov.br/CTPS Digital   MTE analisa e julga       CGSAP/unidades
                               documentos; notificação   cumpre exigência  ou atendimento        recurso em única          competentes;
                               da decisão                ou recorre        presencial SRT/SINE   instância                 Dataprev; bases
                                                                                                                           CNIS/eSocial;
                                                                                                                           normas

  8\. Pagamento                Extrato bancário; CAIXA   Recebe, movimenta App CAIXA Tem, conta  CAIXA executa o crédito e FAT; MTE; CAIXA;
                               Tem; comprovante de       ou saca a parcela bancária, caixas      reporta informações de    contrato nº
                               saque; Cartão                               eletrônicos,          pagamento                 07/2026; sistemas
                               Social/biometria                            lotéricas, CAIXA Aqui                           de pagamento
                                                                           e agência                                       
  ------------------------------------------------------------------------------------------------------------------------------------------

## 4.2 Linhas de interação e visibilidade

1.  **Linha de interação:** entre a ação do trabalhador e o frontstage
    do canal correspondente. O trabalhador interage com o empregador na
    etapa 1, com MTE/gov.br/SINE nas etapas 2--4 e 7, e com a CAIXA nas
    etapas 5--6 e 8.
2.  **Linha de visibilidade:** separa o frontstage da atividade interna.
    A consulta a sistemas pelo atendente, caso exista, é backstage, não
    frontstage.
3.  **Linha interna:** separa backstage dos processos de suporte, como
    bases de dados, infraestrutura Dataprev, Empregador Web, eSocial,
    CNIS, FAT e contrato de pagamento.

------------------------------------------------------------------------

# PARTE V --- Fail points e riscos de experiência

## 5.1 Escala de gravidade e confiança

**Gravidade** - **Crítica:** pode comprometer o acesso ao benefício ou
ocasionar perda da janela regulamentar. - **Alta:** pode impedir ou
atrasar significativamente o recebimento, ou exigir múltiplas
interações. - **Média:** causa retrabalho, dúvida ou deslocamento
adicional, sem evidência de perda do direito. - **Baixa:** desconforto
ou esforço adicional com impacto limitado.

**Confiança da evidência** - **Alta:** norma vigente, documento oficial
ou dado administrativo diretamente aplicável. - **Média:** auditoria
oficial ou fonte institucional que comprova o problema, mas em outro
canal/escopo. - **Baixa:** inferência plausível ou hipótese sem
comprovação direta. - **Não avaliada:** ponto que depende de observação,
entrevista ou documento interno.

## 5.2 Matriz de fail points

  --------------------------------------------------------------------------------------------------
  ID          Fail point      Etapa/camada           Gravidade     Confiança     Evidência e limite
  ----------- --------------- ---------------------- ------------- ------------- -------------------
  FP1         Trabalhador não 3 --- ação do cidadão  **Crítica**   Alta          Res. 957, art. 41.
              solicita dentro                                                    O prazo
              da janela do 7º                                                    regulamentar está
              ao 120º dia                                                        comprovado;
                                                                                 consequência
                                                                                 administrativa pode
                                                                                 comprometer o
                                                                                 pedido daquela
                                                                                 dispensa. (I2, O3)

  FP2         Dados           1/3 --- backstage e    Alta          Alta para     TCU 1.621/2026
              divergentes     suporte                              serviço       descreve
              entre                                                digital MTE;  duplicidade e
              Empregador Web                                       baixa para    divergências no
              e eSocial/CNIS                                       reflexo       fluxo digital. Não
              podem bloquear                                       específico no prova acesso ou
              ou atrasar a                                         0800          falha de sistemas
              habilitação                                                        do 0800. (F8, O3)

  FP3         Cidadão não     4 --- frontstage       Alta          Média/alta    TCU constatou
              compreende o    digital                                            comunicação
              motivo da                                                          insuficiente no
              pendência,                                                         serviço digital do
              indeferimento                                                      MTE. Não atribuir à
              ou valor                                                           URA CAIXA. (F8, O3)

  FP4         Notificação     4 ---                  Alta          Média         Res. 957, art. 8º,
              digital não é   suporte/notificação                                permite notificação
              percebida pelo                                                     exclusivamente
              trabalhador                                                        digital mediante
                                                                                 anuência e
                                                                                 cadastro; art. 27,
                                                                                 §4º, prevê
                                                                                 presunção de
                                                                                 ciência após cinco
                                                                                 dias. O não acesso
                                                                                 é hipótese de
                                                                                 experiência, não
                                                                                 dado de incidência.
                                                                                 (I4, O3)

  FP5         URA não oferece 5 --- frontstage CAIXA Média         Não avaliada  Árvore da URA não
              orientação                                                         localizada; não se
              suficiente ou                                                      pode afirmar
              caminho para                                                       insuficiência sem
              atendimento                                                        teste/registro.
              humano                                                             Manter como
                                                                                 pergunta P1, não
                                                                                 como achado. (L2,
                                                                                 P1)

  FP6         Atendimento     5/6 --- frontstage     Média         Alta          Horários publicados
              humano          CAIXA                                              pela CAIXA:
              indisponível                                                       eletrônico 24/7;
              fora do horário                                                    humano seg--sex
              publicado                                                          8h--21h e sáb
                                                                                 10h--16h. Não se
                                                                                 presume que toda
                                                                                 demanda exija
                                                                                 humano. (F6)

  FP7         Trabalhador é   6/7 --- frontstage     Alta          Média para    TCU descreveu
              encaminhado                                          canais        encaminhamento
              entre CAIXA,                                         MTE/SINE;     entre canais do
              MTE e SINE sem                                       baixa para    serviço
              resolução                                            0800          digital/rede SINE.
                                                                                 Para o 0800 é
                                                                                 inferência por
                                                                                 analogia, a
                                                                                 validar. (F8, O3)

  FP8         Recurso demora  7 --- backstage MTE    Alta          Média/alta    TCU: em 2025,
              e tem prazo de                                                     479.226 recursos
              análise                                                            analisados; 24%
              imprevisível                                                       concluídos em prazo
                                                                                 superior a 30 dias.
                                                                                 Auditoria se refere
                                                                                 ao MTE, não à
                                                                                 CAIXA. (F8, O3)

  FP9         Informação      2/5 --- frontstage     Média         Alta quanto à FAQ CAIXA lista
              contraditória   informacional                        divergência   0800 para consulta
              sobre o 0800                                         documental    de liberação de
              ser canal de                                                       parcela; páginas de
              requerimento                                                       requerimento
                                                                                 indicam gov.br,
                                                                                 CTPS Digital e
                                                                                 atendimento
                                                                                 presencial. Não há
                                                                                 prova de que a
                                                                                 ligação formalize
                                                                                 pedido. (I3, P6)

  FP10        Trabalhador não 8 --- suporte de       Média         Baixa         As modalidades de
              reconhece onde  pagamento                                          pagamento estão
              o crédito foi                                                      comprovadas pela
              realizado ou                                                       CAIXA; frequência
              não consegue                                                       de confusão,
              movimentá-lo                                                       bloqueio ou conta
                                                                                 desconhecida não
                                                                                 foi encontrada.
                                                                                 (O1, O3)

  FP11        Contrato de     5/6 ---                Média         Alta quanto   Contrato 07/2026
              pagamento não   governança/backstage                 ao objeto do  tem objeto de
              esclarece                                            Contrato      operacionalização
              obrigação do                                         07/2026; não  de pagamentos. Não
              0800                                                 avaliada      se identificou nele
                                                                   quanto a      objeto específico
                                                                   outro         de atendimento
                                                                   instrumento   telefônico. (F11,
                                                                                 P3)
  --------------------------------------------------------------------------------------------------

**Correção de método:** FP5 não é apresentado como falha constatada; é
uma hipótese de teste. FP7 não é imputado à CAIXA, pois a fonte do TCU
trata dos canais do MTE e da rede SINE. A gravidade de FP1 é crítica
porque a janela de solicitação está expressamente definida na norma.
(B3, I2.)

------------------------------------------------------------------------

# PARTE VI --- Matriz normativa e contratual

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Norma/instrumento   Dispositivo    Regra relevante                     Aplicação ao         Link oficial
                                                                         blueprint            
  ------------------- -------------- ----------------------------------- -------------------- ---------------------------------------------------------------------------------------------------------------------------
  Lei nº 7.998/1990   Art. 2º        Finalidade de assistência           Fundamento do        https://www.planalto.gov.br/ccivil_03/leis/l7998compilado.htm
                                     financeira temporária ao            benefício.           
                                     trabalhador desempregado dispensado                      
                                     sem justa causa.                                         

  Lei nº 7.998/1990   Art. 3º        Define requisitos de elegibilidade, Habilitação do       https://www.planalto.gov.br/ccivil_03/leis/l7998compilado.htm
                                     incluindo períodos mínimos de       trabalhador formal.  
                                     salário e demais condições legais.                       

  Lei nº 7.998/1990   Art. 4º        Benefício por período máximo        Duração/quantidade   https://www.planalto.gov.br/ccivil_03/leis/l7998compilado.htm
                                     variável de três a cinco meses,     de parcelas.         
                                     conforme critérios do CODEFAT.                           

  Lei nº 7.998/1990   Art. 5º        Define a metodologia legal de       Cálculo do valor.    https://www.planalto.gov.br/ccivil_03/leis/l7998compilado.htm
                                     cálculo do valor, com atualização                        
                                     regulamentar das faixas.                                 

  Lei nº 7.998/1990   Art. 15        "Compete aos Bancos Oficiais        Base legal da        https://www.planalto.gov.br/ccivil_03/leis/l7998compilado.htm
                                     Federais o pagamento das despesas   atuação da CAIXA     
                                     relativas ao Programa do            como agente pagador, 
                                     Seguro-Desemprego".                 complementada pela   
                                                                         Res. 957.            

  Resolução CODEFAT   Arts. 4º--8º   Aferição automática dos requisitos; Solicitação,         https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf
  nº 957/2022, texto                 requerimento pelo trabalhador;      processamento,       
  consolidado                        alternativa presencial;             acompanhamento e     
  consultado em                      notificações digitais facultativas  notificação.         
  04/12/2026                         condicionadas à anuência/cadastro.                       

  Resolução CODEFAT   Arts. 12 e     Disponibilização da primeira        Pagamento e          https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf
  nº 957/2022         17--21         parcela em 30 dias do requerimento  recebimento.         
                                     formal; parcelas subsequentes a                          
                                     cada 30 dias; valor; formas de                           
                                     pagamento; disponibilidade por 67                        
                                     dias.                                                    

  Resolução CODEFAT   Arts. 27--31   Recurso para indeferimento, valor,  Caminho de           https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf
  nº 957/2022                        suspensão ou cancelamento; prazo de exceção/recurso.     
                                     120 dias da notificação; julgamento                      
                                     em única instância pela Secretaria                       
                                     de Trabalho; resultado digital.                          

  Resolução CODEFAT   Arts. 40--42   Empregador transmite dados no       Dispensa, emissão do https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf
  nº 957/2022                        Empregador Web com certificado      formulário e         
                                     ICP-Brasil e entrega formulário;    solicitação.         
                                     trabalhador requer entre 7º e 120º                       
                                     dia.                                                     

  Resolução CODEFAT   Arts. 64--66   FAT transfere recursos ao agente    Pagamento e relação  https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf
  nº 957/2022                        pagador; CAIXA é agente pagador;    contratual           
                                     documentos de pagamento e serviços  MTE--CAIXA.          
                                     bancários são tratados nos termos                        
                                     do contrato com o MTE.                                   

  Lei nº 9.784/1999   Arts. 56 e 59  Art. 56: cabe recurso               Aplicação apenas     https://www.planalto.gov.br/ccivil_03/leis/l9784.htm
                                     administrativo. Art. 59: prazo      subsidiária quando   
                                     geral de dez dias, salvo norma      compatível e não     
                                     específica; prazo geral de decisão  houver regra         
                                     de 30 dias, salvo norma específica. própria. A Res. 957  
                                                                         prevê prazo          
                                                                         específico de 120    
                                                                         dias para recurso.   

  Lei nº 9.784/1999   Art. 49 e 69   Art. 49: prazo de 30 dias para      Referência para      https://www.planalto.gov.br/ccivil_03/leis/l9784.htm
                                     decisão após concluída a instrução, prazos decisórios e  
                                     prorrogável motivadamente; art. 69: aplicação            
                                     processos específicos seguem sua    subsidiária; não     
                                     lei própria, com aplicação          substitui o prazo    
                                     subsidiária da Lei 9.784.           específico da Res.   
                                                                         957.                 

  Lei nº 13.460/2017  Arts. 5º e 6º  Art. 5º, VI e VII: cumprimento de   Qualidade,           https://www.planalto.gov.br/ccivil_03/\_ato2015-2018/2017/lei/l13460.htm
                                     prazos/normas e                     transparência e      
                                     definição/publicidade/observância   atendimento ao       
                                     de horários. Art. 6º: direitos      usuário.             
                                     básicos do usuário.                                      

  Lei nº 14.129/2021  Art. 3º, XVI;  Art. 3º, XVI: permanência da        Acesso para pessoas  https://www.planalto.gov.br/ccivil_03/\_ato2019-2022/2021/lei/l14129.htm
                      art. 14        possibilidade de atendimento        com barreiras        
                                     presencial. Art. 14: serviço        digitais.            
                                     digital sem prejuízo do direito ao                       
                                     atendimento presencial.                                  

  Lei nº 14.075/2020  Disposições    Autoriza e disciplina a conta do    Modalidade de        https://www.planalto.gov.br/ccivil_03/\_ato2019-2022/2020/lei/l14075.htm
                      sobre Poupança tipo Poupança Social Digital para   crédito e            
                      Social Digital pagamentos de benefícios sociais,   movimentação pelo    
                                     nos termos legais.                  CAIXA Tem.           

  Lei nº 13.709/2018  Art. 7º, III   Tratamento de dados pessoais pela   Compartilhamento de  https://www.planalto.gov.br/ccivil_03/\_ato2015-2018/2018/lei/l13709.htm
  (LGPD)                             administração pública para execução dados para execução  
                                     de políticas públicas previstas em  do benefício; não    
                                     leis/regulamentos ou respaldadas em identifica,          
                                     contratos, convênios ou             isoladamente,        
                                     instrumentos congêneres.            controlador de cada  
                                                                         operação.            

  Lei nº 14.600/2023  Disposições de Reorganiza a estrutura ministerial  Denominação atual:   https://www.planalto.gov.br/ccivil_03/\_ato2023-2026/2023/lei/l14600.htm
                      organização    e revoga dispositivos da Lei        MTE; MTP apenas em   
                      ministerial    14.261/2021 que criara o MTP.       contexto histórico   
                                                                         ou em texto de norma 
                                                                         ainda não            
                                                                         atualizado.          

  Decreto nº          Revogado       Regulamentava o SAC no âmbito de    Não pode ser         https://www.planalto.gov.br/ccivil_03/\_ato2019-2022/2022/decreto/d11034.htm
  11.034/2022                        fornecedores de serviços regulados  apresentado como     
                                     pelo Poder Executivo federal. Foi   norma vigente em     
                                     revogado pelo Decreto nº            04/12/2026.          
                                     13.135/2026.                                             

  Decreto nº          Arts. 1º e     Novo regulamento do SAC nas         Aplicabilidade ao    https://www.planalto.gov.br/ccivil_03/\_ato2023-2026/2026/decreto/d13135.htm
  13.135/2026         24--25         relações de consumo; revoga o       0800 no contexto de  
                                     Decreto 11.034/2022; vigência 20    benefício público    
                                     dias após publicação no DOU de      permanece questão    
                                     13/10/2026.                         interpretativa P7.   

  Contrato MTE--CAIXA Cláusulas 1ª,  Objeto: operacionalização dos       Confirma relação     https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf
  nº 07/2026          2ª e 5ª        pagamentos; vigência de cinco anos; contratual para      
                                     estimativa de 170.366.759 parcelas  pagamento, não prova 
                                     a R\$ 2,25; valor estimado de R\$   obrigação de operar  
                                     383.325.207,75.                     o 0800.              
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## 6.1 Transcrições curtas dos dispositivos centrais

-   **Lei 7.998/1990, art. 3º:** "Terá direito à percepção do
    seguro-desemprego o trabalhador dispensado sem justa causa que
    comprove".
-   **Lei 7.998/1990, art. 4º:** o benefício será concedido por período
    máximo variável de "3 (três) a 5 (cinco) meses".
-   **Lei 7.998/1990, art. 15:** "Compete aos Bancos Oficiais Federais o
    pagamento" das despesas do programa.
-   **Res. 957/2022, art. 5º:** o trabalhador deverá se cadastrar no
    portal gov.br ou usar o aplicativo Carteira de Trabalho Digital; o
    §2º permite requerimento presencial na impossibilidade de uso das
    plataformas digitais.
-   **Res. 957/2022, art. 8º:** as notificações "poderão ser realizadas
    exclusivamente por meio digital", mediante anuência e cadastro.
-   **Res. 957/2022, art. 27, §2º:** recurso em "cento e vinte dias
    contados da notificação".
-   **Res. 957/2022, art. 28:** recursos serão julgados "em única
    instância pela Secretaria de Trabalho".
-   **Res. 957/2022, art. 40, §1º:** transmissão pelo empregador
    "exclusivamente por meio eletrônico no portal 'empregador web'", com
    certificado ICP-Brasil.
-   **Res. 957/2022, art. 41:** requerimento do "sétimo até o centésimo
    vigésimo dia".
-   **Res. 957/2022, art. 64, §1º:** "A Caixa Econômica Federal é o
    agente pagador".
-   **Lei 9.784/1999, art. 69:** processos específicos seguem sua lei
    própria, aplicando-se a Lei 9.784 apenas subsidiariamente.
-   **Lei 13.460/2017, art. 5º, VI e VII:** "cumprimento de prazos e
    normas procedimentais" e "definição, publicidade e observância de
    horários".
-   **Lei 14.129/2021, art. 14:** prestação digital sem prejuízo do
    "direito do cidadão a atendimento presencial".

**Correções normativas (F2--F7, L5):** art. 20 da Lei 7.998/1990 não é
regra de recurso; art. 11 trata de receitas do FAT; art. 3º trata dos
requisitos; art. 4º da duração; art. 5º do valor; art. 15 do pagamento
pelos bancos oficiais. A regra específica de recurso está nos arts.
27--31 da Res. 957. A Lei 9.784 é lei, não decreto. O Decreto
11.034/2022 está revogado em 04/12/2026 pelo Decreto 13.135/2026. A
Portaria MTE 1.013/2015 não fundamenta a relação atual MTE--CAIXA para
pagamento do Seguro-Desemprego e deve ser retirada dessa matriz.

------------------------------------------------------------------------

# PARTE VII --- Tempos, prazos e dados quantitativos

## 7.1 Prazos normativos e operacionais

  ------------------------------------------------------------------------
  Marco                   Prazo/regra             Fonte e interpretação
  ----------------------- ----------------------- ------------------------
  Requerimento do         Do 7º ao 120º dia       Res. 957, art. 41. Prazo
  trabalhador formal      contado da data         de alta criticidade para
                          subsequente à dispensa  acesso ao benefício.

  Primeira parcela        30 dias contados da     Res. 957, art. 12, I.
                          data do requerimento    Não confundir com prazo
                                                  de análise interna ou
                                                  SLA do 0800.

  Parcelas subsequentes   A cada 30 dias contados Res. 957, art. 12,
                          da emissão da parcela   parágrafo único.
                          anterior                

  Disponibilidade para    67 dias a contar da     Res. 957, art. 21. Após
  saque                   disponibilização        esse prazo, a parcela é
                                                  devolvida ao FAT; há
                                                  previsão de reemissão
                                                  conforme art. 21, §2º.

  Recurso administrativo  120 dias contados da    Res. 957, art. 27, §2º.
                          notificação             É regra específica,
                                                  prevalecendo sobre o
                                                  prazo geral de 10 dias
                                                  do art. 59 da Lei 9.784.

  Novo recurso após       30 dias contados da     Res. 957, art. 28, §2º.
  decisão que aponta      notificação, na         
  elemento ausente        hipótese do art. 28,    
                          §2º                     

  Julgamento do recurso   Única instância pela    Res. 957, art. 28. Não é
                          Secretaria de Trabalho  competência do CODEFAT
                                                  nem da CAIXA.

  Prazo geral de decisão  30 dias após concluída  Lei 9.784, art. 49;
  administrativa          a instrução,            aplicação subsidiária,
                          prorrogável por igual   nos termos do art. 69, e
                          período com motivação   sem afastar regras
                          expressa                específicas. O TCU
                                                  apontou
                                                  descumprimentos/demora
                                                  em recursos do serviço
                                                  digital.

  Atendimento eletrônico  24 horas por dia, 7     Página oficial CAIXA.
  CAIXA 0800              dias por semana         

  Atendimento humano      Segunda a sexta,        Página oficial CAIXA.
  CAIXA 0800              8h--21h; sábado,        
                          10h--16h                
  ------------------------------------------------------------------------

## 7.2 Volumes e métricas verificáveis

  -----------------------------------------------------------------------------
  Indicador                           Valor Período/escopo    Fonte e
                                                              observação
  ------------------- --------------------- ----------------- -----------------
  Requerimentos do            **7.448.070** Ano-calendário    Soma dos 12
  Seguro-Desemprego                         2024              valores mensais
  formal                                                      publicados pelo
                                                              MTE na BGSD; o
                                                              TCU também
                                                              registra
                                                              aproximadamente
                                                              7,4 milhões de
                                                              requerimentos em
                                                              2024.

  Requerimentos em              **648.165** Trabalhador       Boletim IJSN com
  setembro de 2025                          formal, Brasil    dados BGSD/MTE.

  Requerimentos via               **80,6%** Trabalhador       Boletim IJSN; web
  web em setembro de                        formal, Brasil    inclui Portal
  2025                                                        gov.br e Carteira
                                                              de Trabalho
                                                              Digital.

  Recursos analisados           **479.226** Ano de 2025       TCU, Acórdão
                                                              1.621/2026.

  Recursos concluídos     **24% (113.809)** Ano de 2025       TCU, Acórdão
  em mais de 30 dias                                          1.621/2026. Dado
                                                              referente ao
                                                              processo de
                                                              recursos do MTE,
                                                              não ao 0800
                                                              CAIXA.

  Parcelas previstas        **170.366.759** Estimativa para   Contrato
  no Contrato CAIXA                         60 meses          MTE--CAIXA nº
  nº 07/2026                                                  07/2026. É
                                                              estimativa
                                                              contratual, não
                                                              quantidade
                                                              efetivamente
                                                              paga.

  Valor unitário               **R\$ 2,25** Por parcela       Contrato nº
  previsto no                               processada/paga   07/2026.
  contrato                                  conforme contrato 

  Valor total                         **R\$ Cinco anos        Contrato nº
  estimado do              383.325.207,75**                   07/2026.
  contrato                                                    

  Chamadas no 0800       **Não localizado** ---               Não foi
  por motivo                                                  encontrada
  Seguro-Desemprego                                           estatística
                                                              pública
                                                              segmentada.

  TMA/TME, abandono,    **Não localizados** ---               Necessário
  transferência e                                             solicitar à CAIXA
  recontato do 0800                                           ou validar em
                                                              entrevista.

  Reclamações         **Não quantificadas** ---               Não usar
  específicas do 0800                                         "dezenas" ou
  sobre                                                       outro número sem
  Seguro-Desemprego                                           extração
                                                              verificável e
                                                              critério de
                                                              busca.
  -----------------------------------------------------------------------------

**Correção F10/L3:** a v1 subestimou o volume de requerimentos e citou
parcelas pagas sem base. O dado oficial do MTE para 2024, reproduzido
pelo TCU, é de aproximadamente 7,4 milhões de requerimentos de
trabalhador formal; a soma da série mensal da BGSD consultada resulta em
7.448.070. O volume contratual de 170,36 milhões de parcelas em cinco
anos é previsão, não execução. Não se converte estimativa de
requerimentos em número de ligações. Também foram removidos os números
sem fonte sobre chamadas diárias, operadores, empresas terceirizadas e
manifestações.

------------------------------------------------------------------------

# PARTE VIII --- Resolução das pendências P1--P7

  -------------------------------------------------------------------------------------
  Pendência                Situação em       O que foi possível   O que ainda precisa
                           04/12/2026        estabelecer          ser validado
  ------------------------ ----------------- -------------------- ---------------------
  **P1 --- Árvore da URA** **Aberta**        A CAIXA confirma     Árvore atual, opções
                                             atendimento          específicas, frases,
                                             eletrônico 24/7 e    autenticação,
                                             humano em horários   transbordo, protocolo
                                             publicados.          e consultas
                                                                  automatizadas.
                                                                  Validar por ligação
                                                                  de teste autorizada,
                                                                  gravação
                                                                  institucional ou
                                                                  manual da CAIXA.

  **P2 --- Vínculo dos     **Aberta**        A página da CAIXA    Se os atendentes são
  atendentes**                               confirma atendimento empregados CAIXA,
                                             humano, mas não      terceirizados ou
                                             informa vínculo      composição mista;
                                             funcional.           empresa, contrato,
                                                                  unidade gestora e
                                                                  fiscalização.
                                                                  Removidos nomes de
                                                                  empresas não
                                                                  comprovados.

  **P3 --- Integração      **Parcialmente    Contrato 07/2026     Se o contrato/termo
  CAIXA--MTE--Dataprev**   resolvida**       confirma contratação de referência inclui
                                             da CAIXA para        atendimento
                                             operacionalização    telefônico; se há
                                             dos pagamentos. TCU  instrumento separado
                                             confirma             para o 0800; quais
                                             participação da      sistemas o atendente
                                             Dataprev na          consulta; dados
                                             arquitetura e        exibidos;
                                             interlocução com o   APIs/interfaces;
                                             MTE no serviço       protocolo e limites
                                             digital.             de atuação. Não
                                                                  afirmar acesso direto
                                                                  à Dataprev.

  **P4 --- Volume e        **Parcialmente    Há dados oficiais de Solicitar à CAIXA
  motivos das ligações**   resolvida**       requerimentos e      chamadas recebidas,
                                             dados de recursos,   motivos, TMA/TME,
                                             mas não de chamadas  abandono,
                                             do 0800.             transferências,
                                                                  recontato e
                                                                  sazonalidade.

  **P5 --- Unidade         **Resolvida em    Organograma oficial  Confirmar
  responsável no MTE**     nível estrutural; 2026 identifica SPT, competências
                           atribuições finas DGB e CGSAP ---      regimentais
                           a confirmar**     Coordenação-Geral do detalhadas e
                                             Seguro-Desemprego,   distribuição interna
                                             Abono Salarial e     de análise, risco,
                                             Identificação        recurso e gestão de
                                             Profissional. A Res. sistemas. Atualizar a
                                             957 atribui          nomenclatura
                                             julgamento de        CGGB/SPPT histórica
                                             recursos à           para a estrutura
                                             Secretaria de        vigente.
                                             Trabalho.            

  **P6 --- O 0800 recebe   **Aberta ---      Página de FAQ CAIXA  Confirmar com a CAIXA
  requerimento?**          divergência       lista 0800 como      se a ligação pode
                           documental**      canal para consultar iniciar, registrar ou
                                             liberação de         apenas
                                             parcela; página de   orientar/consultar;
                                             requerimento CAIXA e se houver exceção,
                                             serviço gov.br       identificar o ato
                                             indicam gov.br, CTPS normativo e o
                                             Digital e            registro produzido.
                                             atendimento          
                                             presencial. A Res.   
                                             957, art. 5º, não    
                                             lista o 0800 como    
                                             canal de             
                                             requerimento.        

  **P7 --- Decreto SAC     **Aberta ---      O Decreto            Avaliar juridicamente
  aplicável ao 0800?**     atualização       11.034/2022 foi      se o atendimento do
                           normativa         revogado pelo        0800, quando prestado
                           realizada**       Decreto 13.135/2026, pela CAIXA como
                                             vigente após vacatio agente pagador de
                                             legis de 20 dias da  benefício público, se
                                             publicação em        enquadra como SAC em
                                             13/10/2026. O novo   relação de consumo ou
                                             decreto regula SAC   se prevalece o regime
                                             nas relações de      de serviço
                                             consumo.             público/contratual
                                                                  específico. Não
                                                                  presumir aplicação
                                                                  automática.
  -------------------------------------------------------------------------------------

------------------------------------------------------------------------

# PARTE IX --- Lacunas documentais e limites da pesquisa

1.  **URA e atendimento humano:** não foi localizada árvore pública da
    URA nem manual de operação do 0800 726 0207. Não há prova pública
    sobre menus, protocolo, autenticação, transbordo ou sistemas
    consultados.
2.  **Contrato do atendimento telefônico:** o Contrato MTE--CAIXA nº
    07/2026 trata de pagamentos. Não foi localizado instrumento que
    demonstre que o objeto do contrato inclui o 0800. A existência de
    contrato de pagamento não permite inferir obrigação de atendimento
    telefônico.
3.  **Vínculo dos atendentes:** não foi localizada fonte oficial que
    identifique se o pessoal do 0800 é empregado da CAIXA ou
    terceirizado. Nenhum fornecedor deve ser nomeado sem documento
    específico.
4.  **Integração tecnológica:** há evidência de sistemas do MTE e
    participação da Dataprev, mas não de que o atendente da CAIXA
    consulte diretamente Empregador Web, CNIS, eSocial ou sistemas
    Dataprev. A arquitetura de consulta do 0800 permanece não
    verificada.
5.  **Estatísticas telefônicas:** não foram localizados volume de
    chamadas, motivo de contato, tempo médio de espera, duração média,
    abandono, transferências e recontato segmentados para
    Seguro-Desemprego.
6.  **Base de conhecimento:** o TCU apontou falta de base única e
    atualizada para orientar canais do serviço digital e a rede SINE.
    Não há evidência de que a CAIXA utilize ou não essa base.
7.  **Protocolo e histórico:** não se sabe se toda ligação gera
    protocolo, se o trabalhador pode consultá-lo posteriormente ou se o
    atendimento fica vinculado ao número do requerimento.
8.  **Poupança Social Digital:** as formas de pagamento estão publicadas
    pela CAIXA; não há estatística de falhas de acesso, bloqueio ou
    desconhecimento do destino do crédito no universo de beneficiários
    do Seguro-Desemprego.
9.  **Aplicabilidade do regime SAC:** o Decreto 11.034/2022 não está
    vigente; o Decreto 13.135/2026 disciplina SAC nas relações de
    consumo. A incidência ao atendimento telefônico de benefício público
    prestado pela CAIXA requer interpretação jurídica.
10. **Cadeia de Valor 2019:** removida por anacronismo e ausência de
    fonte adequada. A estrutura atual deve ser descrita com base no
    organograma de 2026 do MTE.
11. **Modalidades fora do escopo:** o fluxo do trabalhador formal não
    deve ser generalizado para empregado doméstico, pescador artesanal,
    trabalhador resgatado ou bolsa de qualificação, cujas regras, prazos
    e canais podem divergir.
12. **Dados de 2024:** o número de 7.448.070 é a soma da série mensal da
    BGSD publicada pelo MTE e compatível com o registro aproximado do
    TCU. O número não representa ligações e não deve ser confundido com
    parcelas pagas.

------------------------------------------------------------------------

# PARTE X --- Perguntas para validação (*grill-me*)

1.  **URA atual:** ao ligar hoje para o 0800 726 0207, quais opções são
    apresentadas, em que ordem e em qual ponto aparece
    Seguro-Desemprego? Há opção de atendimento humano? (P1)
2.  **Atendimento eletrônico:** o que exatamente o sistema eletrônico
    informa sobre Seguro-Desemprego --- situação de parcela, data, conta
    de crédito ou outros dados? Gera protocolo? (P1)
3.  **Vínculo do atendente:** os atendentes do 0800 são empregados da
    CAIXA, terceirizados ou equipe mista? Qual contrato, unidade ou
    fornecedor sustenta a operação? (P2)
4.  **Autenticação:** quais dados são solicitados ao trabalhador antes
    da consulta --- CPF, NIS/PIS, número do requerimento, data de
    nascimento ou outros? (P1/P3)
5.  **Sistemas acessados:** quais telas e sistemas o atendente
    efetivamente consulta? Ele visualiza somente pagamento/liberação ou
    também o status de habilitação do MTE? (P3)
6.  **Motivos de impedimento:** o atendente vê o código e a causa
    específica do impedimento/indeferimento ou apenas uma mensagem
    genérica? Pode explicar o que o trabalhador deve corrigir? (P3)
7.  **Ação possível:** o atendente consegue abrir ocorrência, solicitar
    reprocessamento, registrar contestação, encaminhar demanda formal ou
    apenas orientar o cidadão? (P3)
8.  **Protocolo e rastreabilidade:** toda ligação humana gera protocolo?
    O cidadão recebe o número? É possível recuperar o histórico em
    ligação posterior? (P1/P3)
9.  **Requerimento por telefone:** o 0800 pode efetivamente iniciar ou
    registrar um requerimento de Seguro-Desemprego, ou apenas consultar
    parcelas e orientar? Existe procedimento excepcional documentado?
    (P6)
10. **Encaminhamento ao MTE/SINE:** em quais situações o atendente
    orienta o cidadão a procurar o 158, o gov.br, a Carteira de Trabalho
    Digital ou uma unidade presencial? Existe transferência assistida ou
    o usuário precisa reiniciar o contato? (P3/P6)
11. **Horários e fila:** o atendimento humano funciona exatamente nos
    horários publicados? Há diferenças em feriados? Quais são TME, TMA,
    abandono e taxa de transferência? (P4)
12. **Base de conhecimento:** a CAIXA utiliza base de conhecimento
    compartilhada com MTE/SINE? Como são atualizadas orientações quando
    há alteração normativa ou de sistema? (P3)
13. **Pagamento:** quais problemas de pagamento mais geram ligações ---
    conta não localizada, Poupança Social Digital, CAIXA Tem, Cartão
    Social, biometria, parcela devolvida ou atraso? Há classificação
    estatística? (P4)
14. **Contrato:** o Termo de Referência do Contrato 07/2026 ou outro
    instrumento define obrigação de atendimento ao cidadão, indicadores,
    canais, horários ou relatórios de call center? (P3/P7)
15. **Regime SAC:** a CAIXA ou o MTE possuem parecer jurídico sobre a
    aplicação do Decreto 13.135/2026 ao 0800 726 0207, considerando que
    o canal atende beneficiários de política pública e não
    necessariamente consumidores de serviço contratado? (P7)

------------------------------------------------------------------------

# Fontes e referências

**Acesso a todas as fontes: 04/12/2026.**

## Legislação e normas

1.  Lei nº 7.998/1990, texto compilado:
    https://www.planalto.gov.br/ccivil_03/leis/l7998compilado.htm
2.  Lei nº 9.784/1999:
    https://www.planalto.gov.br/ccivil_03/leis/l9784.htm
3.  Lei nº 13.460/2017:
    https://www.planalto.gov.br/ccivil_03/\_ato2015-2018/2017/lei/l13460.htm
4.  Lei nº 14.075/2020:
    https://www.planalto.gov.br/ccivil_03/\_ato2019-2022/2020/lei/l14075.htm
5.  Lei nº 14.129/2021:
    https://www.planalto.gov.br/ccivil_03/\_ato2019-2022/2021/lei/l14129.htm
6.  Lei nº 14.261/2021 (criação histórica do MTP):
    https://www.planalto.gov.br/ccivil_03/\_ato2019-2022/2021/lei/l14261.htm
7.  Lei nº 14.600/2023:
    https://www.planalto.gov.br/ccivil_03/\_ato2023-2026/2023/lei/l14600.htm
8.  Lei nº 13.709/2018 (LGPD):
    https://www.planalto.gov.br/ccivil_03/\_ato2015-2018/2018/lei/l13709.htm
9.  Resolução CODEFAT nº 957/2022, texto consolidado disponibilizado
    pelo Portal FAT:
    https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf
10. Decreto nº 11.034/2022 (revogado):
    https://www.planalto.gov.br/ccivil_03/\_ato2019-2022/2022/decreto/d11034.htm
11. Decreto nº 13.135/2026:
    https://www.planalto.gov.br/ccivil_03/\_ato2023-2026/2026/decreto/d13135.htm

## Controle e estrutura administrativa

12. TCU, Acórdão nº 1.621/2026-Plenário, processo TC 015.553/2025-6:
    https://pesquisa.apps.tcu.gov.br/documento/acordao-completo/%2A/NUMACORDAO%253A1621%2520ANOACORDAO%253A2026/DTRELEVANCIA%2520desc%252C%2520NUMACORDAOINT%2520desc%252C%2520COPIACOLEGIADO%2520desc/0
13. TCU, notícia do Acórdão 1.621/2026:
    https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais
14. MTE, organograma de 2026:
    https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/institucional/organograma/organograma_mte_dec-12-764_21_08_2026.pdf
15. MTE, Secretaria de Proteção ao Trabalhador:
    https://www.gov.br/trabalho-e-emprego/pt-br/composicao/quem-e-quem/secretaria-de-protecao-ao-trabalhador

## CAIXA, MTE e gov.br

16. CAIXA, canais de atendimento e horários:
    https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx
17. CAIXA, perguntas frequentes do Seguro-Desemprego:
    https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/paginas/default.aspx
18. CAIXA, perguntas frequentes sobre Poupança Social Digital no
    Seguro-Desemprego:
    https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes-poupanca-social-digital/Paginas/default.aspx
19. CAIXA, página do Seguro-Desemprego:
    https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/default.aspx
20. gov.br, serviço "Solicitar o Seguro-Desemprego":
    https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego
21. gov.br, Perguntas Frequentes --- Seguro-Desemprego:
    https://www.gov.br/pt-br/temas/perguntas-frequentes-seguro-desemprego

## Contrato e dados

22. MTE, Contrato nº 07/2026 com a CAIXA, processo SEI nº
    19965.202436/2025-28:
    https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf
23. MTE, apresentação BGSD com série mensal de requerimentos (jan/2024 a
    jan/2025):
    https://www.gov.br/trabalho-e-emprego/pt-br/assuntos/estatisticas-trabalho/novo-caged/2025/janeiro/apresentacao-janeiro-de-2025.pdf
24. IJSN, boletim Seguro-Desemprego --- setembro de 2025:
    https://ijsn.es.gov.br/Media/PublicacoesAnexos/boletins/Seguro_desemprego/Seguro%20Desemprego%20-%20Setembro%20de%202025.pdf

------------------------------------------------------------------------

## Quadro de rastreabilidade dos apontamentos da auditoria

  -----------------------------------------------------------------------
  Identificador                       Tratamento na V2
  ----------------------------------- -----------------------------------
  F1                                  Atualizada a denominação para MTE;
                                      MTP restrito a contexto histórico
                                      ou citação literal.

  F2                                  Corrigida a competência recursal:
                                      Res. 957, arts. 27--31; CODEFAT não
                                      julga recurso individual.

  F3                                  Corrigidos artigos: art. 3º
                                      requisitos; art. 4º duração; art.
                                      5º valor; art. 11 receitas do FAT.

  F4                                  Corrigida Lei 9.784/1999, arts. 49,
                                      56, 59 e 69; regra específica da
                                      Res. 957 prevalece.

  F5                                  Retirada Portaria MTE 1.013/2015
                                      como base da relação MTE--CAIXA;
                                      usados Lei 7.998, art. 15, e Res.
                                      957, art. 64, §1º.

  F6                                  Corrigidos horários: humano
                                      seg--sex 8h--21h e sáb 10h--16h;
                                      eletrônico 24/7.

  F7                                  Corrigida descrição do Decreto
                                      11.034 e atualizado seu status:
                                      revogado pelo Decreto 13.135/2026;
                                      aplicabilidade permanece P7.

  F8                                  TCU delimitado ao serviço digital
                                      MTE/rede SINE; nenhuma atribuição
                                      de achados ao 0800 CAIXA sem
                                      evidência.

  F9                                  Corrigidos nomes e conceitos;
                                      distinguido formulário entregue
                                      pelo empregador do DSD processado
                                      em lotes para o agente pagador.

  F10                                 Substituídos números sem fonte por
                                      série BGSD/TCU e estimativa
                                      contratual; chamadas telefônicas
                                      permanecem não localizadas.

  F11                                 Incluído Contrato MTE--CAIXA nº
                                      07/2026; seu objeto é pagamento,
                                      não prova operação do 0800.

  L1                                  URLs completas e data de acesso
                                      incluídas na seção de fontes.

  L2                                  Roteiros de URA removidos; menus e
                                      transbordos permanecem não
                                      verificados.

  L3                                  Removidos números de chamadas,
                                      operadores e nomes de empresas sem
                                      fonte.

  L4                                  Acesso do atendente a sistemas,
                                      autenticação e poderes marcados
                                      como hipóteses a validar.

  L5                                  Dispositivos normativos centrais
                                      transcritos em trechos curtos.

  I1                                  Solicitação atribuída corretamente
                                      ao trabalhador.

  I2                                  Escala explícita de gravidade e
                                      confiança; prazo de 120 dias
                                      classificado como crítico.

  I3                                  Divergência sobre o papel do 0800
                                      registrada em P6; sem afirmação
                                      conclusiva.

  I4                                  Art. 8º tratado como faculdade
                                      condicionada, não exclusividade
                                      obrigatória geral.

  O1                                  Incluídos Empregador Web,
                                      eSocial/CNIS, Dataprev, unidades
                                      gestoras, recursos, FAT e
                                      modalidades de pagamento.

  O2                                  Incluídas evidências visíveis ao
                                      cidadão; gravação e notas internas
                                      não tratadas como evidências do
                                      usuário.

  O3                                  Fail points adicionais ancorados em
                                      etapa, camada, gravidade e
                                      confiança.

  O4                                  Incluídos os normativos relevantes
                                      indicados na auditoria.

  O5                                  Estrutura atualizada com
                                      organograma MTE de 2026.

  B1                                  Frontstage/backstage/suporte
                                      separados por canal e etapa.

  B2                                  Etapas separadas; solicitação do
                                      trabalhador e pagamento ganharam
                                      etapas próprias.

  B3                                  Cada fail point vinculado a etapa,
                                      camada e tipo de evidência.

  P1--P7                              Tabela de pendências atualizada,
                                      com P5 substancialmente resolvida e
                                      P7 atualizada após o Decreto
                                      13.135/2026.
  -----------------------------------------------------------------------

**Nota metodológica final:** este documento é um blueprint AS-IS
documental. Onde a operação interna do 0800 não foi observada nem
comprovada por documento, ela aparece como hipótese ou pendência, e não
como descrição factual. A próxima etapa adequada é a sessão de
*grill-me* e, se possível, a validação da URA e dos procedimentos
internos com a CAIXA.
