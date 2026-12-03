# Documentação de Engenharia de Dados — Sistema Rota Perfeita (Truck Tracker)

> **Proposta:** `PROP-TT-2026-012` · **Integradora:** Equipe **Truck Tracker** · **Motor de IA:** **Track AI**  
> **Escopo:** Modernização de **650 caminhões pesados** (`6.825.000 km/mês` · `10.500 km/mês` por veículo)  
> **Investimento Ano 1:** `R$ 11.838.500,00` (`R$ 18.213,08`/caminhão · folga de `R$ 161.500,00` / `1,35%` abaixo do teto de `R$ 12M`)

---

## 1. Sumário Executivo e Proposta de Valor

O sistema **Rota Perfeita** é uma plataforma de **Torre de Controle Logística orientada a dados em tempo real** para **650 caminhões pesados**, combinando telemetria embarcada (CAN SAE J1939/OBD-II, sensores de tanque/freios/eixos/baú, TPMS de 22 pneus e **RotaCAM** 4 câmeras + MDVR), conectividade híbrida (**Dual-SIM 5G/4G** + **100 terminais satelitais Starlink LEO** nos corredores de sombra BR-153, BR-163 e BR-364), **Gêmeo Digital 1:1** (8 subsistemas) e o motor preditivo **Track AI** (`< 500 ms`).

| Dor Operacional | Solução Orientada a Dados (Rota Perfeita + Track AI) | Impacto Mensurável (`PROP-TT-2026-012`) |
|---|---|---|
| **Consumo elevado de diesel** | Telemetria CAN J1939 + sonda capacitiva (`±0,2%`) + Eco-Driving **Track AI** no CarPlay | **-8,5%** em diesel (`R$ 1.180.000/mês` · break-even a partir de `0,4%`–`3,3%`) |
| **Frete morto (retorno vazio)** | Match geoespacial de cargas de retorno no corredor da rota + integração ERP/TMS (MDF-e/CT-e) | `R$ 585.000/mês` em receita bruta (ou `R$ 175.500/mês` com margem líquida de 30%) |
| **Roubo de carga e clima severo** | Cruzamento streaming de mancha criminal horária, radar climático, valor da carga e sombra | Bloqueio automático quando `Score de Risco >= 70` e desvio seguro em `< 500 ms` |
| **Ociosidade (Lei 13.103/2015)** | Orquestração *drop-and-hook* em Hubs de revezamento com validação automática de jornada | Continuidade operacional legalizada com auditoria de descanso |
| **Panes em rodovia e ZMRC** | Gêmeo Digital de 8 subsistemas + manutenção preditiva **Track AI** + baldeação p/ VUC | `R$ 347.500/mês` em redução de corretivas e sinistros |

---

## 2. Requisitos de Engenharia e Casos de Uso (UML)

### 2.1 Requisitos Funcionais (`RF01`–`RF08`) e Não-Funcionais (`RNF01`–`RNF05`)

| ID | Domínio | Especificação |
|---|---|---|
| **RF01** | Telemetria e Custo Real | Calcular `R$/km` em tempo real via CAN J1939/OBD-II e sonda de tanque, ajustando por peso (PBTC) e relevo. |
| **RF02** | Baldeação Urbana (ZMRC) | Analisar peso, cubagem e restrições municipais para recomendar baldeação para VUC/Toco em hubs urbanos. |
| **RF03** | Eco-Driving (**Track AI**) | Monitorar RPM, frenagens e inércia para orientar marcha/velocidade ideal em linguagem simples na cabine. |
| **RF04** | Logística Reversa | Detectar retorno vazio e alocar frete compatível no corredor da rota com rateio de custo marginal. |
| **RF05** | Hubs e Lei do Descanso | Orquestrar troca de motoristas ou semirreboques (*drop-and-hook*) em conformidade com a Lei 13.103/2015. |
| **RF06** | Gestão de Risco Dinâmico | Cruzar criminalidade horária, clima e tráfego para bloquear trechos críticos (`SR >= 70`) e desviar rotas. |
| **RF07** | Manutenção Preditiva | Analisar sinais térmicos/vibração e eventos **RotaCAM** para prevenir panes na rodovia e eliminar pontos cegos. |
| **RF08** | Multimídia (CarPlay) | Exibir guia de faixa e alertas sonoros/visuais não-técnicos segundo as Heurísticas de Nielsen. |
| **RNF01** | Latência Streaming | Recálculo de rota e risco em **`< 500 ms` (p99)** via cluster GPU (**Track AI**). |
| **RNF02** | Conectividade & Offline | Failover Dual-SIM 5G/4G + Starlink LEO com buffer local SQLite criptografado (**zero perda de pacotes**). |
| **RNF03** | Gêmeo Digital 1:1 | Réplica virtual de cada veículo (até 10 Hz em borda) cobrindo 8 subsistemas mecânicos/eletrônicos. |
| **RNF04** | Segurança Zero-Trust | `TPM 2.0` + `mTLS 1.3` + `AES-256-GCM` ponta a ponta, detecção de *jamming* e trava satelital. |
| **RNF05** | Usabilidade Cabine | Contraste `>= 7:1` (WCAG AAA), botões `>= 48 px`, no máximo 1 alerta prioritário por vez e leitura por voz. |

