# D — Diagrama AS-IS: atendimento ao Seguro-Desemprego pelo 0800 726 0207 da Caixa

> Derivado de `C_blueprint_asis.md`: as mesmas oito etapas, os mesmos atores por camada, as sete
> passagens entre organizações e os onze fail points. Decisões tomadas na sessão `/grill-me`
> (`C_grill_transcript.md`), respondida pelo Gemini por delegação do aluno.

## Como ler

| Elemento | Significado |
|---|---|
| Faixas (subgraphs) | As camadas do blueprint: ações do cidadão, frontstage, backstage e processos de suporte |
| `-->` linha cheia | Contato do cidadão com um ponto de atendimento, ou sequência da jornada |
| `-.->` linha pontilhada | Passagem de dado, de dinheiro ou de trabalho que o cidadão não vê |
| `==>` linha grossa | Desvio ou encaminhamento por falha: o cidadão é mandado a outro lugar sem a causa resolvida |
| `FP` no rótulo | Fail point da tabela da Parte C |
| `(H)` no rótulo | Hipótese: ninguém ligou para o 0800, e o que acontece dentro da ligação não foi observado |

## Diagrama da jornada

```mermaid
flowchart TB
  subgraph CID["Ações do cidadão: trabalhador formal dispensado sem justa causa"]
    direction LR
    E1["1. É dispensado e recebe o requerimento"]
    E2["2. Solicita o benefício"]
    E3["3. Aguarda e acompanha a liberação"]
    E4["4. Recebe as parcelas"]
    E5["5. Liga para o 0800 e passa pela URA"]
    E6["6. Fala com o atendente e é encaminhado"]
    E7["7. Procura os canais do MTE"]
    E8["8. Recorre e aguarda a decisão"]
  end

  subgraph FRONT["Frontstage: o que o cidadão vê ou ouve"]
    direction LR
    EMP["Empregador ou departamento pessoal"]
    APP["Portal gov.br e aplicativo Carteira de Trabalho Digital"]
    PAG["CAIXA Tem, terminais, lotéricas e agências da Caixa"]
    URA["URA do 0800 726 0207, 24 horas"]
    ATD["Atendente do 0800, em horário limitado"]
    C158["Operador da Central 158"]
    SINE["Atendente do Sine ou da SRT"]
  end

  subgraph BACK["Backstage: quem age sem ser visto"]
    direction LR
    CONT["Contador ou departamento pessoal transmite os dados"]
    GEST["Área gestora do MTE: Departamento de Gestão de Benefícios"]
    RETC["Retaguarda de pagamentos da Caixa"]
    JULG["Unidade do MTE que julga o recurso"]
  end

  subgraph SUP["Processos de suporte: sistemas, contrato e norma"]
    direction LR
    EW[("Empregador Web")]
    ES[("eSocial")]
    SSD[("Sistema do Seguro-Desemprego do MTE")]
    DTP[("Dataprev")]
    SPC[("Sistema de pagamentos da Caixa")]
    FAT[("FAT e CODEFAT: Res. 957")]
    CTR[("Contrato MTE-Caixa 07/2026")]
    FAQ[("Perguntas frequentes da Caixa")]
  end

  SAIDA(["Fim: parcelas recebidas"])
  JF(["Saída: Justiça Federal"])

  %% Caminho regular
  EMP -->|"entrega o requerimento"| E1
  E1 -->|"prazo de 7 a 120 dias; FP2: perda do prazo"| E2
  E2 -->|"solicita; FP3: sem meio digital, só presencial"| APP
  E2 -->|"solicita no posto"| SINE
  E2 --> E3
  E3 -->|"consulta valor, parcelas e datas"| APP
  E3 -->|"parcela liberada em 30 dias"| E4
  PAG -->|"crédito ou saque"| E4
  E4 --> SAIDA

  %% Desvio por falha
  E3 ==>|"desvio 1: parcela não liberada"| E5
  E4 ==>|"desvio 2: parcela devolvida ou em conta desconhecida"| E5
  E5 -->|"liga"| URA
  URA -->|"FP8: atendente só em horário limitado; transbordo (H)"| ATD
  E5 --> E6
  ATD -->|"informa a situação da parcela (H)"| E6
  E6 ==>|"FP9 central: orientado a procurar os canais do MTE"| E7
  E7 -->|"consulta"| APP
  E7 -->|"liga"| C158
  E7 -->|"agenda e comparece"| SINE
  C158 ==>|"FP10: orientações diferentes entre canais"| SINE
  E7 ==>|"sem solução"| E8
  E8 -->|"recurso em até 120 dias"| APP
  JULG -.->|"resultado no gov.br e no aplicativo; FP11: demora"| E8
  E8 -->|"recurso negado"| JF

  %% Passagens que o cidadão não vê
  EMP -.-> CONT
  CONT -.->|"passagem 1: dados do requerimento"| EW
  CONT -.->|"passagem 1: desligamento e salários; FP1: dupla digitação"| ES
  APP -.->|"passagem 2: solicitação"| SSD
  EW -.-> SSD
  ES -.-> SSD
  SSD -.->|"regras de habilitação; FP4: bloqueio por divergência"| GEST
  DTP -.->|"processa (inferência)"| SSD
  GEST -.->|"FP5: notificação digital presumida em 5 dias"| APP
  GEST -.->|"passagem 3: lotes semanais de parcelas"| RETC
  FAT -.->|"passagem 3: recursos para o pagamento"| RETC
  CTR -.->|"R$ 2,25 por parcela; telefone fora do objeto"| RETC
  RETC -.->|"valida CPF, nome e nascimento"| SPC
  SPC -.->|"passagem 4: disponibiliza a parcela"| PAG
  RETC -.->|"passagem 5: FP6: parcela devolvida por divergência cadastral"| GEST
  RETC -.->|"passagem 5: arquivo diário de pagamentos"| DTP
  RETC -.->|"passagem 5: FP7: não sacada em 67 dias"| FAT
  ATD -.->|"consulta (H)"| SPC
  FAQ -.->|"orientação publicada: concessão e valor, nos canais do MTE"| ATD
  C158 -.->|"consulta, sem base de conhecimento única"| SSD
  SINE -.->|"consulta, sem base de conhecimento única"| SSD
  APP -.->|"passagem 7: recurso"| JULG
```

