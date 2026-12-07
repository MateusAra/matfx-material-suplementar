# Protocolo do experimento controlado (versão pré-coleta)

**Pesquisa:** Explicar ajuda o QA a decidir? Efeito da justificativa e do grau de confiança na revisão de testes gerados por um sistema multiagente: um experimento controlado com profissionais de QA
**Autor:** Mateus de Sousa Araujo, PPGEC/UPE. **Orientadora:** Profa. Dra. Maria Lencastre.
**Versão:** 1.3 do registro, de dezembro de 2026, anterior à coleta de dados. A taxa de adoção, presente nas versões 1.0 e 1.1, foi retirada por ser redundante com a acurácia e a aceitação indevida.

> **O que está fora desta versão.** A lista dos defeitos inseridos no sistema-alvo, o código do sistema-alvo, o registro de decisões congelado, os pacotes A e B e o gabarito só entram depois da coleta, numa nova versão deste mesmo registro. Publicá-los antes daria aos participantes acesso às respostas.

## 1. Objetivos e questões de pesquisa

**Objetivo geral:** avaliar experimentalmente o efeito da explicação (justificativa e grau de confiança) na revisão, por profissionais de QA, de testes gerados por um sistema multiagente (MAS): na acurácia das decisões, na aceitação indevida, no tempo de revisão e na confiança do revisor.

**Objetivos específicos:**

- **OE1:** desenvolver um agente explicador que use os registros de um MAS de teste para gerar a explicação de cada teste.
- **OE2:** construir um gabarito de referência, independente da explicação, que classifique cada teste como aceitar, corrigir ou descartar.
- **OE3:** planejar e conduzir um experimento controlado em que profissionais de QA revisem testes com e sem explicação.
- **OE4:** determinar se a explicação altera a acurácia, a aceitação indevida, o tempo de revisão e a confiança do revisor, estimando a magnitude de cada efeito.

**Questões de pesquisa:**

- **QP1:** a explicação altera a acurácia das decisões e a aceitação indevida?
- **QP2:** a explicação altera o tempo de revisão e a confiança do revisor?

**Hipóteses nulas (QP1):**

- H0,1: a explicação não altera a acurácia.
- H0,2: a explicação não altera a aceitação indevida.

## 2. Seleção da forma de explicação

A forma da explicação foi selecionada aplicando, ao catálogo da revisão sistemática (pasta `rsl/`), três critérios da literatura de decisão assistida por IA:

| Critério | Definição |
|---|---|
| (i) Verificabilidade | A explicação deve permitir ao revisor verificar a decisão contra evidência que ele próprio pode conferir. |
| (ii) Baixo custo de leitura | A explicação deve ser lida rapidamente, sem exigir mais esforço do que revisar o teste sem ela. |
| (iii) Confiança calibrada | Números de confiança só entram se corresponderem à capacidade real do sistema. |

| Forma (RSL) | Estudos | Avaliação pelos critérios | Decisão |
|---|---|---|---|
| Texto livre em linguagem natural | 12 | Sozinho, não permite verificar a decisão e tem custo de leitura alto (i, ii) | Não adotado isoladamente |
| Atribuição a evidências nomeadas | 12 | Verificável se a evidência estiver acessível ao revisor (i) | Adotado, como forma da justificativa |
| Ancoragem em evidência de execução | 6 | Verificável diretamente pelas linhas executadas e pelo resultado (i) | Adotado, como base da justificativa |
| Número de confiança | 8 (calibrado em 1) | Válido só se refletir a capacidade real do sistema (iii) | Adotado, calculado por regras determinísticas e exibido decomposto |

Os resultados valerão apenas para a forma de explicação selecionada.

## 3. O sistema MATF-X

O MATF-X é um agente explicador acoplado a uma reimplementação do MATF (Usman et al., INMIC 2025). O MATF é um MAS de teste com cinco agentes em *pipeline*: Planejador, Escritor, Executor, Rastreador e Relator. A pilha original é mantida (LangGraph, LangChain e pytest).