### 2.2 Diagrama de Casos de Uso (UML)

![Diagrama de Casos de Uso — Sistema de Gestão Logística](./docs/img/diagrama_casos_de_uso_uml.jpg)

| Ator | Casos de Uso | Fluxos de Dados |
|---|---|---|
| **Central de Controle** | Planejar revezamento (`«include»` Verificar jornada/descanso), Alocar cargas e reduzir frete morto, Monitorar condução/jornada, Acompanhar indicadores operacionais | Consome camada Gold, alertas **Track AI** e Gêmeo Digital; gera ordens de hub, alocações e autorizações VUC. |
| **Motorista de Caminhão** | Conduzir caminhão, Escolher rota (`«extend»` Receber sugestões de rota) | Consome rotas e alertas de voz no CarPlay; gera confirmações, jornada e acionamentos SOS. |
| **Sensores do Caminhão** | Monitorar consumo de combustível, Medir peso da carga, Monitorar manutenção de peças, Acompanhar troca de pneus | Produz streams CAN J1939, sonda de tanque, células de carga, sensores térmicos, TPMS e eventos **RotaCAM**. |

---

## 3. Arquitetura de Engenharia de Dados e Dimensionamento

A arquitetura adota o padrão **Kappa + Medallion Lakehouse**, separando a via quente (*Speed Layer* `< 500 ms` para Gêmeo Digital e **Track AI**) da camada analítica persistente (**Bronze → Silver → Gold**).

```mermaid
flowchart TB
  subgraph EDGE["Borda Veicular (650 Caminhoes)"]
    CAN["CAN J1939 / OBD-II + Sensores + RotaCAM MDVR"]
    JET["Edge AI (Jetson Orin + TPM 2.0 + Buffer SQLite)"]
    NET["SD-WAN: Dual-SIM 5G/4G + 100 Starlink LEO"]
  end
  subgraph ING["Ingestao Zero-Trust"]
    KAFKA["Broker MQTT + Apache Kafka (particionado por id_veiculo)"]
    EXT["Conectores APIs (Google Maps, Clima, Risco) + ERP/TMS"]
  end
  subgraph LAKE["Processamento & Medallion Lakehouse"]
    FLINK["Apache Flink (Limpeza, Deduplicacao, Geofencing)"]
    BRZ["Bronze (Raw Parquet Imutavel)"]
    SLV["Silver (Conformed UTC/WGS84)"]
    GLD["Gold (Star Schema + Feature Store)"]
  end
  subgraph SERV["Track AI & Consumo"]
    DT["Gemeo Digital 1:1 (8 Subsistemas)"]
    AI["Motor Track AI (GPU / cuOpt < 500ms)"]
    UI["Torre de Controle Web + AppMotorista CarPlay + BI"]
  end

  CAN --> JET --> NET --> KAFKA
  EXT --> KAFKA
  KAFKA --> BRZ
  KAFKA --> FLINK --> SLV --> GLD
  FLINK --> DT <--> AI
  GLD --> AI --> UI
  GLD --> UI
```

### 3.1 Camadas Medallion e Governança de Armazenamento

