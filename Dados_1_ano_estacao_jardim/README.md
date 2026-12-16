# Estação meteorológica do jardim – 1 ano de dados com o sensor DHT22 (17/12/2025 a 16/12/2026)

- **Projeto:** Análise embarcada de dados de temperatura e umidade da Área de Preservação Permanente do Ibiti Royal Park
- **Autor:** Levi Rodrigues da Silva – Mestre em Engenharia Elétrica (UNESP, ICT Sorocaba) · ORCID 0009-0002-6473-9413
- **Orientador:** Prof. Dr. Rodrigo Capobianco Guido
- **Dissertação:** https://hdl.handle.net/11449/325262
- **Local:** jardim residencial junto à APP do condomínio Ibiti Royal Park, Sorocaba/SP (coordenadas exatas omitidas por privacidade)
- **DOI (Zenodo):** [10.5281/zenodo.25307534](https://doi.org/10.5281/zenodo.25307534)
- **Licença dos dados da estação do jardim:** CC BY 4.0 (uso livre com citação do autor)

## Conteúdo da pasta

| Pasta / arquivo | O que contém |
|---|---|
| `Relatorio_estudo_1_ano_estacao_jardim_DHT22.pdf` | Relatório com resultados, comparação com Sorocaba e conclusões |
| `dados_originais/cartao_SD/` | Arquivos do cartão SD (64 GB) exatamente como gravados: `LOG_01` a `LOG_31` (um arquivo por dia do mês) e 3 arquivos de teste da instalação |
| `dados_originais/MQTT/` | Os 4 arquivos recebidos pelo servidor MQTT (placas SD e REMOTE) |
| `dados_originais/teste_ginasio/` | Teste de 6 h de outro DHT22 em ambiente fechado (12/12/2026), usado para conferir a umidade |
| `dados_consolidados/` | Séries limpas e prontas para uso (ver abaixo) |
| `estacoes_oficiais/` | Dados horários brutos de Sorocaba e 8 estações vizinhas, como baixados do portal do INMET |
| `graficos/` | Figuras do ano e da comparação jardim × Sorocaba |

## Equipamento
Duas placas Raspberry Pi Pico W com sensor DHT22, no mesmo local:
- **SD (SD_CARD_11f0bb):** grava no cartão SD e envia por MQTT; uma leitura a cada 10 minutos.
- **REMOTE (P_REM_11f60f):** envia por MQTT; a cada 10 minutos até 24/03/2026 e a cada 2 minutos a partir de 27/03/2026.

## Dados consolidados

### `estacao_jardim_SD_cartao_mais_MQTT_2025-12-17_a_2026-12-16.csv` (39.306 leituras)
União do cartão SD com o MQTT. Nas 28.935 leituras presentes nos dois, os valores são 100% idênticos.

| Coluna | Descrição |
|---|---|
| `data_hora` | Data e hora local (AAAA-MM-DD hh:mm:ss) |
| `temperatura_C` | Temperatura do ar (°C) |
| `umidade_pct` | Umidade relativa (%; teto do sensor 99,9) |
| `placa` | SD_CARD_11f0bb |
| `leitura_n` | Contador da placa (volta a 1 a cada reinício) |
| `qualidade` | `ok`; `umid_no_limite` (99,9%); `erro_sensor` (149,9, −50 ou 49,9 °C, ou umidade ≤ 1%: descartar) |
| `fonte` | `cartao_e_mqtt` (28.935), `so_cartao` (6.331), `so_mqtt` (4.040) |

### `estacao_jardim_REMOTE_2025-12-17_a_2026-12-16.csv` (118.753 leituras)
Mesmas colunas de dados; a coluna `origem_data` indica `relogio_placa` ou, de 27/03/2026 em diante (a placa gravou só a hora), `reconstruida_alta_confianca` / `reconstruida_baixa_confianca`. A data foi reconstruída alinhando cada trecho entre reinícios com a temperatura da placa SD.

### `Sorocaba_IDW_2025-12-16_a_2026-12-16.csv`
Estação de Sorocaba (V0498), horária, no formato do INMET (horário UTC), com as horas sem dado preenchidas por IDW (inverso do quadrado da distância). Colunas novas `Origem Temp.` e `Origem Umi.`: `medido`, `IDW_n_vizinhos` ou `sem_dados`.
- Temperatura: 8 vizinhas (Itu, Porto Feliz, Salto, Sarapuí, Tatuí, Cabreúva, Indaiatuba, Jundiaí-ETEC); erro médio 0,54 °C nas horas medidas.
- Umidade: 5 vizinhas (sem Tatuí, Sarapuí e Itu, cujos sensores saturam ou pioram o resultado); erro médio 4,3%.
- 7.321 horas medidas, 1.403 recuperadas e 60 sem dados (falha simultânea de todas as estações).

## Estações oficiais usadas
Sorocaba V0498, Itu V0397, Porto Feliz V0462, Salto V0477, Sarapuí V0492 (rede CIIAGRO), Tatuí V0507, Cabreúva V0335, Indaiatuba V0382 e Jundiaí-ETEC V0408.
Fonte: Instituto Nacional de Meteorologia (INMET), https://tempo.inmet.gov.br, e CIIAGRO (Sarapuí). Esses dados pertencem às respectivas instituições e estão aqui apenas para permitir refazer a análise.

## Limitações conhecidas
- O sensor de umidade do DHT22 saturou (99,9%) a partir de maio/2026; use a umidade só de dezembro/2025 a abril/2026.
- O cartão SD perdeu os dias 9 a 12 e 15 de janeiro a outubro (recuperados pelo MQTT); 87 leituras saíram com data de 2020/2021 após reinícios.
- A estação ficou totalmente parada de 01/06 a 15/06/2026.
- O sensor não tinha abrigo meteorológico: no verão, as máximas da tarde podem estar acima da temperatura real do ar.

## Principais resultados
O jardim foi em média +0,71 °C mais quente que Sorocaba no ano (mais de +1 °C no verão, com pico de +2,5 °C às 14h; −0,4 °C no inverno) e 4 a 6% mais úmido de dezembro a abril. Detalhes no relatório em PDF.

## Como citar
Silva, L. R. da. Estação meteorológica do jardim com sensor DHT22 – 1 ano de dados de temperatura e umidade, Ibiti Royal Park, Sorocaba/SP, 17/12/2025 a 16/12/2026 [conjunto de dados]. Versão v1.0-dados-1-ano. Zenodo, 2026. Licença CC BY 4.0. DOI: https://doi.org/10.5281/zenodo.25307534