**Registro de decisões.** Cada agente grava sua saída em um arquivo JSON, numerado pela ordem da fase. O arquivo traz o nome do agente, a entrada recebida, a saída produzida, as evidências usadas (como as linhas executadas e o resultado de cada teste) e o identificador de cada teste envolvido. O identificador é atribuído quando o Escritor inclui o teste na suíte e o acompanha nas fases seguintes.

**Entradas.** Os agentes Planejador, Escritor e Rastreador recebem o código-alvo e as regras de negócio do sistema-alvo. O Planejador combina dois tipos de técnicas de projeto de teste:

- técnicas baseadas na especificação (caixa-preta), aplicadas às regras: partição de equivalência, análise de valor-limite, tabela de decisão, transição de estados e cenários de ponta a ponta;
- técnicas baseadas na estrutura (caixa-branca), aplicadas ao código.

As instruções dos agentes descrevem apenas as técnicas e não mencionam os defeitos inseridos.

**Agente explicador.** É executado depois do Rastreador e antes do Relator. Lê apenas o registro de decisões, sem alterá-lo. A unidade explicada é a decisão do Escritor de incluir cada teste na suíte. Cada componente responde a uma pergunta do revisor:

| Componente | Pergunta do revisor |
|---|---|
| Justificativa | Por que este teste existe e o que ele verifica? |
| Grau de confiança do sistema | Quanto posso confiar neste teste? |

- **Justificativa:** é produzida por proveniência. Liga cada teste ao item de risco do plano que o motivou e às linhas de código que ele de fato executou.
- **Grau de confiança do sistema:** é distinto da confiança declarada pelo revisor. É a soma ponderada de cinco evidências do registro e é exibido com a sua decomposição. As cinco evidências são:
  - o resultado da execução, interpretado pelo diagnóstico do Rastreador;
  - a cobertura do teste;
  - a presença do alvo na análise de risco;
  - a complexidade do código testado;
  - a integridade do teste segundo o Rastreador.

  O grau estima se o teste pode ser aceito como está. Por isso, é limitado quando o Rastreador aponta o defeito.

  Todos os valores são calculados por regras determinísticas, sem números produzidos por LLM. Os pesos são uma proposta inicial: antes da coleta, verifica-se, em testes que não compõem os pacotes, se os testes rotulados como "aceitar" no gabarito recebem graus maiores que os demais.

## 4. Sistema-alvo, estímulos e gabarito

**Sistema-alvo.** Loja virtual em Python construída pelo autor, com cinco componentes (carrinho, cupons de desconto, cálculo de frete, controle de estoque e status do pedido) e 25 regras de negócio. Antes da execução, são inseridos 7 defeitos. A lista dos defeitos é versionada e só será publicada após a coleta.

**Estímulo congelado.** O MATF-X gera de 30 a 45 testes:

- cerca de 30 compõem os pacotes A e B;
- os demais servem à verificação dos pesos do grau de confiança.

O MATF-X é executado uma única vez. O registro resultante é congelado em um *commit* identificado pelo *hash*. As duas condições exibem exatamente os mesmos testes e decisões, de modo que o efeito da explicação não se confunde com a variabilidade do LLM. Antes das sessões, as explicações e os nomes dos testes são revisados manualmente.

**Gabarito.** Cada teste recebe um rótulo:

- **aceitar:** o teste é válido e verifica um comportamento relevante;
- **corrigir:** o teste tem um defeito reparável, como uma asserção incorreta;
- **descartar:** o teste é inválido, redundante ou irrelevante.

O rótulo combina três fontes:

- a execução sobre o código original;
- o teste de mutação;
- a classificação de dois avaliadores, que não incluem o autor e não têm acesso às explicações nem à lista de defeitos.

A concordância entre os avaliadores é medida pelo coeficiente kappa de Cohen. As divergências são resolvidas por consenso, e o gabarito é congelado antes da primeira sessão. Os testes são divididos nos pacotes A e B, com cerca de 15 testes cada e distribuição semelhante de rótulos.

## 5. Desenho e procedimento