| Camada | Função | Formato / Partição | Retenção |
|---|---|---|---|
| **Bronze (Raw)** | Histórico fiel e imutável de payloads IoT, APIs e XMLs fiscais (MDF-e/CT-e), com DLQ para pacotes inválidos. | Parquet / Iceberg por `dt_ingestao/hora` | 24 meses |
| **Silver (Trusted)** | Limpeza, tipagem via Schema Registry, normalização UTC/WGS84, deduplicação pós-buffer offline e enriquecimento viário. | Delta / Iceberg (Z-Order `id_veiculo, event_ts`) | 36 meses |
| **Gold (Curated)** | Star Schema analítico, métricas financeiras auditadas (`R$/km`, ROI por coorte) e **Feature Store** da **Track AI**. | Lakehouse Gold + Redis/TimescaleDB (`< 50 ms`) | 60 meses |

### 3.2 Volumetria Estimada (650 Caminhões) e Aderência ao Bloco B

| Fluxo de Dados | Taxa Agregada (650 Veículos) | Volume Diário | Volume Mensal |
|---|---|---:|---:|
| Telemetria CAN + GPS + Sensores (1 Hz nominal; 10 Hz em burst de anomalia) | ~650 evt/s (pico 6.500 evt/s) | ~3,4 GB | ~102 GB |
| Snapshots Gêmeo Digital (8 subsistemas a cada 5 s) | ~130 snapshots/s | ~1,1 GB | ~33 GB |
| Eventos **RotaCAM** ADAS/DMS (vídeo bruto no MDVR SSD; upload apenas de clipes de incidente) | ~2.600 clipes/dia (~6 MB/clipe) | ~15,6 GB | ~468 GB |
| APIs Externas (Google Routes/Traffic, Clima, Risco, ERP/TMS) | ~20–50 req/s | ~0,5 GB | ~15 GB |
| **Total Cloud (Bronze + Silver + Gold + Clipes)** | **~800–6.500 evt/s** | **~20,6 GB/dia** | **~618 GB/mês (~7,4 TB/ano)** |

*Aderência ao **Bloco B** (`R$ 88.000/mês` / `R$ 1.056.000/ano`): o processamento em borda e a retenção de vídeo bruto no MDVR SSD local mantêm o consumo de nuvem e banda dentro do orçamento previsto.*

---

## 4. Modelagem de Dados (UML, Star Schema e 8 Subsistemas)

### 4.1 Diagrama de Classes do Domínio (UML)

![Diagrama de Classes UML — Sistema de Gestão Logística Rota Perfeita](./docs/img/diagrama_classes_uml.jpg)

### 4.2 Modelo Dimensional (Star Schema — Camada Gold)

```mermaid
erDiagram
  DIM_TEMPO {
    int sk_tempo PK
    date data_completa
    int hora
    string faixa_horaria
  }
  DIM_CAMINHAO {
    int sk_caminhao PK
    string id_veiculo
    string placa
    string modelo
    boolean possui_starlink_leo
    date dt_instalacao_kit
  }
  DIM_MOTORISTA {
    int sk_motorista PK
    string id_motorista
    string nome_mascarado_lgpd
    string categoria_cnh
  }
  DIM_CARGA {
    int sk_carga PK
    string id_carga
    float peso_tons
    boolean flg_frete_retorno
    boolean flg_requer_vuc
  }
  DIM_ROTA {
    int sk_rota PK
    string id_rota
    string origem
    string destino
    float distancia_km
  }
  DIM_HUB {
    int sk_hub PK
    string id_hub
    string nome_local
    string rodovia_km
  }
  DIM_SUBSISTEMA {
    int sk_subsistema PK
    int numero_subsistema
    string chave_subsistema
    string nome_subsistema
  }
  FATO_OPERACAO_VIAGEM {
    bigint sk_viagem PK
    int sk_tempo FK
    int sk_caminhao FK
    int sk_motorista FK
    int sk_carga FK
    int sk_rota FK
    float km_percorrido
    float diesel_consumido_l
    float custo_real_km_brl
    float receita_frete_retorno_brl
    int score_risco_max
  }
  FATO_SAUDE_SUBSISTEMA {
    bigint sk_leitura PK
    int sk_tempo FK
    int sk_caminhao FK
    int sk_subsistema FK
    float integridade_pct
    float temperatura_c
    boolean flg_anomalia_preditiva
  }
  FATO_PARADA_HUB {
    bigint sk_parada PK
    int sk_tempo FK
    int sk_caminhao FK
    int sk_motorista FK
    int sk_hub FK
    string tipo_operacao
    boolean flg_conforme_lei_13103
  }
  DIM_TEMPO ||--o{ FATO_OPERACAO_VIAGEM : tempo
  DIM_CAMINHAO ||--o{ FATO_OPERACAO_VIAGEM : veiculo
  DIM_MOTORISTA ||--o{ FATO_OPERACAO_VIAGEM : condutor
  DIM_CARGA ||--o{ FATO_OPERACAO_VIAGEM : carga
  DIM_ROTA ||--o{ FATO_OPERACAO_VIAGEM : rota
  DIM_CAMINHAO ||--o{ FATO_SAUDE_SUBSISTEMA : saude
  DIM_SUBSISTEMA ||--o{ FATO_SAUDE_SUBSISTEMA : peca
  DIM_CAMINHAO ||--o{ FATO_PARADA_HUB : parada
  DIM_HUB ||--o{ FATO_PARADA_HUB : hub
```

