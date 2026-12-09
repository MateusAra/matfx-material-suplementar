# Material suplementar: Explicar ajuda o QA a decidir? Efeito da justificativa e do grau de confiança na revisão de testes gerados por um sistema multiagente

Material suplementar do artigo **"Explicar Ajuda o QA a Decidir? Efeito da Justificativa e do Grau de Confiança na Revisão de Testes Gerados por um Sistema Multiagente"**. O artigo é o projeto final da disciplina de Engenharia de Software Experimental e a proposta de dissertação de mestrado do autor.

- **Autor:** Mateus de Sousa Araujo (msa1@ecomp.poli.br)
- **Orientadora:** Profa. Dra. Maria Lencastre
- **Instituição:** Programa de Pós-Graduação em Engenharia de Computação (PPGEC), Universidade de Pernambuco (UPE)

## Conteúdo desta versão (v1.5, pré-coleta)

### `rsl/` Revisão sistemática da literatura (concluída)

RSL sobre sistemas multiagente com explicabilidade aplicados à garantia da qualidade de software, conduzida segundo Kitchenham e Charters (2007). O corpus final tem 15 estudos.

| Arquivo | Conteúdo |
|---|---|
| `originais/01_Protocolo_RSL_v1.8.docx` (PDF em `pdf/`) | Protocolo: questões de pesquisa, PICOC, *strings* de busca, bases, critérios de inclusão e exclusão, avaliação de qualidade, ficha de extração, síntese e ameaças à validade |
| `originais/02_Triagem_Fase1_140_referencias_v1.1.xlsx` | Resultado da busca (140 registros; a meta inicial era 150) e triagem por título e resumo (Fase 1), com o motivo de cada decisão e as *strings* de busca de cada base |
| `originais/03_Fase2_Leitura_Completa_17_estudos.xlsx` | Leitura completa dos 17 estudos aprovados na Fase 1 (Fase 2), com evidências da decisão |
| `originais/03b_Exclusoes_Fase2.txt` | Justificativa dos 2 estudos excluídos na Fase 2 |
| `originais/04_Avaliacao_Qualidade.docx` (PDF em `pdf/`) | Avaliação de qualidade dos estudos (checklist de 10 questões, corte 4,0) |
| `originais/05_Extracao_por_estudo_v3.4.xlsx` | Ficha de extração por estudo, com vocabulário controlado e registro de decisões |
| `originais/06_Extracao_consolidada_v3.4.xlsx` | Extração consolidada, recontagens e conferências |
| `originais/07_Sintese_v2.xlsx` | Síntese por questão de pesquisa |
| `originais/08_Resultados_Sintese_v2.docx` (PDF em `pdf/`) | Relatório dos resultados da síntese |
| `09_Quadro_comparativo_MATF-X.md` | Comparação dos 15 estudos e do MATF-X em cinco dimensões (arquitetura, momento da explicação, pessoa que decide, avaliação e fidelidade) |

Os textos completos dos estudos primários não são redistribuídos, por direitos autorais. As referências completas estão nas planilhas.

### Numeração dos estudos

Duas numerações aparecem nos arquivos. A triagem (02) e a leitura completa (03) usam a numeração da Fase 2, com 17 estudos. Os demais arquivos usam a numeração final, com 15 estudos, que vale para o artigo.

| Fase 2 (17 estudos) | Final (15 estudos) | Estudo |
|---|---|---|
| S01 a S10 | S01 a S10 | inalterados |
| S11 | excluído (CE4) | Multi-Agent Code Verification via Information Theory |
| S12 | S11 | AutoCodeSherpa |
| S13 | S12 | EvoGraphCoder |
| S14 | S13 | AMP-SRD |
| S15 | excluído (CE2) | Agentic AI with Knowledge-Based Reasoning for Vulnerability Triage |
| S16 | S14 | FaultSeeker |
| S17 | S15 | Tese de Lopez, Cap. 5 (AITPG) |

### Processo de revisão

A busca, a triagem, a leitura completa, a avaliação de qualidade, a extração e a síntese foram feitas pelo primeiro autor, que registrou cada decisão e sua justificativa. A segunda autora revisou e validou os artefatos de todas as etapas, e as divergências foram discutidas até o consenso. Os casos de dúvida estão listados na aba "Decisões em aberto" do arquivo 03, com a decisão final de cada um. Esse arranjo segue a orientação de Kitchenham e Charters (2007) para revisões conduzidas por um pesquisador principal com conferência por um pesquisador experiente.

### Duas contagens de confiança

A síntese traz duas contagens que não se contradizem:

- "Pontuação de confiança" como técnica de XAI aparece em 6 estudos (campo D2).
- "Número de confiança" aparece em 8 estudos, e só 1 deles o calibra contra uma referência (achado RQ4-15, aba "9.5 Achados"). Esta contagem inclui também a decomposição de escore (S04) e a incerteza calibrada (S15).

O artigo usa a segunda contagem.

### `experimento/` Protocolo do experimento controlado

`protocolo_experimento.md` traz objetivos, questões de pesquisa, hipóteses, seleção da forma de explicação, arquitetura do MATF-X, construção do gabarito, desenho *crossover*, procedimento da sessão, variáveis, plano de análise e ameaças à validade.

## Próxima versão (pós-coleta)

Os itens abaixo serão publicados como nova versão deste mesmo registro, sob o mesmo DOI de conceito:

- código do sistema-alvo e lista de defeitos inseridos;
- código do MATF-X e registro de decisões congelado;
- pacotes A e B e gabarito;
- instrumentos (triagem, termo, questionário final);
- dados anonimizados e *scripts* de análise.

Esses itens ficam de fora agora porque, antes da coleta, dariam aos participantes acesso às respostas.

## Histórico de versões

- **v1.5** (09/12/2026): quadro comparativo dos estudos da RSL e do MATF-X (`rsl/09_Quadro_comparativo_MATF-X.md`), retirado do texto do projeto de pesquisa por limite de páginas.
- **v1.4** (09/12/2026): descrição do processo de revisão da RSL corrigida: a segunda autora revisou e validou os artefatos de todas as etapas, e não apenas os casos de dúvida.
- **v1.3** (07/12/2026): título alinhado ao do artigo, que passa a nomear a forma de explicação avaliada (justificativa e grau de confiança).
- **v1.2** (06/12/2026): taxa de adoção retirada do protocolo do experimento, por ser redundante com a acurácia e a aceitação indevida.
- **v1.1** (05/12/2026): numeração dos estudos corrigida na avaliação de qualidade (04); decisões finais registradas na aba "Decisões em aberto" (03); nota de numeração na triagem e na leitura completa; arquivo de triagem renomeado (140 registros); texto alternativo das figuras da síntese corrigido; seções sobre numeração, processo de revisão e contagens de confiança neste README.
- **v1.0** (05/12/2026): versão inicial.

## Como citar

Use o DOI desta versão no Zenodo, indicado na página do registro, ou o arquivo `CITATION.cff`.

## Licença

Documentos e dados: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