| Elemento | Definição |
|---|---|
| Fator | Presença de explicação |
| Tratamentos | Sem explicação: relatório do Relator. Com explicação: o mesmo relatório e, em cada teste, justificativa e grau de confiança decomposto |
| Objetos | Pacotes A e B, com cerca de 15 testes cada |
| Participantes | 15 a 20 profissionais de QA da indústria, com ao menos um ano de experiência em QA e leitura de código Python; excluídos os avaliadores do gabarito e quem participou da construção do sistema-alvo ou do MATF-X |
| Desenho | *Crossover* 2×2: o Grupo 1 revisa A sem explicação e B com explicação; o Grupo 2, A com explicação e B sem explicação |
| Alocação | Sorteio em blocos; desistências são repostas no grupo menor |
| Variáveis dependentes | Principais: acurácia e aceitação indevida. Secundárias: tempo de revisão e confiança do revisor |
| Instrumentos | Formulário de triagem, termo de consentimento, vídeo de treinamento, interface de revisão e questionário final |

**Sessão.** É assíncrona e não supervisionada, com *link* individual opaco e prazo de 7 dias. A duração estimada é de 1h30 a 2h, e as etapas são:

1. termo de consentimento;
2. vídeo de treinamento, com um teste de exemplo;
3. primeira rodada;
4. intervalo;
5. segunda rodada, com o outro pacote e a outra condição;
6. questionário final.

Na interface, cada teste aparece com a descrição, o código e o resultado da execução. Na condição com explicação, aparecem também a justificativa e o grau de confiança. O participante decide se aceita, corrige ou descarta o teste e indica, numa escala de 5 pontos, quanto confia no teste (a confiança do revisor).

**Controles da sessão assíncrona:**

- as rodadas ocorrem em sequência fixa, sem retorno a testes já decididos;
- o tempo registrado é o tempo ativo, contado só com a página visível e em foco;
- depois de 5 minutos de inatividade, aparece uma verificação de atenção, e o tempo parado é descontado;
- o participante é orientado a não consultar colegas nem ferramentas de IA, e o questionário final pergunta se ele o fez.

Nenhum instrumento menciona as hipóteses.

## 6. Variáveis e análise

| Variável | Definição |
|---|---|
| Acurácia | Proporção das decisões que coincidem com o gabarito |
| Aceitação indevida | Proporção dos testes que o gabarito classifica como corrigir ou descartar e que o participante aceitou |
| Tempo de revisão | Tempo ativo médio por teste, descontados os períodos de inatividade |
| Confiança do revisor | Média das notas de confiança atribuídas pelo participante |

**Testes estatísticos e tamanho de efeito:**

- As duas condições de cada participante são comparadas pelo teste de postos sinalizados de Wilcoxon, alternativa não paramétrica ao teste *t* pareado, com α = 0,05.
- As diferenças iguais a zero são excluídas, como no teste original.
- O tamanho do efeito é a correlação bisserial de postos.
- Os valores-p são ajustados pelo procedimento de Holm separadamente em cada família:
  - principal: acurácia e aceitação indevida;
  - secundária: tempo e confiança do revisor.

**Verificações complementares:**

- comparação do efeito entre os grupos de ordem; no desenho AB/BA, o efeito residual não pode ser separado do efeito de sequência;
- repetição da análise sem quem declarar não ter lido as justificativas ou ter consultado colegas ou IA;
- repetição da análise do tempo sem os testes com inatividade sinalizada.

As respostas abertas passam por análise temática.

## 7. Ameaças à validade

| Tipo | Ameaça e tratamento |
|---|---|
| Interna | Efeito de período, equilibrado pela alternância da ordem. Efeito residual, inseparável do efeito de sequência e tratado como ameaça. Ambiente não controlado da sessão assíncrona, tratado com o tempo ativo e a verificação de atenção |
| Construto | Os resultados valem para a forma de explicação avaliada, que reúne justificativa e grau de confiança sem separar o efeito de cada um. As explicações são revisadas manualmente |
| Externa | Sistema-alvo único e amostra por conveniência |
| Conclusão | Amostra pequena, com menor poder estatístico. O tamanho do efeito é reportado, e um resultado não significativo não é lido como ausência de efeito |