### 4.3 Contrato de Evento (`telemetry.can.raw.v1`) e Catálogo dos 8 Subsistemas

Os pacotes de telemetria usam `id_veiculo` como chave de partição Kafka e `event_id` (UUIDv7) para deduplicação idempotente pós-sombra, transportando blocos `gps` (`lat`, `lng`, `speed_kmh`, `heading_deg`), `can_j1939` (`rpm`, `instant_km_l`, `oil_temp_c`, `brake_max_temp_c`, `battery_v`), `sensors` (`fuel_tank_l`, `arla32_pct`, `load_tons`, `tpms_avg_psi`, `cargo_lock_sealed`) e `security` (`tpm_attestation_ok`, `jamming_detected`).

| Nº | Chave | Subsistema (Gêmeo Digital) | Sensor / Origem | Métricas Principais | Gatilho **Track AI** |
|---:|---|---|---|---|---|
| **1** | `engine` | Motor Turbo-Diesel & Injeção | CAN SAE J1939 | Temp. óleo (°C), turbo (bar), vibração (g) | Superaquecimento / vibração anômala |
| **2** | `gearbox` | Transmissão Automatizada & Embreagem | Sensor TCU (12 vel.) | Temp. fluido (°C), desgaste disco (%) | Patinação ou aquecimento de fluido |
| **3** | `tanks` | Tanques de Diesel Duplos & Arla 32 | Sonda Capacitiva (`±0,2%`) | Volume (L), vazão (km/L), Arla 32 (%) | Queda brusca (vazamento/furto) |
| **4** | `starlink` | Antena Starlink LEO + **RotaCAM** | SD-WAN + MDVR 4 Câmeras | Latência (ms), uptime (%), status câmeras | *Jamming* ou obstrução de lente |
| **5** | `coupling` | Quinta Roda, Pino-Rei & Suspensão Ar | Células de Carga + Trava | PBTC (t), trava antifurto, bolsas ar (bar) | Sobrecarga por eixo / violação |
| **6** | `battery` | Sistema 24V, Alternador & Edge AI TPM | Jetson Orin + TPM 2.0 | Tensão (V), temp. GPU (°C), SoH (%) | Queda de tensão / falha TPM |
| **7** | `brakes` | Freios Pneumáticos ABS/EBS (6 Eixos) | Sensores Térmicos + Lonas | Temp. tambores (°C), ar (bar), lonas (%) | Degradação térmica (ex.: `214 °C`) |
| **8** | `tires` | Conjunto de 22 Pneus (TPMS) | Sensores sem fio TPMS | Pressão (PSI), temp. banda (°C), sulco (mm) | Subcalibragem ou risco de estouro |

---

## 5. Regras Analíticas e Pipelines em Tempo Real da Track AI

### 5.1 Fórmulas Calibradas no Sistema

**Custo Total Líquido da Rota ($CT_{rota}$) e Custo Real por km ($C_{km}$)** *(coeficientes do código: $\alpha = 0{,}28$, $\beta = 0{,}12$, $C_{manut} = \text{R\$ } 0{,}92/\text{km}$)*:

$$CT_{rota} = \sum_{i=1}^{n} d_i \cdot \left[ \frac{P_{diesel}}{\eta_0} \cdot \left(1 + \alpha \cdot \frac{M_{carga,i}}{M_{max}} + \beta \cdot I_{relevo,i}\right) + C_{manut,i} \right] + C_{pedagio}(E) + C_{motorista}(t) + C_{baldeacao} - R_{retorno}$$

