# Estudos da RSL e o MATF-X

Comparação dos 15 estudos incluídos na revisão sistemática e do MATF-X em cinco dimensões: padrão de arquitetura do MAS, momento em que a explicação é produzida, presença de uma pessoa que decide a partir da explicação, forma de avaliação da explicação e verificação da sua fidelidade. A numeração é a final, com 15 estudos (ver a seção "Numeração dos estudos" do README).

| Estudo | Arquitetura | Explicação | Pessoa decide | Avaliação da explicação | Fidelidade verificada |
|---|---|---|---|---|---|
| S01 CoRe | Orquestrador | *Post-hoc* | Não | Inspeção dos autores | Não |
| S02 Sharanarthi | Não caracterizada | *Post-hoc* | Sim | Métrica automática | Não |
| S03 Sharanarthi e Polineni | Não caracterizada | *Post-hoc* | Sim | Com pessoas | Não |
| S04 EMCS | Especialistas paralelos | Ambos | Não | Nenhuma | Não |
| S05 AgentTCP | *Pipeline* | Ambos | Não | Nenhuma | Não |
| S06 MAESFuzz | *Pipeline* | *Post-hoc* | Não | Métrica automática | Não |
| S07 Naqvi et al. | Orquestrador | *Post-hoc* | Sim | Nenhuma | Não |
| S08 VIC-RAGENT | *Pipeline* | Ambos | Não | Nenhuma | Não |
| S09 CSXAI | Especialistas paralelos | *By-design* | Sim | Com pessoas | Não |
| S10 MIPA | Especialistas paralelos | *By-design* | Não | Nenhuma | Não |
| S11 AutoCodeSherpa | *Pipeline* | *Post-hoc* | Não | Métrica automática | Sim |
| S12 EvoGraphCoder | Memória compartilhada | *Post-hoc* | Sim | Nenhuma | Não |
| S13 AMP-SRD | Especialistas paralelos | *Post-hoc* | Não | Inspeção dos autores | Não |
| S14 FaultSeeker | Orquestrador | Ambos | Não | Inspeção dos autores | Não |
| S15 AITPG | Especialistas paralelos | *Post-hoc* | Não | Métrica automática | Não |
| **MATF-X** | ***Pipeline*** | ***Post-hoc* isolada** | **Sim** | **Experimento contra gabarito** | **Fiel aos registros** |

**Leitura.** O MATF-X produz a explicação depois da decisão, como a maioria dos estudos, mas em um passe isolado que não altera as decisões dos agentes; coloca no ponto em que a explicação deveria ser usada o profissional de QA que decide aceitar, corrigir ou descartar cada teste; e avalia a explicação pelo efeito sobre essa decisão, medida contra um gabarito. A fidelidade é parcial: a explicação é calculada por regras determinísticas sobre os registros do sistema e é fiel a esses registros, mas não necessariamente ao processo que levou o agente Escritor a gerar cada teste.
