# Documentação de Engenharia de Dados — Sistema Rota Perfeita (Truck Tracker)

> **Projeto:** Modernização Tecnológica e Plataforma de Dados Logísticos — **Rota Perfeita**  
> **Proponente / Integradora:** Equipe **Truck Tracker** (Proposta `PROP-TT-2026-012`)  
> **Motor de Inteligência Artificial:** **Track AI** *(roteirização dinâmica `< 500 ms`, manutenção preditiva, gestão de risco e eco-driving)*  
> **Escopo da Frota:** **650 caminhões pesados** (`6.825.000 km/mês` estimados · `10.500 km/mês` por veículo)  
> **Investimento Global (Ano 1):** `R$ 11.838.500,00` *(teto `R$ 12.000.000,00`, folga de `R$ 161.500,00` / `1,35%`)*

---

## Sumário

1. [Visão Geral do Projeto e Contexto de Negócio](#1-visão-geral-do-projeto-e-contexto-de-negócio)
2. [Requisitos de Engenharia e Casos de Uso (UML)](#2-requisitos-de-engenharia-e-casos-de-uso-uml)
3. [Arquitetura de Engenharia de Dados (End-to-End & Medallion)](#3-arquitetura-de-engenharia-de-dados-end-to-end--medallion)
4. [Fontes de Dados, Ingestão e Dimensionamento de Volumetria](#4-fontes-de-dados-ingestão-e-dimensionamento-de-volumetria)
5. [Modelagem de Dados (UML, Relacional e Dimensional — Star Schema)](#5-modelagem-de-dados-uml-relacional-e-dimensional--star-schema)
6. [Dicionário de Dados, Contratos de Schema e Os 8 Subsistemas do Gêmeo Digital](#6-dicionário-de-dados-contratos-de-schema-e-os-8-subsistemas-do-gêmeo-digital)
7. [Regras de Negócio, Fórmulas Analíticas e Pipelines da Track AI](#7-regras-de-negócio-fórmulas-analíticas-e-pipelines-da-track-ai)
8. [Qualidade de Dados, Governança, Segurança Zero-Trust e LGPD](#8-qualidade-de-dados-governança-segurança-zero-trust-e-lgpd)
9. [Análise de Viabilidade Econômica, Custos de Dados/TI e Cenários (PROP-TT-2026-012)](#9-análise-de-viabilidade-econômica-custos-de-dadosti-e-cenários-prop-tt-2026-012)
10. [Riscos Técnicos/Financeiros e Papel da Engenharia de Dados na Mitigação](#10-riscos-técnicosfinanceiros-e-papel-da-engenharia-de-dados-na-mitigação)
11. [Cronograma Físico-Financeiro e Entregáveis de Engenharia de Dados (24 Semanas)](#11-cronograma-físico-financeiro-e-entregáveis-de-engenharia-de-dados-24-semanas)

---

## 1. Visão Geral do Projeto e Contexto de Negócio

O sistema **Rota Perfeita**, desenvolvido e integrado pela **Truck Tracker**, é uma plataforma de **Torre de Controle Logística orientada a dados em tempo real** projetada para modernizar **650 caminhões pesados**. A solução integra hardware embarcado (telemetria CAN-Bus SAE J1939/OBD-II, sensores capacitivos de combustível, sensores térmicos de freio/eixo, TPMS de 22 pneus, conjunto **RotaCAM** com 4 câmeras Full-HD IR e central multimídia 10" CarPlay), conectividade híbrida (**Dual-SIM 5G/4G** + **100 terminais satelitais Starlink LEO** para corredores de sombra crítica no Norte e Centro-Oeste), **Gêmeo Digital 1:1** sincronizado a 10 Hz e o motor preditivo **Track AI**.

### 1.1 Dores Operacionais e Papel Estratégico dos Dados

| Dor Operacional | Solução Orientada a Dados (Rota Perfeita + Track AI) | Impacto / Meta Operacional |
|---|---|---|
| **Alto consumo de diesel e desgaste prematuro** | Ingestão CAN J1939/OBD-II + sonda capacitiva de tanque (`±0,2%`) + orientações de Eco-Driving pela **Track AI** | Redução conservadora de **8,5%** no diesel (`R$ 1.180.000/mês` na proposta; meta enterprise de até `-18,8%` a `-21%`) |
| **Frete morto (retorno vazio)** | Pipeline geoespacial de *Match* de Frete de Retorno em tempo real no corredor da rota + integração ERP/TMS (MDF-e/CT-e) | Alocação de cargas de retorno (`R$ 585.000/mês` de receita bruta na proposta; meta >94% de ocupação) |
| **Roubo de carga e sinistros climáticos** | Cruzamento streaming de manchas criminais horárias, radar meteorológico, valor da carga e zonas de sombra | Bloqueio dinâmico automático quando `Score de Risco >= 70` e desvio seguro em `< 500 ms` |
| **Ociosidade por Lei do Descanso (Lei 13.103/2015)** | Orquestração baseada em dados de jornada para *drop-and-hook* em Hubs de revezamento (troca de motorista/carreta) | Operação contínua legalizada até **22h/dia** com auditoria de jornada |
| **Quebras em rodovia e restrições urbanas (ZMRC)** | Gêmeo Digital dos 8 subsistemas mecânicos + manutenção preditiva **Track AI** + recomendação de baldeação para VUC | Redução de panes na estrada e sinistros (`R$ 347.500/mês` estimados na proposta) |

---

## 2. Requisitos de Engenharia e Casos de Uso (UML)

### 2.1 Requisitos Funcionais (RF01 a RF08)

| ID | Domínio de Dados | Requisito Funcional |
|---|---|---|
| **RF01** | Telemetria e Consumo Real | Integrar sensores IoT no tanque e barramento OBD-II/CAN J1939 para calcular em tempo real o custo exato em `R$/km`, ajustando a rota conforme peso atual (PBTC) e altimetria. |
| **RF02** | Telemetria e Restrições Urbanas | Analisar cubagem, peso e restrições municipais (ZMRC) para recomendar baldeação de carreta pesada para veículos menores (VUC/Toco) em hubs urbanos. |
| **RF03** | Motor Preditivo **Track AI** | Monitorar condução (RPM, frenagem brusca, inércia em rampa) via ML e orientar marcha/velocidade ideal na cabine em linguagem simples para economia de diesel. |
| **RF04** | Logística Reversa & Hubs | Identificar caminhões em retorno vazio (frete morto) e alocar cargas compatíveis em tempo real no corredor da rota, rateando o custo operacional. |
| **RF05** | Logística Reversa & Hubs | Calcular janelas e hubs estratégicos para troca de motoristas ou desengate rápido de semirreboques (*drop-and-hook*), operando 24h sem violar a Lei 13.103/2015. |
| **RF06** | Gestão de Risco Dinâmico | Cruzar manchas criminais por faixa horária, severidade climática e tráfego para bloquear rotas perigosas (ex.: madrugada/tempestade) e desviar automaticamente. |
| **RF07** | Motor Preditivo **Track AI** | Processar sinais térmicos/vibração do motor e freios junto às 4 câmeras **RotaCAM** para manutenção preditiva antes de pane na rodovia e eliminação de pontos cegos. |
| **RF08** | Multimídia do Motorista (CarPlay) | Exibir guia visual de faixa estilo rodoviário e avisos sonoros/visuais não-técnicos na central multimídia, seguindo as Heurísticas de Usabilidade de Nielsen. |

### 2.2 Requisitos Não-Funcionais de Engenharia de Dados (RNF01 a RNF05)

| ID | Categoria | Especificação Mensurável / SLA |
|---|---|---|
| **RNF01** | Baixa Latência / Streaming | Recalcular variáveis de tráfego, clima, risco, PBTC e cargas de retorno e atualizar a rota ativa em **`< 500 ms` (p99)** via cluster GPU (**Track AI**). |
| **RNF02** | Conectividade Híbrida & Offline | Operar em malha Dual-SIM 5G/4G + Satélite LEO (Starlink) com buffer local Edge AI (SQLite criptografado) para **zero perda de pacotes** e reconciliação idempotente pós-sombra. |
| **RNF03** | Gêmeo Digital (Digital Twin) | Manter réplica virtual 1:1 de cada caminhão na nuvem (sincronismo de alta frequência até 10 Hz) cobrindo 8 subsistemas mecânicos/eletrônicos. |
| **RNF04** | Segurança Zero-Trust | Criptografar localização, telemetria e manifesto de carga ponta a ponta (`AES-256-GCM` + `mTLS 1.3` + `TPM 2.0`), com detecção de *jamming* e trava autônoma via satélite. |
| **RNF05** | Usabilidade de Cabine (Nielsen) | Interface sem jargão técnico, contraste `>= 7:1` (WCAG AAA), alvos táteis `>= 48 px`, máximo de 1 alerta prioritário por vez, síntese de voz offline e confirmação em 1 toque. |

### 2.3 Diagrama de Casos de Uso (UML)

O diagrama abaixo consolida as interações dos três atores primários do domínio (**Central de Controle**, **Motorista de Caminhão** e **Sensores do Caminhão**) com os casos de uso do Sistema de Gestão Logística:

![Diagrama de Casos de Uso — Sistema de Gestão Logística](./docs/img/diagrama_casos_de_uso_uml.jpg)

#### Matriz de Atores, Casos de Uso e Fluxos de Dados Gerados

| Ator | Casos de Uso (UML) | Relacionamentos | Dados Produzidos / Consumidos |
|---|---|---|---|
| **Central de Controle** | Planejar revezamento de motoristas; Verificar jornada e períodos de descanso; Alocar cargas e reduzir frete morto; Monitorar condução e jornada; Acompanhar indicadores operacionais | `Planejar revezamento` `«include»` `Verificar jornada e períodos de descanso` | Consome KPIs Gold, alertas **Track AI** e estado do Gêmeo Digital; produz ordens de hub, alocações de carga e autorizações VUC. |
| **Motorista de Caminhão** | Conduzir caminhão; Escolher rota; Receber sugestões de rota | `Receber sugestões de rota` `«extend»` `Escolher rota` | Consome rotas otimizadas e orientações de voz/CarPlay da **Track AI**; produz confirmações de alerta, eventos de jornada e acionamentos SOS. |
| **Sensores do Caminhão** | Monitorar consumo de combustível; Medir peso da carga; Monitorar manutenção de peças; Acompanhar troca de pneus | Ingestão contínua IoT/CAN | Produz streams de telemetria CAN J1939, nível de tanque (`±0,2%`), células de carga por eixo, temperatura de freios, pressão/sulco TPMS e eventos RotaCAM. |

---

## 3. Arquitetura de Engenharia de Dados (End-to-End & Medallion)

A arquitetura de dados do **Rota Perfeita** adota um padrão híbrido **Kappa/Medallion Lakehouse**, combinando uma via quente (*Speed Layer* em `< 500 ms` para o Gêmeo Digital e a **Track AI**) com uma via analítica persistente (**Bronze → Silver → Gold**) para auditoria financeira, treinamento de modelos de ML, compliance trabalhista (Lei 13.103/2015) e BI executivo.

```mermaid
flowchart TB
  subgraph EDGE["1. Camada de Borda / Veicular (650 Caminhoes)"]
    CAN["Barramento CAN SAE J1939 / OBD-II"]
    SENS["Sensores: Tanque Capacitivo, Freios, TPMS 22 Pneus, Carga Eixo, Bau"]
    CAM["RotaCAM: 4 Cameras Full-HD IP68 IR + MDVR SSD"]
    JET["Unidade Edge AI (Jetson Orin + TPM 2.0 + Buffer SQLite Cripto)"]
    NET["SD-WAN Hibrido: Dual-SIM 5G/4G + 100 Starlink LEO"]
    APP["AppMotorista / Central 10 pol CarPlay"]
  end

  subgraph EXT["2. Fontes Externas & Corporativas"]
    MAPS["Google Maps Routes & Traffic / OSRM"]
    RISK["Radar Climatico + Inteligencia Criminal SSP/Seguradoras"]
    TMS["ERP / TMS (MDF-e, CT-e) + Bolsas de Frete"]
  end

  subgraph ING["3. Camada de Ingestao (Zero-Trust mTLS 1.3 + AES-256)"]
    MQTT["Broker IoT MQTT / Ingestion Gateway"]
    KAFKA["Apache Kafka (Topicos Particionados por id_veiculo)"]
    CDC["Conectores Batch / CDC (APIs + ERP/TMS)"]
  end

  subgraph PROC["4. Processamento Streaming & Lakehouse (Medallion)"]
    FLINK["Apache Flink (Limpeza, Deduplicacao, Janelas, Geofencing)"]
    BRONZE["Camada Bronze (Raw Imutavel: Parquet/Iceberg)"]
    SILVER["Camada Silver (Conformed, Deduplicado, UTC/WGS84)"]
    GOLD["Camada Gold (Star Schema + Feature Store Track AI)"]
  end

  subgraph AI_DT["5. Inteligencia & Gemeo Digital"]
    DT["Gemeo Digital 1:1 (10 Hz - 8 Subsistemas)"]
    TRACK["Motor Track AI (Cluster GPU NVIDIA / cuOpt / PyTorch < 500ms)"]
  end

  subgraph SERV["6. Camada de Consumo & Operacao"]
    TORRE["Torre de Controle Web (Mapa Brasil + KPIs Real-Time)"]
    BI["BI Executivo & Auditoria Financeira (ROI, Diesel, Frete Morto)"]
  end

  CAN --> JET
  SENS --> JET
  CAM --> JET
  JET <--> APP
  JET <--> NET
  NET <--> MQTT
  MQTT --> KAFKA
  MAPS --> CDC
  RISK --> CDC
  TMS --> CDC
  CDC --> KAFKA

  KAFKA --> FLINK
  KAFKA --> BRONZE
  FLINK --> SILVER
  SILVER --> GOLD

  FLINK --> DT
  DT <--> TRACK
  GOLD --> TRACK
  TRACK --> TORRE
  TRACK --> APP
  DT --> TORRE
  GOLD --> BI
```

### 3.1 Responsabilidades das Camadas Medallion

| Camada | Objetivo | Formato e Particionamento | Retenção Sugerida | Políticas de Qualidade |
|---|---|---|---|---|
| **Bronze (Raw)** | Armazenamento fiel, imutável e auditável de todo payload recebido (CAN/OBD-II, GPS, eventos RotaCAM, respostas de APIs, XMLs MDF-e/CT-e). | Apache Parquet / Delta ou Iceberg particionado por `dt_ingestao/hora` | 24 meses (Hot: 30d; Warm: 180d; Archive: 24m) | Schema-on-read + registro de `ingest_ts`, `source_id`, `payload_hash` e Dead Letter Queue (DLQ) para pacotes corrompidos. |
| **Silver (Trusted)** | Dados limpos, tipados, normalizados em UTC e WGS84, deduplicados (idempotência após reconexão de sombra) e enriquecidos com malha rodoviária e altimetria. | Delta Lake / Iceberg com Z-Order por `(id_veiculo, event_ts)` | 36 meses | Validação via Schema Registry (Avro/Protobuf), remoção de outliers físicos (ex.: velocidade > 140 km/h ou tanque negativo), checagem de completude. |
| **Gold (Curated)** | Tabelas dimensionais (Star Schema), agregações por viagem/trecho/dia, KPIs financeiros e **Feature Store** online/offline da **Track AI**. | Lakehouse Gold + Redis/Postgres-TimescaleDB (Serving `< 50 ms`) | 60 meses (auditoria fiscal/trabalhista) | Reconciliação contábil (`R$/km`, litros abastecidos vs. sonda), SLA de atualização `< 500 ms` (serving) e D+0 horário (BI). |

---

## 4. Fontes de Dados, Ingestão e Dimensionamento de Volumetria

### 4.1 Inventário de Fontes de Dados

| Fonte | Protocolo / Formato | Frequência | Criticidade | Observação de Engenharia |
|---|---|---|---|---|
| **Barramento CAN J1939 / OBD-II** | MQTT sobre mTLS / Protobuf | 10 Hz em borda; 1 Hz nominal p/ Cloud (10 Hz em burst de anomalia) | Crítica | RPM, torque, temperatura óleo/arrefecimento, consumo instantâneo, códigos DTC. |
| **Sensores de Integridade (Kit A.4 + TPMS)** | MQTT / Protobuf | 0,2 Hz a 1 Hz (ou por evento de limiar) | Crítica | Sonda capacitiva de diesel (`±0,2%`), temperatura de freios/eixos, pressão/temperatura de 22 pneus, células de carga, trava de baú. |
| **RotaCAM (4 Câmeras Full-HD IR + DMS)** | Gravação contínua em MDVR SSD local + eventos JSON/clipes H.265 sob demanda | Contínuo local; upload apenas de metadados ADAS/DMS e clipes de incidente | Alta | Evita estourar banda 5G/Starlink; envio de vídeo completo apenas sob gatilho (fadiga, colisão, frenagem brusca, SOS). |
| **Google Maps Routes/Traffic & OSRM** | REST / HTTPS (JSON / Polyline) | Sob demanda + refresh a cada 5 min por rota ativa | Alta | Geometria street-level, tráfego em tempo real, restrições de peso/altura e pedágios por eixo. |
| **Radar Climático & Inteligência Criminal** | REST / Webhook (GeoJSON) | Polling a cada 10–15 min | Alta | Alimenta $I_{clima}(r,t)$ e $I_{crim}(r,h)$ no cálculo do Score de Risco $SR(t)$. |
| **ERP / TMS & Bolsas de Frete** | REST / Webhook / XML (MDF-e, CT-e) | Evento de despacho + polling a cada 5 min | Alta | Manifestos fiscais, valor da carga ($V_{carga}$), janelas de entrega e ofertas de frete de retorno. |

### 4.2 Dimensionamento de Volumetria (650 Caminhões)

Assumindo a operação da proposta (**650 caminhões**, média de **10.500 km/mês** e operação de até **16–22h/dia** com revezamento):

| Fluxo de Dados | Taxa por Caminhão | Taxa Agregada (650 Caminhões) | Volume Diário Estimado (Comprimido) | Volume Mensal Estimado |
|---|---|---|---|---|
| **Telemetria CAN + GPS + Sensores (1 Hz nominal em operação ~18h/dia)** | ~64.800 eventos/dia (~350 B bruto / ~80 B Parquet) | ~650 eventos/seg (pico: 6.500 evt/s em burst 10 Hz) | ~3,4 GB/dia (Bronze Parquet) | ~102 GB/mês |
| **Snapshots Gêmeo Digital (8 subsistemas a cada 5s)** | ~12.960 snapshots/dia | ~130 snapshots/seg | ~1,1 GB/dia | ~33 GB/mês |
| **Eventos RotaCAM ADAS/DMS (metadados + clipes de alerta ~15 s)** | ~4 clipes/dia (~6 MB/clipe) | ~2.600 clipes/dia | ~15,6 GB/dia (Object Storage) | ~468 GB/mês |
| **APIs Externas (Clima, Risco, Tráfego, Bolsas de Frete, ERP/TMS)** | — | ~20–50 req/seg | ~0,5 GB/dia | ~15 GB/mês |
| **Total Estimado em Cloud (Bronze + Silver + Gold + Mídia de Incidentes)** | — | **~800–6.500 evt/seg** | **~20,6 GB/dia** | **~618 GB/mês (~7,4 TB/ano)** |

> **Aderência Orçamentária (Bloco B):** Esse dimensionamento é totalmente compatível com o orçamento do **Bloco B** (`R$ 88.000/mês` / `R$ 1.056.000/ano`: `R$ 46.000/mês` Cloud/GPU elástica, `R$ 27.500/mês` APIs de Mapas/Clima/Risco e `R$ 14.500/mês` Broker IoT MQTT/Kafka, Zero-Trust e Backups), desde que o vídeo bruto das 4 câmeras permaneça no **MDVR SSD embarcado** com upload exclusivamente por evento/demanda.

---

## 5. Modelagem de Dados (UML, Relacional e Dimensional — Star Schema)

### 5.1 Diagrama de Classes do Domínio (UML)

O modelo orientado a objetos abaixo representa as entidades principais do ecossistema **Rota Perfeita**, integrando a **Central de Controle**, **Motorista**, **AppMotorista**, **Carga**, **HubRevezamento** (com classe associativa **ParadaNoHub**), **Caminhao**, **TelemetriaEGemeoDigital**, **TrackAI** e **Rota**:

![Diagrama de Classes UML — Sistema de Gestão Logística Rota Perfeita](./docs/img/diagrama_classes_uml.jpg)

#### Resumo das Classes de Domínio e Mapeamento para Engenharia de Dados

| Classe UML | Atributos Principais | Operações-Chave | Papel no Pipeline de Dados |
|---|---|---|---|
| `CentralDeControle` | `idOperacao`, `frotaAtiva`, `custoMedioKm`, `economiaTotalBRL` | `planejarRevezamento()`, `aprovarFreteRetorno()`, `autorizarBaldeacaoVUC()`, `acompanharIndicadores()` | Agregador executivo (Gold / Torre Web). |
| `Motorista` | `idMotorista`, `nome`, `categoriaCNH`, `minutosAteDescanso` | `conduzirCaminhao()`, `verificarLeiDescanso()`, `confirmarAlertaIA()`, `acionarSOS()` | Dimensão `dim_motorista` (com controle LGPD). |
| `AppMotorista` | `modoNavegacao`, `vozAtiva`, `ultimoAlerta`, `camerasConectadas` | `exibirAlertaEcoDriving()`, `exibirDesvioSeguranca()`, `notificarParadaHub()`, `lerInstrucaoPorVoz()` | Produtor/consumidor na borda (CarPlay 10"). |
| `Caminhao` | `idVeiculo`, `placa`, `modelo`, `capacidadeMaxTons`, `custoAtualKm`, `linkConexao` | `calcularCustoRealKm()`, `atualizarPosicaoGPS()` | Entidade raiz / chave de particionamento no Kafka. |
| `TelemetriaEGemeoDigital` | `nivelCombustivelL`, `pesoAtualTons`, `desgastePecasPct`, `pressaoPneusPSI`, `saudeGeralPct` | `coletarOBD2Criptografado()`, `enviarVia5GSatelite()`, `simularDesgasteNuvem()` | Stream de alta frequência (Bronze/Silver) + estado 10 Hz. |
| `TrackAI` | `latenciaMediaMs`, `limiteScoreRisco`, `modeloPreditivo` | `recalcularRotaSub500ms()`, `preverFalhaMecanica()`, `buscarFreteRetorno()`, `orientarEcoDriving()` | Motor de inferência e otimização (GPU/cuOpt). |
| `Rota` | `idRota`, `origem`, `destino`, `distanciaKm`, `scoreRiscoAtual` | `bloquearTrechoPerigoso()`, `aplicarDesvioSeguro()`, `calcularCustoTotal()` | Dimensão geoespacial + fato de roteirização. |
| `Carga` | `idCarga`, `tipoProduto`, `pesoTons`, `freteRetorno`, `requerVUC` | `alocarFreteRetorno()`, `calcularRateioCusto()`, `sugerirBaldeacaoVUC()` | Origem ERP/TMS (MDF-e/CT-e) + match de retorno. |
| `HubRevezamento` | `idHub`, `nomeLocal`, `rodovia`, `km`, `janelaEncontro` | `validarLeiDescanso()`, `registrarTrocaCarreta()`, `realizarBaldeacaoVUC()` | Dimensão de infraestrutura logística. |
| `ParadaNoHub` | `dataHora`, `responsavelTroca`, `tipoOperacao` | `registrarEvento()` | Tabela fato de eventos de troca/baldeação/check-up. |

### 5.2 Modelo Dimensional (Star Schema — Camada Gold / Data Warehouse)

Para suportar análises de viabilidade (diesel, frete morto, ROI por caminhão, compliance da Lei do Descanso e confiabilidade mecânica), a camada **Gold** segue modelagem dimensional em estrela:

```mermaid
erDiagram
  DIM_TEMPO {
    int sk_tempo PK
    date data_completa
    int ano
    int mes
    int dia
    int hora
    string faixa_horaria
    boolean fim_de_semana
  }

  DIM_CAMINHAO {
    int sk_caminhao PK
    string id_veiculo
    string placa
    string modelo
    float capacidade_max_tons
    boolean possui_starlink_leo
    string status_operacional
    date dt_instalacao_kit
  }

  DIM_MOTORISTA {
    int sk_motorista PK
    string id_motorista
    string nome_mascarado_lgpd
    string categoria_cnh
    boolean habilitacao_mopp
  }

  DIM_CARGA {
    int sk_carga PK
    string id_carga
    string tipo_produto
    float peso_tons
    float valor_segurado_brl
    boolean flg_frete_retorno
    boolean flg_requer_vuc
  }

  DIM_ROTA {
    int sk_rota PK
    string id_rota
    string origem
    string destino
    string rodovia_principal
    float distancia_planejada_km
    float indice_relevo_medio
  }

  DIM_HUB {
    int sk_hub PK
    string id_hub
    string nome_local
    string rodovia_km
    string uf
    boolean suporte_vuc
  }

  DIM_SUBSISTEMA {
    int sk_subsistema PK
    int numero_subsistema
    string chave_subsistema
    string nome_subsistema
    string sensor_origem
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
    float consumo_medio_kml
    float custo_total_liquido_brl
    float custo_real_km_brl
    float receita_frete_retorno_brl
    float economia_diesel_brl
    int score_risco_max
    int qtd_desvios_track_ai
  }

  FATO_SAUDE_SUBSISTEMA {
    bigint sk_leitura PK
    int sk_tempo FK
    int sk_caminhao FK
    int sk_subsistema FK
    float integridade_pct
    float temperatura_c
    float pressao_bar_psi
    float vibracao_g
    boolean flg_anomalia_preditiva
    float prob_falha_7d
  }

  FATO_PARADA_HUB {
    bigint sk_parada PK
    int sk_tempo FK
    int sk_caminhao FK
    int sk_motorista FK
    int sk_hub FK
    string tipo_operacao
    int minutos_ate_descanso
    boolean flg_conforme_lei_13103
    float economia_baldeacao_brl
  }

  FATO_ALERTA_TRACK_AI {
    bigint sk_alerta PK
    int sk_tempo FK
    int sk_caminhao FK
    int sk_motorista FK
    int sk_rota FK
    string categoria_alerta
    int prioridade
    int latencia_calculo_ms
    boolean flg_confirmado_cabine
  }

  DIM_TEMPO ||--o{ FATO_OPERACAO_VIAGEM : ocorre_em
  DIM_CAMINHAO ||--o{ FATO_OPERACAO_VIAGEM : executa
  DIM_MOTORISTA ||--o{ FATO_OPERACAO_VIAGEM : conduz
  DIM_CARGA ||--o{ FATO_OPERACAO_VIAGEM : transporta
  DIM_ROTA ||--o{ FATO_OPERACAO_VIAGEM : percorre

  DIM_TEMPO ||--o{ FATO_SAUDE_SUBSISTEMA : medido_em
  DIM_CAMINHAO ||--o{ FATO_SAUDE_SUBSISTEMA : possui
  DIM_SUBSISTEMA ||--o{ FATO_SAUDE_SUBSISTEMA : monitora

  DIM_TEMPO ||--o{ FATO_PARADA_HUB : registra_em
  DIM_CAMINHAO ||--o{ FATO_PARADA_HUB : para_em
  DIM_MOTORISTA ||--o{ FATO_PARADA_HUB : participa
  DIM_HUB ||--o{ FATO_PARADA_HUB : recebe

  DIM_TEMPO ||--o{ FATO_ALERTA_TRACK_AI : emitido_em
  DIM_CAMINHAO ||--o{ FATO_ALERTA_TRACK_AI : refere_se
  DIM_MOTORISTA ||--o{ FATO_ALERTA_TRACK_AI : notifica
  DIM_ROTA ||--o{ FATO_ALERTA_TRACK_AI : impacta
```

---

## 6. Dicionário de Dados, Contratos de Schema e Os 8 Subsistemas do Gêmeo Digital

### 6.1 Contrato de Evento de Telemetria (`topic: telemetry.can.raw.v1`)

Todos os eventos trafegam com **chave de partição = `id_veiculo`** (garantindo ordenação cronológica por caminhão) e `event_id` UUIDv7 para deduplicação idempotente na camada Silver após períodos de buffer offline.

```json
{
  "event_id": "01938c7e-4b2a-7c10-9a11-8f2d3e4c5a6b",
  "schema_version": "1.0.0",
  "id_veiculo": "CAM-01",
  "placa": "RPT-1A01",
  "id_motorista": "MOT-001",
  "event_ts_utc": "2026-12-03T19:45:12.100Z",
  "connectivity_link": "STARLINK_LEO_5G",
  "offline_buffered": false,
  "gps": {
    "lat": -22.64816,
    "lng": -44.95510,
    "heading_deg": 62.4,
    "speed_kmh": 70.2,
    "altitude_m": 512.0
  },
  "can_j1939": {
    "rpm": 1340,
    "instant_km_l": 2.42,
    "oil_temp_c": 88.5,
    "turbo_bar": 2.1,
    "vibration_g": 0.14,
    "brake_max_temp_c": 138.0,
    "air_line_bar": 8.4,
    "battery_v": 28.1
  },
  "sensors": {
    "fuel_tank_l": 412.0,
    "arla32_pct": 74.0,
    "load_tons": 28.4,
    "tpms_avg_psi": 115.0,
    "cargo_lock_sealed": true
  },
  "security": {
    "tpm_attestation_ok": true,
    "jamming_detected": false
  }
}
```

### 6.2 Catálogo dos 8 Subsistemas do Gêmeo Digital (`dim_subsistema`)

Conforme implementado no protótipo do **Rota Perfeita**, cada um dos 650 caminhões possui uma réplica digital com **8 subsistemas instrumentados**:

| Nº | Chave (`chave_subsistema`) | Subsistema Monitorado | Sensor / Origem de Dados | Métricas Principais Ingeridas | Gatilho Preditivo (**Track AI**) |
|---:|---|---|---|---|---|
| **1** | `engine` | Motor Turbo-Diesel & Injeção | CAN SAE J1939 | Temp. óleo (°C), pressão turbo (bar), vibração (g), km p/ revisão | Superaquecimento ou vibração anômala |
| **2** | `gearbox` | Transmissão Automatizada & Embreagem | Sensor TCU (Caixa 12 Vel.) | Temp. fluido (°C), desgaste disco (%), padrão de trocas | Patinação ou aquecimento de fluido |
| **3** | `tanks` | Tanques de Diesel Duplos & Arla 32 | Sonda Ultrassônica/Capacitiva (`±0,2%`) | Volume tanque (L), vazão (km/L), nível Arla 32 (%) | Queda brusca de nível (vazamento/furto) |
| **4** | `starlink` | Antena Starlink LEO + Câmeras RotaCAM | SD-WAN + MDVR 4 Câmeras PoE IR | Latência (ms), uptime (%), status 4 câmeras e gravação SSD | Perda de link simultânea (*jamming*) ou obstrução de lente |
| **5** | `coupling` | Quinta Roda, Pino-Rei & Suspensão Ar | Células de Carga por Eixo + Trava | PBTC/peso atual (t), status trava antifurto, pressão bolsas ar (bar) | Sobrecarga por eixo ou abertura não autorizada |
| **6** | `battery` | Sistema 24V, Alternador & Edge AI TPM | Jetson Orin + Chip TPM 2.0 | Tensão (V), temp. GPU borda (°C), integridade cripto AES-256, SoH (%) | Queda de tensão ou falha de atestação TPM |
| **7** | `brakes` | Freios Pneumáticos ABS/EBS (6 Eixos) | Sensores Térmicos + Espessura Lonas | Temp. máx. tambores/discos (°C), linha ar (bar), vida útil lonas (%) | Degradação térmica (ex.: eixo a `214 °C` → alerta vermelho) |
| **8** | `tires` | Conjunto de 22 Pneus (TPMS) | Sensores sem fio TPMS | Pressão (PSI), temp. banda (°C), sulco médio (mm) | Subcalibragem (`+3%` gasto diesel) ou risco de estouro |

---

## 7. Regras de Negócio, Fórmulas Analíticas e Pipelines da Track AI

### 7.1 Custo Total Líquido da Rota ($CT_{rota}$) e Custo Real por km ($C_{km}$)

As regras de cálculo executadas na camada de processamento e no motor **Track AI** seguem exatamente a formulação do sistema (com coeficientes calibrados no código: $\alpha = 0{,}28$, $\beta = 0{,}12$ e $C_{manut} = 0{,}92\text{ R\$/km}$):

$$CT_{rota} = \sum_{i=1}^{n} d_i \cdot \left[ \frac{P_{diesel}}{\eta_0} \cdot \left(1 + \alpha \cdot \frac{M_{carga,i}}{M_{max}} + \beta \cdot I_{relevo,i}\right) + C_{manut,i} \right] + C_{pedagio}(E) + C_{motorista}(t) + C_{baldeacao} - R_{retorno}$$

$$C_{km} = \frac{CT_{rota}}{\sum_{i=1}^{n} d_i}$$

### 7.2 Score de Risco Dinâmico ($SR(t) \in [0, 100]$)

Calculado continuamente pela **Track AI** sobre os trechos ativos:

$$SR(t) = \min\Big(100,\; 100 \cdot \big(0{,}35 \cdot I_{crim}(r,h) + 0{,}25 \cdot I_{clima}(r,t) + 0{,}20 \cdot V_{carga} + 0{,}10 \cdot F_{condutor}(t) + 0{,}10 \cdot S_{sombra}(r)\big)\Big)$$

- **Gatilho de Bloqueio Automático (`RF06`):** Quando $SR(t) \ge 70$, o trecho $r$ é bloqueado dinamicamente no grafo rodoviário e a **Track AI** recalcula o desvio seguro em **`< 500 ms`**, enviando atualização simultânea para a Torre de Controle e para o **AppMotorista** (CarPlay com leitura por voz).

### 7.3 Fluxo de Decisão em Tempo Real da Track AI (`< 500 ms`)

```mermaid
sequenceDiagram
  autonumber
  participant IOT as Sensores CAN / OBD-II / Starlink
  participant TWIN as Gemeo Digital (10 Hz - Cloud)
  participant AI as Motor Track AI (GPU / cuOpt)
  participant TORRE as Torre de Controle Web
  participant CAR as AppMotorista (CarPlay Cabine)

  IOT->>TWIN: Telemetria criptografada mTLS/AES-256 (GPS, Peso, RPM, Freios)
  TWIN->>AI: Atualiza estado + cruza clima, mancha criminal e fretes

  alt Score de Risco >= 70 (Ex: BR-116 Serra 22h + Chuva)
    AI->>AI: Bloqueia trecho e recalcula desvio BR-040 (< 500 ms)
    AI-->>TORRE: Atualiza mapa, banner de alerta e KPI Risco (86 -> 19)
    AI-->>CAR: Push de desvio seguro + alerta simples + instrucao por voz
    CAR-->>IOT: Confirma recebimento via link redundante 5G/Starlink
  else Retorno Vazio Detectado (Ex: CAM-04 na BR-050)
    AI->>AI: Match geoespacial de carga no corredor (< 500 ms)
    AI-->>TORRE: Exibe oportunidade de frete de retorno (+R$ 6.400)
    TORRE->>AI: Operador aprova alocacao da carga
    AI-->>CAR: Atualiza parada de coleta no guia de rota
  else Anomalia Preditiva no Gemeo Digital (Freio Eixo 2 a 214 C)
    TWIN->>AI: Sinaliza degradacao termica antes de pane
    AI-->>TORRE: Destaca subsistema #7 em vermelho e sugere Hub
    TORRE->>TWIN: Agenda check-up preventivo no proximo Hub
    AI-->>CAR: Notifica motorista com orientacao de parada segura
  end
```

---

## 8. Qualidade de Dados, Governança, Segurança Zero-Trust e LGPD

### 8.1 Dimensões de Qualidade de Dados (Data Quality Gates)

| Dimensão | Regra / Validação Automatizada | Ação em Caso de Falha |
|---|---|---|
| **Completude** | Campos obrigatórios (`id_veiculo`, `event_ts_utc`, `lat`, `lng`, `fuel_tank_l`) não nulos. | Roteamento para tópico DLQ (`telemetry.can.dlq`) + alerta de falha de sensor. |
| **Unicidade / Idempotência** | Deduplicação por `event_id` (UUIDv7) na camada Silver após reconexão de buffer offline. | Descarte silencioso de duplicatas; log de métrica de retransmissão. |
| **Acurácia Física** | Validação de faixas plausíveis (ex.: sonda capacitiva `±0,2%`, `0 <= speed_kmh <= 140`, `lat/lng` dentro do polígono Brasil). | Flag `dq_outlier = true` + quarentena antes de alimentar modelos da **Track AI**. |
| **Pontualidade (Freshness)** | Latência ponta a ponta de ingestão + inferência **Track AI** `< 500 ms` (p99) com link ativo. | Alerta SRE/DataOps se p99 > 500 ms por 2 min consecutivos. |
| **Consistência Financeira** | Reconciliação diária entre litros consumidos (sonda CAN) × notas de abastecimento × `R$/km` faturado. | Disparo de auditoria de desvio de combustível/fraude. |

### 8.2 Segurança Zero-Trust e Conformidade LGPD

- **Autenticação de Hardware (`TPM 2.0`):** Cada gateway CAN/Edge AI possui certificado X.509 armazenado em chip **TPM 2.0**, autenticando-se via **mTLS 1.3** no broker MQTT/Kafka.
- **Criptografia Ponta a Ponta:** Payloads de telemetria, localização e manifestos de carga cifrados em trânsito (`TLS 1.3`) e em repouso (`AES-256-GCM`, inclusive no cache SQLite embarcado).
- **Antijamming e Resposta Autônoma:** Monitoramento contínuo de queda simultânea de sinal 5G/GPS/Starlink; disparo automático de alerta de segurança e protocolo de trava satelital.
- **LGPD (Lei 13.709/2018):**
  - Dados pessoais de motoristas (`nome`, `CNH`, biometria facial/fadiga DMS da câmera interna) armazenados com pseudonimização (`id_motorista`) nas camadas analíticas Silver/Gold.
  - Controle de acesso baseado em papéis (**RBAC**) e trilha de auditoria para visualização de vídeos **RotaCAM** (retenção curta de clipes de cabine salvo incidentes com base legal de segurança viária).

---

## 9. Análise de Viabilidade Econômica, Custos de Dados/TI e Cenários (PROP-TT-2026-012)

Esta seção consolida os números auditados da proposta **PROP-TT-2026-012** e da **Análise de Viabilidade Econômica**, garantindo alinhamento entre a arquitetura de Engenharia de Dados e as restrições orçamentárias reais do contrato.

### 9.1 Orçamento Consolidado por Bloco (Ano 1 — 650 Caminhões)

| Bloco | Descrição | Valor (`BRL`) | % do Total | Por Caminhão (`BRL`) |
|---|---|---:|---:|---:|
| **A** | Tecnologia Embarcada nos Caminhões (Hardware IoT, RotaCAM, Sensores, Conectividade, Instalação 24V, 20 kits RMA) | `R$ 7.704.500,00` | **65,1%** | `R$ 11.853,08` |
| **B** | Infraestrutura Cloud, GPU, APIs e Broker IoT/Kafka (12 meses) | `R$ 1.056.000,00` | **8,9%** | `R$ 1.624,62` |
| **C** | Equipe Truck Tracker (Engenharia Web/CarPlay/IoT, **Track AI**, Implantação ERP/TMS e SaaS 12m) | `R$ 3.078.000,00` | **26,0%** | `R$ 4.735,38` |
| — | **Total Global (Ano 1)** *(folga de `R$ 161.500,00` / `1,35%` abaixo do teto de `R$ 12M`)* | **`R$ 11.838.500,00`** | **100,0%** | **`R$ 18.213,08`** |

### 9.2 Detalhamento dos Blocos de Hardware (A), Dados/Cloud (B) e Engenharia (C)

#### Bloco A — Tecnologia Embarcada (Faturamento Direto ao Cliente)

| Cód. | Item | Qtd. | Unitário (`BRL`) | Subtotal (`BRL`) | % do Bloco |
|---|---|---:|---:|---:|---:|
| **A.1** | Central multimídia 10" CarPlay | 650 | `R$ 1.480,00` | `R$ 962.000,00` | 12,5% |
| **A.2** | Gateway de telemetria CAN J1939 + Edge AI | 650 | `R$ 2.200,00` | `R$ 1.430.000,00` | 18,6% |
| **A.3** | Conjunto RotaCAM (4 câmeras Full-HD IP68 IR + MDVR SSD) | 650 | `R$ 2.900,00` | `R$ 1.885.000,00` | 24,5% |
| **A.4** | Kit de sensores (diesel capacitivo, térmico freios/eixo, trava baú) | 650 | `R$ 1.950,00` | `R$ 1.267.500,00` | 16,5% |
| **A.5** | Conectividade Dual-SIM 5G/4G + contingência M2M (12m) | 650 | `R$ 1.620,00` | `R$ 1.053.000,00` | 13,7% |
| **A.6** | Terminal satelital Starlink Mobilidade (corredores de sombra) | 100 | `R$ 3.200,00` | `R$ 320.000,00` | 4,2% |
| **A.7** | Instalação eletroeletrônica 24V e calibração individual | 650 | `R$ 920,00` | `R$ 598.000,00` | 7,8% |
| **A.8** | Kits de reposição imediata (RMA — 3,1% da frota) | 20 | `R$ 9.450,00` | `R$ 189.000,00` | 2,5% |
| — | **Total do Bloco A** | — | — | **`R$ 7.704.500,00`** | **100,0%** |

#### Bloco B — Infraestrutura de Dados, Cloud, GPU e APIs (12 Meses)

| Cód. | Componente de Infraestrutura de Dados | Mensal (`BRL`) | Anual (`BRL`) |
|---|---|---:|---:|
| **B.1** | Cluster Cloud Elástico + GPU sob demanda (**Track AI**, Roteirização, Gêmeo Digital) | `R$ 46.000,00` | `R$ 552.000,00` |
| **B.2** | Licenças Google Maps Platform (Routes/Traffic), Radar Climático e Inteligência de Risco | `R$ 27.500,00` | `R$ 330.000,00` |
| **B.3** | Broker IoT Alta Disponibilidade (MQTT/Kafka), Segurança Zero-Trust (mTLS/WAF) e Backups | `R$ 14.500,00` | `R$ 174.000,00` |
| — | **Total do Bloco B** | **`R$ 88.000,00`** | **`R$ 1.056.000,00`** |

#### Bloco C — Equipe Truck Tracker e DRE do Contrato (Ano 1)

- **Entregáveis:** Torre de Controle Web (`C.1: R$ 760.000`), App CarPlay & Parser CAN/RotaCAM (`C.2: R$ 620.000`), Motor **Track AI** (`C.3: R$ 490.000`), Implantação/Integração ERP-TMS (`C.4: R$ 350.000`) e SaaS 24x7 (`C.5: R$ 858.000` = `R$ 110/caminhão/mês`).
- **Squad Dedicada (8 profissionais × 12 meses = `R$ 1.284.000,00`):** 1 Arquiteto/Tech Lead (`R$ 18k/mês`), 2 Full-Stack (`R$ 26k/mês`), 2 Mobile/CarPlay & Embarcados CAN (`R$ 28k/mês`), **1 Engenheiro de Dados & Machine Learning (`R$ 15k/mês` / `R$ 180k/ano`)**, 1 UX/QA Hardware (`R$ 10k/mês`) e 1 Coordenador de Campo/Suporte N3 (`R$ 10k/mês`).

| Linha Financeira (DRE Truck Tracker — Ano 1) | Valor (`BRL`) | % da Receita |
|---|---:|---:|
| Receita Bruta Bloco C (Engenharia + SaaS) | `R$ 3.078.000,00` | 100,0% |
| (-) Impostos sobre NF (estimativa 14,0%) | `- R$ 430.920,00` | -14,0% |
| (-) Custo Direto da Squad (8 prof. × 12m) | `- R$ 1.284.000,00` | -41,7% |
| (-) Despesas Operacionais | `- R$ 141.080,00` | -4,6% |
| **(=) Lucro Líquido Truck Tracker — Ano 1** *(10,3% do contrato total)* | **`R$ 1.222.000,00`** | **39,7%** |
| *(+) Recorrência Ano 2 (ARR SaaS)* | `R$ 858.000,00/ano` | *Lucro líq. est. `R$ 471.900/ano`* |

### 9.3 Benefícios Mensais e Análise de Sensibilidade em 3 Cenários (Transportadora)

Base operacional: **650 caminhões × 10.500 km/mês = 6.825.000 km/mês**.

| Benefício (Proposta Original) | Natureza | Mensal (`BRL`) | Por Caminhão (`BRL`) | % do Total |
|---|---|---:|---:|---:|
| Economia de diesel (`-8,5%`) | Economia de custo | `R$ 1.180.000,00` | `R$ 1.815,38` | 55,9% |
| Frete morto (carga de retorno) | Receita bruta | `R$ 585.000,00` | `R$ 900,00` | 27,7% |
| Manutenção preditiva e sinistros | Economia de custo | `R$ 347.500,00` | `R$ 534,62` | 16,4% |
| **Total Mensal Consolidado** | — | **`R$ 2.112.500,00`** | **`R$ 3.250,00`** | **100,0%** |

Considerando **três cenários de estresse** (Proposta original; **Ajustado** aplicando margem líquida de `30%` sobre o frete de retorno em vez de receita integral; **Conservador** reduzindo economia de diesel para `5,0%`, metade da economia de manutenção e margem `30%` no frete) e a **instalação gradual** (50 caminhões na Semana 6, 300 na Semana 12 e 650 na Semana 18):

| Indicador Financeiro | Cenário Proposta | Cenário Ajustado | Cenário Conservador |
|---|---:|---:|---:|
| Redução de diesel | 8,5% | 8,5% | 5,0% |
| Benefício mensal pleno (`BRL`) | `R$ 2.112.500` | `R$ 1.703.000` | `R$ 1.043.368` |
| Payback com benefício pleno (meses) | **5,6** | **7,0** | **11,3** |
| ROI do Ano 1 (benefício pleno) | **114,1%** | **72,6%** | **5,8%** |
| ROI do Ano 1 (com instalação gradual) | **65,7%** | **33,6%** | **-18,2%** |
| Payback com instalação gradual (mês) | **Mês 9** | **Mês 10** | **Mês 15** |
| Saldo acumulado em 24 meses (`BRL`) | **`R$ 31.209.950`** | **`R$ 22.494.152`** | **`R$ 8.454.537`** |

> **Ponto de Equilíbrio do Diesel:** Para pagar o projeto em 12 meses com benefício pleno, basta uma redução de diesel de **0,4%** (no critério da proposta) ou **3,3%** (com margem de 30% no frete de retorno), demonstrando folga robusta frente à meta de 8,5%. Todos os 13 indicadores da proposta foram auditados e conferem aritmeticamente (tolerância `<= 0,5%`), incluindo o custo do Ano 2 de `R$ 1.914.000` (`R$ 245,38/caminhão/mês` = SaaS + Cloud).

---

## 10. Riscos Técnicos/Financeiros e Papel da Engenharia de Dados na Mitigação

| Risco Identificado | Situação / Impacto Financeiro | Ação de Mitigação pela Engenharia de Dados |
|---|---|---|
| **Premissa de Diesel (`R$ 2,03/km` implícito)** | Economia de `R$ 1,18M/mês` (`-8,5%`) assume gasto atual de `R$ 13,88M/mês` em diesel. | Instrumentar **baseline real de consumo** na camada Gold durante o piloto de **50 caminhões (Marco 1 — Semana 6)** antes de liberar o rollout total. |
| **Frete de Retorno como Receita Bruta** | `R$ 585k/mês` entram como lucro integral; com margem de 30%, ROI simples cai de `114,1%` para `72,6%`. | Modelar na `fato_operacao_rota` o **rateio real de custo marginal** (diesel extra + pedágio + motorista) para reportar **margem líquida real** de cada frete de retorno. |
| **Instalação Gradual (24 Semanas)** | Benefício só ocorre nos veículos já instalados; ROI Ano 1 cai para `65,7%` (proposta) ou `33,6%` (ajustado). | Rastrear `dt_instalacao_kit` na `dim_caminhao` para medir ROI por coorte (Lote 50 → Lote 300 → Lote 650). |
| **Teto Orçamentário & Câmbio** | Folga de `R$ 161.500` (`1,35%`); alta cambial ~`2,8%` já pressiona o teto de `R$ 12M`. | Otimizar custos de Cloud/GPU (FinOps no Bloco B: auto-scaling GPU, compressão Parquet/Zstd, armazenamento local MDVR) para evitar estouro operacional. |
| **Custos Ocultos do Ano 2** | Ano 2 (`R$ 1,914M`) não contempla renovação de chips M2M, mensalidade Starlink e reposição pós-garantia. | Dashboard FinOps na camada Gold monitorando consumo de dados por SIM/Starlink e taxa de falha de hardware (RMA > 3,1%) para previsão orçamentária do Ano 2. |
| **Premissas Fiscais/Encargos (Truck Tracker)** | Margem de `39,7%` depende de alíquota de 14% e encargos da squad (a 18%, lucro cai para `R$ 1.098.880` / `35,7%`). | Automação de faturamento por marcos e monitoramento de horas/esforço da squad de engenharia. |

---

## 11. Cronograma Físico-Financeiro e Entregáveis de Engenharia de Dados (24 Semanas)

| Marco | Prazo | Escala de Frota | Desembolso (`BRL` / %) | Entregáveis-Chave de Engenharia de Dados & Track AI |
|---|---|---:|---:|---|
| **Marco 1 — Mobilização & Piloto** | Semanas 1–6 | **50 caminhões** | `R$ 3.551.550,00` (30%) | Provisionamento Cloud/Kafka/MQTT Zero-Trust (`TPM 2.0`/`mTLS`), parser CAN J1939, camadas **Bronze/Silver**, validação do buffer offline e **medição de baseline real de diesel**. |
| **Marco 2 — Escala Industrial Fase I** | Semanas 7–12 | **300 caminhões** (+250) | `R$ 3.551.550,00` (30%) | Camada **Gold (Star Schema)** operacional, Gêmeo Digital 10 Hz dos 8 subsistemas, integração Google Maps/Clima/Risco e dashboards da Torre de Controle + CarPlay. |
| **Marco 3 — Escala Nacional Fase II** | Semanas 13–18 | **650 caminhões** (+350) | `R$ 2.959.625,00` (25%) | Ativação em produção dos modelos da **Track AI** (manutenção preditiva, Score de Risco `< 500 ms`, Eco-Driving, Match de Frete de Retorno e Orquestração de Hubs/ZMRC). |
| **Marco 4 — Operação Assistida & SaaS** | Semanas 19–24 *(+ suporte até Mês 12)* | **650 ativos** | `R$ 1.775.775,00` (15%) | Conector ERP/TMS (MDF-e/CT-e) homologado, auditoria de ROI por coorte, observabilidade FinOps/DataOps 24x7 (SLA `99,9%`) e Go-Live Nacional. |
| **Total Contratual** | **12 Meses** | **650 Caminhões** | **`R$ 11.838.500,00` (100%)** | **Plataforma Completa Rota Perfeita + Track AI + Gêmeo Digital + Suporte 24x7** |