$$C_{km} = \frac{CT_{rota}}{\sum_{i=1}^{n} d_i}$$

**Score de Risco Dinâmico ($SR(t) \in [0, 100]$):**

$$SR(t) = \min\Big(100,\; 100 \cdot \big(0{,}35 \cdot I_{crim}(r,h) + 0{,}25 \cdot I_{clima}(r,t) + 0{,}20 \cdot V_{carga} + 0{,}10 \cdot F_{condutor}(t) + 0{,}10 \cdot S_{sombra}(r)\big)\Big)$$

- **Gatilho automático (`RF06`):** Se $SR(t) \ge 70$, o trecho é bloqueado no grafo e a **Track AI** recalcula o desvio seguro em **`< 500 ms`**, atualizando simultaneamente a Torre de Controle e o **AppMotorista** (CarPlay com instrução por voz).

---

## 6. Qualidade de Dados, Segurança Zero-Trust e LGPD

- **Qualidade de Dados (Data Quality Gates):** validação obrigatória de campos-chave (DLQ para falhas), deduplicação idempotente por `event_id` pós-buffer offline, filtros físicos de outliers (`0 <= speed_kmh <= 140`, sonda `±0,2%`), monitoramento de latência p99 `< 500 ms` e reconciliação diária entre sonda de tanque e notas de abastecimento.
- **Segurança Zero-Trust:** identidade de hardware via **TPM 2.0** (X.509), transporte **mTLS 1.3**, criptografia **AES-256-GCM** (incluindo cache SQLite embarcado) e detecção de *jamming* com protocolo de trava satelital.
- **LGPD (Lei 13.709/2018):** pseudonimização de motoristas nas camadas Silver/Gold (`id_motorista`), controle de acesso RBAC com trilha de auditoria e política de retenção curta para clipes internos DMS da **RotaCAM**.

---

## 7. Viabilidade Econômica, Cenários e Mitigação de Riscos (`PROP-TT-2026-012`)

### 7.1 Orçamento Auditado por Bloco (Ano 1 — 650 Caminhões)

| Bloco | Escopo Principal | Valor (`BRL`) | % Total | Por Caminhão (`BRL`) |
|---|---|---:|---:|---:|
| **A** | Hardware embarcado (650 kits CarPlay, CAN/Edge, RotaCAM, sensores, Dual-SIM, instalação 24V + 100 Starlink + 20 kits RMA) | `R$ 7.704.500,00` | 65,1% | `R$ 11.853,08` |
| **B** | Infraestrutura Cloud/GPU (`R$ 552k`), APIs Mapas/Clima/Risco (`R$ 330k`) e Broker MQTT/Kafka Zero-Trust (`R$ 174k`) — 12m | `R$ 1.056.000,00` | 8,9% | `R$ 1.624,62` |
| **C** | Equipe Truck Tracker: Torre Web (`R$ 760k`), CarPlay/IoT (`R$ 620k`), **Track AI** (`R$ 490k`), ERP/TMS (`R$ 350k`), SaaS (`R$ 858k`) | `R$ 3.078.000,00` | 26,0% | `R$ 4.735,38` |
| — | **Total Global Ano 1** *(folga de `R$ 161.500,00` / `1,35%` abaixo do teto de `R$ 12M`)* | **`R$ 11.838.500,00`** | **100,0%** | **`R$ 18.213,08`** |

- **DRE Truck Tracker (Ano 1):** Receita Bloco C `R$ 3.078.000` (`-14%` impostos `R$ 430.920`, `-41,7%` squad 8 prof. incluindo Eng. de Dados/ML `R$ 1.284.000`, `-4,6%` despesas `R$ 141.080`) = **Lucro Líquido `R$ 1.222.000,00` (`39,7%` s/ Bloco C; `10,3%` s/ total)**. A partir do Ano 2: ARR SaaS `R$ 858.000/ano` (lucro líq. est. `R$ 471.900/ano`).
- **Custo Recorrente do Cliente no Ano 2:** `R$ 1.914.000/ano` (`R$ 245,38`/caminhão/mês = SaaS + Cloud).

### 7.2 Retorno da Transportadora e Teste de Estresse em 3 Cenários

