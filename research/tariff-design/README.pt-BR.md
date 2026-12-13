# Tarifas horárias, flexibilidade do consumo e redes de distribuição no Brasil

**Felipe Figueiró** · Engenharia elétrica · Pesquisa aplicada independente  
**Linha de investigação desenvolvida desde 2018** · Primeiro trabalho acadêmico disponível: PUCRS, 2020

[English](./README.md) · [Perfil](../../README.pt-BR.md) · [Metodologia](./methodology.pt-BR.md) · [Fontes e publicações](./sources.md) · [Registro regulatório](./regulatory-record.pt-BR.md)

## Questão de pesquisa

Como a estrutura tarifária e o horário de utilização da eletricidade afetam a conta do consumidor, e em que condições uma mudança de rotina também pode melhorar — ou agravar — a máxima de potência nas redes de distribuição?

A linha de investigação parte de aplicações em unidades comerciais e avança para perfis residenciais, rurais e comerciais, tipologias de redes, resposta da demanda e armazenamento. Os estudos têm **amostras, objetivos e hipóteses diferentes**; não constituem uma série estatística homogênea.

## Evolução das pesquisas

| Ano | Estudo | Escopo e evidência |
| --- | --- | --- |
| **2018** | Estudos sistemáticos de otimização tarifária | Marco de trajetória informado pelo autor; primeira publicação institucional localizada é de 2020. |
| **2020** | [TCC de Engenharia Elétrica — PUCRS](https://hdl.handle.net/10923/27902) | 12 unidades comerciais de seis ramos, distribuídas por ao menos seis distribuidoras; quatro unidades com resultado favorável à Tarifa Branca, nas condições estudadas. |
| **Nov. 2026** | Nota Técnica I · *Hora Certa e flexibilidade na baixa tensão* | 12 perfis comerciais B3 da Energisa Minas Rio, curvas CTR, preços da Branca 2026–27, deslocamento de consumo, bateria e exemplo ilustrativo de circuito. |
| **Dez. 2026** | Nota Técnica II · *Hora Certa e participação da baixa tensão* (rev. 3) | 499 consumidores-tipo em 12 concessões e 99 redes-tipo; cenários de faturamento e reposição da energia em diferentes janelas. |

O TCC possui registro permanente na PUCRS. Os relatórios de 2026 são documentos técnicos independentes do autor, não publicações da ANEEL nem artigos revisados por pares. As sínteses estão aqui; os PDFs integrais das notas de 2026 não estão hospedados neste repositório.

## Resultado selecionado · Nota Técnica II

A mesma rotina foi refaturada nas modalidades **Convencional e Branca**; depois, foram simulados deslocamentos de 5% a 20% da **energia consumida na ponta dos dias úteis**, mantendo o consumo total constante.

![Perfis com TE e TUSD anual igual ou inferior à Convencional por intensidade de deslocamento da energia de ponta. Fonte: Nota Técnica II, 9/12/2026, revisão 3.](../../tarifa-pt.svg)

| Energia da ponta deslocada | Perfis com custo ≤ Convencional | Perfis acima da Convencional |
| :-- | --: | --: |
| 0% | 291 | 208 |
| 5% | 321 | 178 |
| 10% | 359 | 140 |
| 15% | 387 | 112 |
| 20% | 419 | 80 |

**Leitura correta:** são contagens entre **499 perfis com pesos iguais**, não a porcentagem de consumidores brasileiros que economizariam. A comparação considera **TE + TUSD**, antes de tributos, bandeiras e iluminação pública; nesta análise principal não há MMGD. Trata-se de resposta hipotética, não observada.

### Fatura e rede são problemas distintos

Na sensibilidade das **99 redes-tipo**, ao deslocar 20% da energia da ponta e repô-la uniformemente em duas horas, **37** tipologias ultrapassaram a máxima original na janela de 12h–14h, contra **67** no início do fora de ponta noturno. Com reposição comprimida em **30 minutos**, as contagens alcançaram **93** ao meio-dia e **91** à noite. Isso demonstra sensibilidade à **duração e à simultaneidade** do deslocamento, não comprova sobrecarga em alimentadores reais.

A Nota I ilustra o mecanismo: deslocar os mesmos 10 kWh de uma bomba pode produzir a mesma economia tarifária, mas máximas distintas no circuito ilustrativo (**33 kW** ao meio-dia e **38 kW** à noite, diante de **35 kW** na rotina original).

## Implicações para decisões

| Decisão | O que a pesquisa permite examinar | O que ela não prova |
| --- | --- | --- |
| **Consumidor e comércio** | Adequação entre tarifa, rotina e contas sob cenários explícitos. | Economia universal ou possibilidade física de reagendar qualquer carga. |
| **Distribuidora** | Sensibilidade de máximas de redes-tipo a horário, duração e concentração. | Estado operacional de um alimentador identificado, sem medição e estudo elétrico local. |
| **Regulação e planejamento** | Heterogeneidade dos perfis; necessidade de diagnóstico individual e acompanhamento da resposta. | Efeito causal da política tarifária ou participação nacional dos beneficiados. |
| **Consultoria e novos serviços** | Segmentação, hipóteses de flexibilidade e condições para estudos de viabilidade. | Receita contratável, remuneração por flexibilidade ou retorno de bateria sem avaliação específica. |

## Documentação

- [Metodologia, cálculos e limites de inferência](./methodology.pt-BR.md)
- [Fontes, períodos, versões e referências bibliográficas](./sources.md)
- [Participação regulatória e cronologia documental](./regulatory-record.pt-BR.md)
- [Como citar os trabalhos](./CITATION.md)
- [Síntese anterior da Nota Técnica II](../tariff-design.pt-BR.md)

## Desenvolvimento e transparência

A análise principal da Nota II utiliza **103 perfis B1, 100 B2 e 296 B3**, totalizando 499. As curvas de redes-tipo e os cenários de BESS/GD pertencem a recortes analíticos diferentes. A documentação descreve hipóteses e fontes; **os códigos de processamento e as matrizes intermediárias não são públicos**, portanto este acervo não reivindica reprodutibilidade computacional completa.

A aprovação da Tarifa Hora Certa em **11/12/2026** é posterior às Notas I e II. As simulações das notas empregam preços e desenhos explicitados em cada trabalho e **não devem ser interpretadas como projeções diretas das regras aprovadas**. Ver [registro regulatório](./regulatory-record.pt-BR.md).

**Autoria:** Felipe Figueiró. Pesquisa independente, com vínculo profissional à [AXIONN](https://axionnenergia.com/sobre). PUCRS é a instituição do TCC de 2020; ANEEL e ONS são instituições-fonte, sem endosso atribuído a este repositório.