## Relações em prosa (handoffs)

1. **Empregador → MTE (passagem 1).** O contador ou o departamento pessoal transmite os dados do
   requerimento ao Empregador Web e os eventos ao eSocial. A dupla digitação é o FP1 e a origem do
   FP4.
2. **Trabalhador → MTE (passagem 2).** O trabalhador solicita o benefício no gov.br, na Carteira de
   Trabalho Digital ou no Sine/SRT, entre o 7º e o 120º dia (FP2 e FP3).
3. **MTE → Caixa e FAT → Caixa (passagem 3).** A área gestora do MTE emite lotes semanais de
   parcelas; o FAT transfere os recursos; o Contrato nº 07/2026 remunera só o pagamento.
4. **Caixa → trabalhador (passagem 4).** Crédito em conta, CAIXA Tem, terminal, lotérica ou agência.
5. **Caixa → MTE, Dataprev e FAT (passagem 5).** A retaguarda da Caixa devolve ao MTE a parcela com
   divergência cadastral (FP6), envia à Dataprev o arquivo diário de pagamentos e devolve ao FAT a
   parcela não sacada em 67 dias (FP7).
6. **Caixa → trabalhador → MTE (passagem 6).** É a seta grossa do FP9. Não existe seta pontilhada
   entre o atendente do 0800 e a área gestora do MTE: o caso não é transferido, e o próprio
   trabalhador leva o problema ao aplicativo, à Central 158 ou ao Sine, onde pode receber
   orientações diferentes (FP10).
7. **Trabalhador → MTE → trabalhador (passagem 7).** O recurso entra pelo gov.br ou pelo
   aplicativo; a unidade do MTE que julga devolve o resultado pelos mesmos canais (FP11). Negado o
   recurso, a saída é a Justiça Federal, fora do blueprint.

## Limites do diagrama

- As relações marcadas com (H) não foram observadas: a árvore da URA, o transbordo para o atendente,
  o que o atendente consulta e o que ele diz.
- A ligação entre os desvios 1 e 2 e a decisão de ligar para o 0800 é inferência: não há dado
  público de volume nem de motivo das ligações.
