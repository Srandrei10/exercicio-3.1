# D — Diagrama AS-IS: atendimento ao Seguro-Desemprego pelo 0800 726 0207 da Caixa

> **Aluno:** Andrei Rodrigues · **Data:** 04/12/2026
> **Origem:** decisões de `C_grill_transcript.md` (formato definido na rodada 13) aplicadas em
> `C_blueprint_asis.md`.
> **Persona:** trabalhador formal com baixa autonomia digital (rodada 2).

**Legenda comum aos diagramas**

- `-->` passagem de uma etapa para outra, ou relação dentro de uma etapa;
- `-.->` entrada no 0800 (gatilhos A e B) ou fail point que ocorre na etapa;
- `==>` fail point que gera ligação ao 0800 (hipótese, rodada 10);
- **(H)** hipótese não verificada; **Pn** pendência de validação.

São dois diagramas: **D1**, o fluxo da jornada, e **D2**, o blueprint em camadas. Para ficar
legível, o D2 vem em duas partes: etapas 1 a 4 e etapas 5 a 8.

---

## D1 — Fluxo da jornada, entradas no 0800 e fail points

```mermaid
flowchart LR
    E1["1. Dispensa e recebimento<br/>do Requerimento"]
    E2["2. Busca de informação"]
    E3["3. Solicitação presencial<br/>no SINE ou na SRT"]
    E4["4. Espera do resultado<br/>frontstage vazio"]
    E5["5. Ligação ao 0800 726 0207<br/>e URA - árvore não verificada P1"]
    E6["6. Atendente da Caixa<br/>seg a sex 8h-21h, sáb 10h-16h"]
    E7["7. Correção com o empregador<br/>e/ou recurso"]
    E8["8. Recebimento das parcelas"]
    FIM(["Fim da jornada"])

    E1 -->|"Requerimento e TRCT em mãos"| E2
    E2 -->|"sabe onde e até quando pedir"| E3
    E3 -->|"pedido registrado"| E4
    E4 -->|"habilitado: parcela liberada"| E8
    E4 -.->|"gatilho A: pendência ou falta de notícia"| E5
    E8 -.->|"gatilho B: não acha o crédito"| E5
    E5 -->|"resolve e encerra (H)"| FIM
    E5 -->|"transborda, só no horário humano (H)"| E6
    E5 -->|"desiste e religa (H)"| E5
    E6 -->|"pagamento: Caixa resolve ou orienta"| E8
    E6 -->|"habilitação: encaminha ao gov.br ou ao SINE"| E7
    E7 -->|"dado corrigido ou recurso deferido"| E8
    E7 -->|"indeferimento mantido"| FIM
    E8 -->|"última parcela recebida"| FIM

    FP1{{"FP1 prazo de 120 dias perdido<br/>crítica"}}
    FP2{{"FP2 dado divergente<br/>Empregador Web x eSocial"}}
    FP3{{"FP3 não entende o motivo<br/>da decisão"}}
    FP4{{"FP4 não percebe a notificação<br/>crítica para a persona"}}
    FP5{{"FP5 URA não orienta<br/>nem transborda (H)"}}
    FP6{{"FP6 sem atendente fora<br/>do horário humano"}}
    FP7{{"FP7 encaminhado entre<br/>Caixa, MTE e SINE (H)"}}
    FP8{{"FP8 recurso demorado<br/>e imprevisível"}}
    FP9{{"FP9 página antiga da Caixa<br/>manda requerer em agência"}}
    FP10{{"FP10 não acha ou não movimenta<br/>o crédito (H)"}}
    FP12{{"FP12 recurso não corrige<br/>dado do empregador"}}

    FP1 -.->|"ocorre em"| E3
    FP2 -.->|"nasce em"| E1
    FP2 -.->|"trava a habilitação em"| E4
    FP3 -.->|"ocorre em"| E4
    FP4 -.->|"ocorre em"| E4
    FP5 -.->|"ocorre em"| E5
    FP6 -.->|"ocorre em"| E5
    FP7 -.->|"ocorre em"| E6
    FP8 -.->|"ocorre em"| E7
    FP9 -.->|"ocorre em"| E2
    FP10 -.->|"ocorre em"| E8
    FP12 -.->|"ocorre em"| E7

    FP2 ==>|"gera ligação ao 0800 (H)"| E5
    FP3 ==>|"gera ligação ao 0800 (H)"| E5
    FP4 ==>|"gera ligação ao 0800 (H)"| E5
    FP8 ==>|"gera ligação ao 0800 (H)"| E5
    FP9 ==>|"gera ligação ao 0800 (H)"| E5
    FP10 ==>|"gera ligação ao 0800 (H)"| E5
```

