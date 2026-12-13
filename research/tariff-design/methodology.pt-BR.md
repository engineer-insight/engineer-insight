# Metodologia e limites da inferência

[Voltar ao estudo](./README.pt-BR.md) · [Sources](./sources.md) · [English](./methodology.md)

Este documento descreve, em nível verificável, os recortes publicados por Felipe Figueiró nas Notas Técnicas I (25/11/2026, 14 páginas) e II (09/12/2026, revisão 3, 15 páginas). É um **guia de leitura**, não uma reprodução completa da memória de cálculo.

## Três estudos, três unidades de análise

**TCC (2020).** Doze unidades comerciais reais de seis ramos e pelo menos seis distribuidoras. A pergunta era a adequação tarifária para operações multisite. O resultado de quatro unidades favoráveis à Tarifa Branca pertence àquela amostra, não aos estudos de 2026.

**Nota I (2026).** Doze perfis comerciais B3 da Energisa Minas Rio extraídos das curvas CTR. Cada forma de curva foi normalizada para **12.000 kWh/ano**; preços da Tarifa Branca vigentes no ciclo 22/06/2026–21/06/2027. O cenário de resposta transfere **15% da energia de ponta útil para 12h–15h**. São examinadas escolha tarifária, GD, bateria de 2 kW/8 kWh e um circuito ilustrativo. A análise de bateria depende de CAPEX, tarifa disponível, horizonte e hipóteses de despacho; não constitui indicação de investimento.

**Nota II (2026).** No recorte principal, **499 perfis CTR** de 12 concessões: **103 B1**, **100 B2** e **296 B3**. B1/B2 normalizados a **600 kWh/mês**, B3 a **1.000 kWh/mês**; mesmo consumo dentro de cada cenário. Contagens usam **pesos iguais**, sem representar frequência real de cada perfil na população.

## Comparação de faturamento · Nota II

O ano sintético de 2026 considera **250 dias úteis, 52 sábados e 63 domingos ou equivalentes**; **96 intervalos de 15 minutos** por tipo de dia; tarifas mantidas constantes no horizonte anual.

Para cada perfil, calcula-se o componente de faturamento por energia e uso da rede:

**Custo de referência ≈ soma por posto tarifário de [energia no posto × (TE + TUSD aplicáveis)].**

A expressão é uma síntese da comparação energética, não substitui as regras integrais de faturamento. Não entram **tributos, bandeiras tarifárias e iluminação pública**. O teste principal **não inclui MMGD**. É feita comparação com a modalidade Convencional sob os preços da **Tarifa Branca**, inclusive na rotina original (0%). A energia deslocada corresponde a **5%, 10%, 15% ou 20% da energia de ponta dos dias úteis** — não do consumo total da unidade.

| Fração retirada da ponta | Abaixo ou igual à Convencional | Acima da Convencional | Checagem |
| --- | ---: | ---: | --- |
| 0% | 291 | 208 | 499 |
| 5% | 321 | 178 | 499 |
| 10% | 359 | 140 | 499 |
| 15% | 387 | 112 | 499 |
| 20% | 419 | 80 | 499 |

Esse desenho permite testar a **sensibilidade econômica da rotina simulada**, não prever a alteração efetiva de hábitos de cada consumidor.

## Redes-tipo · Nota II

A análise considera **99 curvas CTR de redes-tipo A4 para B** em 12 concessões, associadas a processos tarifários de **2022–2026**. O ano do processo tarifário pode diferir do período da campanha de medição. Em cada cenário, são retirados de **5% a 20%** da energia da ponta e feita reposição **uniforme**, em janelas predefinidas de duas horas, uma hora ou 30 minutos. A máxima de referência é a **máxima original nos intervalos de 15 minutos**.

Exemplo com 20% de deslocamento:

| Janela de reposição | Duração | Curvas acima da máxima original, de 99 |
| --- | --- | ---: |
| 12h–14h | 2 h | 37 |
| Início noturno | 2 h | 67 |
| A partir de 12h | 30 min | 93 |
| Início noturno | 30 min | 91 |

Contagens em tipologias não equivalem a número de **alimentadores físicos**, violações de tensão, sobrecargas térmicas ou custo de reforço. A aplicação local requer identificação do ativo, topologia, coincidência, limites e medições.

## Recortes complementares que não devem ser confundidos

A Nota II traz separadamente análises do cadastro **BDGD/CO1**, sensibilidades de desenho tarifário, série histórica de **carga residual do SIN** (ONS, jan.–out. 2026) e cenários ilustrativos de **GD II e bateria**. A ausência de MMGD diz respeito à tabela principal de **499 perfis sem geração**, não a todo o relatório.

Um ensaio com desconto de 10% entre 12h–14h e recomposição de receita por ponta é um **desenho hipotético**, não uma tarifa aprovada.

## Limitações materiais

- Perfis CTR e redes-tipo não constituem amostras probabilísticas dos consumidores ou dos alimentadores brasileiros.
- Não se estima adesão, elasticidade observada, comportamento real de resposta nem causalidade regulatória.
- O simples deslocamento 1:1 de kWh pode ignorar perdas, eficiência térmica, limites de carga, conforto e novos picos.
- Alterações na tarifa, na GD, no CAPEX e no despacho modificam resultados econômicos e VPL de bateria.
- O código-fonte e as matrizes intermediárias não estão neste repositório. Os dados de fonte são públicos, porém **a reprodução independente exata exige a memória de cálculo do estudo e seus filtros de versão**.

**Estado da validação deste repositório:** números, títulos e premissas selecionados foram confrontados com o texto das duas notas e com o registro da PUCRS. Não foi feita reexecução independente dos modelos originais.