Benefício mensal da proposta: **`R$ 2.112.500/mês`** (`R$ 3.250/caminhão`: diesel `-8,5%` = `R$ 1.180.000` [55,9%], frete retorno = `R$ 585.000` [27,7%], manutenção/sinistros = `R$ 347.500` [16,4%]). Testado sob **instalação gradual** (50 → 300 → 650 caminhões em 18 semanas) e premissas conservadoras:

| Indicador Financeiro | Proposta | Ajustado *(margem 30% frete)* | Conservador *(diesel 5%, manut. 50%, frete 30%)* |
|---|---:|---:|---:|
| Benefício mensal pleno (`BRL`) | `R$ 2.112.500` | `R$ 1.703.000` | `R$ 1.043.368` |
| Payback (benefício pleno) | 5,6 meses | 7,0 meses | 11,3 meses |
| ROI Ano 1 (benefício pleno) | 114,1% | 72,6% | 5,8% |
| **ROI Ano 1 (instalação gradual)** | **65,7%** | **33,6%** | **-18,2%** |
| **Payback (instalação gradual)** | **Mês 9** | **Mês 10** | **Mês 15** |
| **Saldo acumulado em 24 meses (`BRL`)** | **`R$ 31.209.950`** | **`R$ 22.494.152`** | **`R$ 8.454.537`** |

*Ponto de equilíbrio do diesel em 12 meses (benefício pleno): **0,4%** (critério proposta) ou **3,3%** (com margem de 30% no frete de retorno). Todos os 13 indicadores foram conferidos aritmeticamente (tolerância `<= 0,5%`).*

### 7.3 Matriz de Riscos e Mitigação via Engenharia de Dados

| Risco | Impacto Identificado | Mitigação pela Engenharia de Dados |
|---|---|---|
| **Baseline de diesel (`R$ 2,03/km` implícito)** | Premissa de gasto atual de `R$ 13,88M/mês` precisa de validação real. | Medir **baseline real** na camada Gold durante o piloto de **50 caminhões (Semana 6)** antes da escala. |
| **Frete de retorno como lucro integral** | Com margem líquida de 30%, ROI simples cai de `114,1%` para `72,6%`. | Calcular margem líquida por carga descontando custo marginal (diesel/pedágio/jornada) na Gold. |
| **Câmbio e folga de `1,35%` no teto** | Alta cambial ~`2,8%` (80% hardware em USD) pode pressionar o teto de `R$ 12M`. | FinOps rigoroso no Bloco B (auto-scaling GPU, compressão Parquet/Zstd, vídeo local no MDVR). |
| **Custos recorrentes fora do Ano 2** | Ano 2 não inclui renovação de chips M2M, mensalidade Starlink e RMA pós-garantia. | Dashboard FinOps acompanhando tráfego SIM/Starlink e taxa de falha (> 3,1% de 20 kits RMA). |

---

## 8. Cronograma de Execução e Entregáveis (24 Semanas)

| Marco | Prazo | Frota Ativa | Desembolso (`BRL` / %) | Entregáveis de Engenharia de Dados & Track AI |
|---|---|---:|---:|---|
| **1. Mobilização & Piloto** | Sem. 1–6 | **50** | `R$ 3.551.550,00` (30%) | Cloud/Kafka Zero-Trust (`TPM 2.0`/`mTLS`), parser CAN, camadas **Bronze/Silver**, buffer offline e **baseline real de diesel**. |
| **2. Escala Fase I** | Sem. 7–12 | **300** | `R$ 3.551.550,00` (30%) | Camada **Gold (Star Schema)**, Gêmeo Digital 10 Hz (8 subsistemas), integração Mapas/Clima/Risco, Torre Web e CarPlay. |
| **3. Escala Fase II** | Sem. 13–18 | **650** | `R$ 2.959.625,00` (25%) | **Track AI** em produção (predição de falhas, Score de Risco `< 500 ms`, Eco-Driving, Match de Frete e Hubs/ZMRC). |
| **4. Go-Live & SaaS** | Sem. 19–24 *(+ até M12)* | **650** | `R$ 1.775.775,00` (15%) | Conector ERP/TMS (MDF-e/CT-e), auditoria de ROI por coorte, observabilidade FinOps/DataOps 24x7 (SLA `99,9%`). |