**Leitura do D1.** A jornada principal é 1 → 2 → 3 → 4 → 8. O 0800 entra por dois gatilhos: falta
de notícia ou pendência na etapa 4 (A) e problema com a parcela na etapa 8 (B). Na etapa 6 a
jornada se divide: problema de pagamento a Caixa resolve; impedimento de habilitação a Caixa não
decide, e o cidadão vai para a etapa 7. Seis fail points levam o cidadão ao telefone (setas
grossas); a tese é hipótese até que se obtenham os motivos de ligação (P4).

---

## D2 — Blueprint em camadas

Cada bloco é uma camada. As três linhas do blueprint aparecem nos rótulos das setas que as
atravessam:

- **linha de interação:** entre ações do cidadão e frontstage;
- **linha de visibilidade:** entre frontstage e backstage;
- **linha de interação interna:** entre backstage e suporte.

### D2, parte 1 — Etapas 1 a 4

```mermaid
flowchart TB
    subgraph EV["Evidências físicas"]
        EV1["Requerimento do Seguro-Desemprego<br/>e TRCT"]
        EV2["Páginas do gov.br e da Caixa<br/>e página antiga da Caixa"]
        EV3["Documento com foto, CPF e NIS"]
        EV4["Nenhuma - notificação<br/>fica na conta gov.br P8"]
    end
    subgraph AC["Ações do cidadão"]
        AC1["Recebe e guarda<br/>os documentos"]
        AC2["Procura onde e<br/>até quando pedir"]
        AC3["Pede o benefício<br/>no SINE ou na SRT"]
        AC4["Espera, sem acompanhar<br/>a conta gov.br"]
    end
    subgraph FR["Frontstage"]
        FR1["Empregador entrega<br/>o formulário"]
        FR2["Páginas do gov.br e da Caixa<br/>e balcão do SINE ou da SRT"]
        FR3["Atendente do SINE ou da SRT<br/>registra o pedido"]
        FR4["Vazio - o serviço não<br/>procura o cidadão"]
    end
    subgraph BK["Backstage"]
        BK1["Empregador transmite os dados<br/>no Empregador Web"]
        BK2["MTE e Caixa publicam<br/>orientações"]
        BK3["Sistema do MTE afere<br/>os requisitos"]
        BK4["MTE decide e disponibiliza<br/>a notificação"]
    end
    subgraph SU["Processos de suporte"]
        SU1["Empregador Web, eSocial,<br/>CNIS e Dataprev"]
        SU2["Res. 957, art. 5º"]
        SU3["Sistemas do MTE e Dataprev,<br/>Res. 957, art. 41"]
        SU4["Res. 957, arts. 8º e 27<br/>e conta gov.br"]
    end

    EV1 -->|"entregues ao cidadão"| AC1
    EV2 -->|"consultadas"| AC2
    EV3 -->|"apresentados"| AC3
    EV4 -->|"ausência de aviso"| AC4

    AC1 -->|"recebe - linha de interação"| FR1
    AC2 -->|"consulta - linha de interação"| FR2
    AC3 -->|"solicita - linha de interação"| FR3
    AC4 -->|"sem contato - linha de interação"| FR4

    FR1 -->|"comunica a dispensa - linha de visibilidade"| BK1
    FR2 -->|"reflete - linha de visibilidade"| BK2
    FR3 -->|"registra - linha de visibilidade"| BK3
    FR4 -->|"silêncio encobre - linha de visibilidade"| BK4

    BK1 -->|"usa - linha de interação interna"| SU1
    BK2 -->|"segue - linha de interação interna"| SU2
    BK3 -->|"consulta - linha de interação interna"| SU3
    BK4 -->|"aplica - linha de interação interna"| SU4

    AC1 -->|"etapa seguinte"| AC2
    AC2 -->|"etapa seguinte"| AC3
    AC3 -->|"etapa seguinte"| AC4
    BK1 -->|"dados de origem alimentam"| BK3
    BK3 -->|"resultado da aferição"| BK4
```

### D2, parte 2 — Etapas 5 a 8

```mermaid
flowchart TB
    subgraph EV["Evidências físicas"]
        EV5["A chamada e mensagens<br/>gravadas (H)"]
        EV6["A conversa e protocolo,<br/>se informado (H)"]
        EV7["Pedido de retificação, protocolo<br/>do recurso e notificação"]
        EV8["Aviso de crédito no CAIXA Tem,<br/>comprovante de saque"]
    end
    subgraph AC["Ações do cidadão"]
        AC5["Liga para o<br/>0800 726 0207"]
        AC6["Expõe o problema<br/>e informa os dados"]
        AC7["Pede correção ao empregador<br/>e/ou recorre em até 120 dias"]
        AC8["Procura o crédito,<br/>saca ou movimenta"]
    end
    subgraph FR["Frontstage"]
        FR5["URA 24h - árvore<br/>não verificada P1"]
        FR6["Atendente da Caixa<br/>no horário publicado"]
        FR7["Empregador e atendente<br/>do SINE ou da SRT"]
        FR8["CAIXA Tem, lotérica,<br/>agência ou CAIXA Aqui"]
    end
    subgraph BK["Backstage"]
        BK5["Roteamento e consultas<br/>automáticas (H)"]
        BK6["Consulta aos sistemas<br/>de pagamento (H) P3"]
        BK7["MTE - unidade julgadora<br/>a confirmar P5"]
        BK8["MTE emite DSD em lotes,<br/>Caixa credita e devolve arquivos"]
    end
    subgraph SU["Processos de suporte"]
        SU5["Telefonia da Caixa<br/>e Decreto 13.135 P7"]
        SU6["Contrato 07/2026,<br/>TR 5.3.23.5 e 4.6.1.1"]
        SU7["SPT e DGB, Dataprev,<br/>Res. 957, arts. 27 e 28"]
        SU8["FAT, Contrato 07/2026,<br/>Lei 14.075/2020"]
    end

    EV5 -->|"ouvidas"| AC5
    EV6 -->|"anotados"| AC6
    EV7 -->|"guardados"| AC7
    EV8 -->|"conferidos"| AC8

    AC5 -->|"liga - linha de interação"| FR5
    AC6 -->|"conversa - linha de interação"| FR6
    AC7 -->|"pede e recorre - linha de interação"| FR7
    AC8 -->|"saca - linha de interação"| FR8

    FR5 -->|"aciona - linha de visibilidade"| BK5
    FR6 -->|"consulta - linha de visibilidade"| BK6
    FR7 -->|"encaminha o recurso - linha de visibilidade"| BK7
    FR8 -->|"executa o crédito - linha de visibilidade"| BK8

    BK5 -->|"opera sobre - linha de interação interna"| SU5
    BK6 -->|"obrigação contratual - linha de interação interna"| SU6
    BK7 -->|"competência e sistemas - linha de interação interna"| SU7
    BK8 -->|"recursos e contrato - linha de interação interna"| SU8

    FR5 -->|"transbordo, só no horário humano (H)"| FR6
    BK6 -->|"impedimento de habilitação: encaminha"| BK7
    BK6 -->|"problema de pagamento: segue"| BK8
    BK7 -->|"recurso deferido"| BK8
```

**Leitura do D2.** Na parte 1, a etapa 4 é a única com frontstage vazio: o MTE decide e notifica
abaixo da linha de visibilidade, e nada atravessa a linha de interação até o cidadão. Essa é a
origem do gatilho A do D1. Na parte 2, a bifurcação da etapa 6 aparece no backstage: a consulta
do atendente (hipótese, P3) leva ao MTE quando o problema é de habilitação e ao pagamento quando
é da Caixa. O suporte da etapa 6 é o único ponto em que o 0800 se apoia em documento: o Termo de
Referência do Contrato 07/2026.
