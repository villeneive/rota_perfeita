# Rota Perfeita — Arquitetura Enterprise, SRS & Protótipo

Documentação executiva e de engenharia do sistema **Rota Perfeita** (Torre de Controle Logística com IA Preditiva, Gêmeo Digital, Telemetria Satelital LEO e Multimídia de Cabine).

- **Aplicação Web Pronta (HTML + CSS + JS Externos):** [`index.html`](./index.html) · [`style.css`](./style.css) · [`script.js`](./script.js)
- **Proposta de Engenharia de Software (IFAC — SRS, UML & Viabilidade):** [`PROPOSTA_ENGENHARIA_DE_SOFTWARE.md`](./PROPOSTA_ENGENHARIA_DE_SOFTWARE.md) · [`Proposta_Engenharia_de_Software_Rota_Perfeita.pdf`](./Proposta_Engenharia_de_Software_Rota_Perfeita.pdf)
- **Documentação de Engenharia de Dados (Track AI & Proposta `PROP-TT-2026-012`):** [`DOCUMENTACAO_ENGENHARIA_DE_DADOS.md`](./DOCUMENTACAO_ENGENHARIA_DE_DADOS.md) · [`Documentacao_Engenharia_de_Dados_Rota_Perfeita.pdf`](./Documentacao_Engenharia_de_Dados_Rota_Perfeita.pdf)

---

## 1. Proposta Comercial e Justificativa Técnica

### 1.1 Problema vs. Solução (Base: Frota de 500 Caminhões Pesados)

| Dor Operacional | Solução Rota Perfeita | Impacto / ROI Mensurável |
|---|---|---|
| Alto consumo de diesel e desgaste prematuro | Telemetria OBD-II/CAN J1939 + sensores capacitivos de tanque + Copiloto Eco-Driving Track AI | Redução de R$ 5,94/km para **R$ 4,82/km** (-18,8% a -21%) |
| Frete morto (retorno vazio ~38% das viagens) | Motor geoespacial de Match de Retorno em tempo real no corredor da rota | Ocupação de retorno elevada para **>94%** (+28% margem líquida) |
| Roubo de carga e sinistros climáticos | Bloqueio dinâmico de rodovias por mancha criminal horária + radar meteorológico + trava satelital | **-92% em sinistros** e -35% no prêmio de seguro (RCTR-C/RC-DC) |
| Ociosidade por Lei do Descanso (Lei 13.103/2015) | Orquestração *drop-and-hook* em Hubs de revezamento (troca de carreta/motorista) | Ativo rodando **22h/dia** legalmente (+40% giro de frota) |
| Restrições urbanas de peso (ZMRC) e quebras | Sugestão automática de baldeação p/ VUC + Manutenção Preditiva via Gêmeo Digital | **-78% em panes na estrada** e -22% no custo de última milha |

- **Payback Estimado:** 7,4 meses | **ROI em 24 meses:** 342% (economia líquida anual projetada: R$ 54,8 milhões).

### 1.2 Stack Tecnológica Enterprise

- **IA Preditiva ("Track AI") & Roteirização:** Cluster Cloud GPU NVIDIA H200 + NVIDIA cuOpt (VRP dinâmico `< 500 ms`) + PyTorch / TensorRT + Apache Kafka & Apache Flink.
- **Digital Twin (Gêmeo Digital):** NVIDIA Omniverse / Azure Digital Twins sincronizado a 10 Hz por veículo (motor, freios, pneus TPMS, suspensão e consumo).
- **Telemetria IoT & Borda (Edge AI):** Módulo embarcado NVIDIA Jetson Orin Nano + interface CAN-Bus SAE J1939 / OBD-II + sensor ultrassônico/capacitivo de diesel (`±0,2%`) + **RotaCAM** (4 câmeras PoE Full-HD IR com visão computacional ADAS/DMS).
- **Conectividade Híbrida:** Antenas planas **Starlink Flat High Performance (LEO)** em movimento + Dual-SIM 5G Multi-Operadora com failover SD-WAN sub-segundo + cache SQLite criptografado em borda.
- **Segurança & Cabine:** HSM Automotivo TPM 2.0, mTLS 1.3 + AES-256-GCM; Central Multimídia 10" antirreflexo Android Automotive com síntese e comando de voz offline.

### 1.3 Orçamento Estimado — Ano 1 (500 Caminhões)

| Categoria | Investimento (Ano 1) | Justificativa Técnica |
|---|---|---|
| Infraestrutura Cloud & Cluster GPU IA | R$ 4.800.000 | Instâncias NVIDIA H200 redundantes multi-região, streaming Kafka/Flink e réplicas Digital Twin em tempo real (`<500 ms` p99). |
| Hardware IoT, RotaCAM & Satélite LEO | R$ 11.250.000 | Kits por caminhão (Jetson Orin Edge, terminal Starlink móvel, 4 câmeras RotaCAM IR, leitor CAN J1939, sensores de tanque e TPM 2.0). |
| Desenvolvimento & Engenharia Sênior | R$ 6.400.000 | Squads dedicadas (Arquitetura Distribuída, MLOps/Visão Computacional, Engenharia Embarcada CAN, UX Cabine Nielsen, SecOps). |
| Licenças de APIs & Dados Externos | R$ 1.550.000 | Mapas HD logísticos (restrição de altura/peso/pedágio por eixo), radar meteorológico hiperlocal, bases de inteligência criminal SSP/seguradoras e bolsas de frete. |
| **Total CAPEX + OPEX Ano 1** | **R$ 24.000.000** | **Retorno bruto anual de ~R$ 54,8M em economia de diesel, frete de retorno e queda de sinistralidade.** |

### 1.4 Cronograma Macro de Execução (12 Sprints / 24 Semanas)

| Fase | Sprints | Entregáveis Principais | Marco |
|---|---|---|---|
| 1. Fundação & Telemetria Edge | Sprints 1–3 | Ingestão CAN/OBD-II + sensores de tanque, failover 5G/Starlink e segurança mTLS/TPM 2.0 | Telemetria Real-Time |
| 2. Gêmeo Digital & Track AI | Sprints 4–6 | Réplica Digital Twin da frota, modelos preditivos de falha/consumo e motor NVIDIA cuOpt (`<500 ms`) | Motor Preditivo Ativo |
| 3. Reversa, Hubs & Risco | Sprints 7–9 | Match de frete de retorno, orquestrador de revezamento/baldeação VUC e bloqueio dinâmico de risco | Torre de Controle Web |
| 4. Cabine UX & Rollout Nacional | Sprints 10–12 | Multimídia GPS + RotaCAM validado pelas Heurísticas de Nielsen, piloto em 50 carretas e escala p/ 500 | **Go-Live Nacional** |

---

## 2. Engenharia de Requisitos (SRS Enxuto)

### 2.1 Requisitos Funcionais (RF01 a RF08)

| ID | Módulo | Requisito Funcional |
|---|---|---|
| **RF01** | Telemetria e Consumo Real | Integrar sensores IoT no tanque e barramento OBD-II/CAN J1939 para calcular em tempo real o gasto exato em `R$/km`, ajustando a rota conforme peso atual (PBTC) e altimetria. |
| **RF02** | Telemetria e Consumo Real | Analisar cubagem, peso e restrições municipais (ex: ZMRC) para recomendar baldeação de carreta pesada para caminhões menores (VUC/Toco) em hubs urbanos. |
| **RF03** | Track AI Preditiva | Monitorar condução (RPM, frenagem brusca, inércia em rampa) via ML e orientar marcha/velocidade ideal na cabine em linguagem simples para economia de diesel. |
| **RF04** | Logística Reversa & Hubs | Identificar caminhões em retorno vazio (frete morto) e alocar cargas compatíveis em tempo real no corredor da rota, rateando o custo operacional. |
| **RF05** | Logística Reversa & Hubs | Calcular janelas e hubs estratégicos para troca de motoristas ou desengate rápido de semirreboques (*drop-and-hook*), operando 24h sem violar a Lei 13.103/2015. |
| **RF06** | Gestão de Risco Dinâmico | Cruzar manchas criminais por faixa horária, severidade climática e tráfego para bloquear rotas perigosas (ex: madrugada/tempestade) e desviar automaticamente. |
| **RF07** | Track AI Preditiva | Processar sinais térmicos/vibração do motor e freios junto às 4 câmeras **RotaCAM** para manutenção preditiva antes de pane na rodovia e eliminação de pontos cegos. |
| **RF08** | Multimídia do Motorista | Exibir guia visual de faixa estilo rodoviário e avisos sonoros/visuais não-técnicos na central multimídia, seguindo as Heurísticas de Usabilidade de Nielsen. |

### 2.2 Requisitos Não-Funcionais (RNF01 a RNF05)

| ID | Categoria | Especificação Mensurável |
|---|---|---|
| **RNF01** | Baixa Latência / Big Data | Recalcular milhões de variáveis (tráfego, clima, risco, PBTC e cargas de retorno) e atualizar a rota ativa em **`< 500 ms` (p99)** via cluster GPU. |
| **RNF02** | Conectividade Satélite & Offline | Operar em malha híbrida 5G Dual-SIM + Satélite LEO (Starlink) com buffer local Edge AI para **zero perda de pacotes** e navegação offline integral em áreas remotas. |
| **RNF03** | Gêmeo Digital (Digital Twin) | Manter réplica virtual 1:1 de cada caminhão na nuvem (sincronismo 10 Hz) para simular desgaste mecânico, consumo e baldeação antes e durante a viagem. |
| **RNF04** | Segurança Zero-Trust | Criptografar localização, telemetria e manifesto de carga ponta a ponta (`AES-256-GCM` + `mTLS 1.3` + `TPM 2.0`) com detecção de *jamming* e bloqueio autônomo via satélite. |
| **RNF05** | Usabilidade (Nielsen) | Interface de cabine sem jargão técnico, contraste `>= 7:1` (WCAG AAA), botões `>= 48px`, máximo de 1 alerta prioritário por vez, leitura por voz e confirmação em 1 toque. |

### 2.3 Fórmulas das Regras de Negócio

**1. Custo Total Líquido da Rota ($CT_{rota}$) e Custo Real por Quilômetro ($C_{km}$):**

$$CT_{rota} = \sum_{i=1}^{n} d_i \cdot \left[ \frac{P_{diesel}}{\eta_0} \cdot \left(1 + \alpha \cdot \frac{M_{carga,i}}{M_{max}} + \beta \cdot I_{relevo,i}\right) + C_{manut,i} \right] + C_{pedagio}(E) + C_{motorista}(t) + C_{baldeacao} - R_{retorno}$$

$$C_{km} = \frac{CT_{rota}}{\sum_{i=1}^{n} d_i}$$

**2. Score de Risco Dinâmico ($SR(t) \in [0, 100]$):**

$$SR(t) = \min\Big(100,\; 100 \cdot \big(0{,}35 \cdot I_{crim}(r,h) + 0{,}25 \cdot I_{clima}(r,t) + 0{,}20 \cdot V_{carga} + 0{,}10 \cdot F_{condutor}(t) + 0{,}10 \cdot S_{sombra}(r)\big)\Big)$$

- **Gatilho de Bloqueio Automático (`RF06`):** Se $SR(t) \ge 70$, o trecho $r$ recebe bloqueio imediato no grafo e a Track AI recalcula desvio seguro em `< 500 ms`.

---

## 3. Modelagem UML (Mermaid.js)

### 3.1 Diagrama de Casos de Uso
```mermaid
flowchart LR
  MOT(["Motorista"])
  TOR(["Operador da Torre de Controle"])
  TRACKAI(["Motor Track AI - Cloud GPU"])
  IOT(["Sensores IoT / OBD-II / RotaCAM"])
  EXT(["APIs Externas - Mapas, Clima, Risco"])

  subgraph RP["Sistema Rota Perfeita"]
    subgraph MOD1["Modulo 1: Telemetria e Custos"]
      UC01["UC01: Calcular Custo Real R$/km por Carga"]
      UC02["UC02: Sugerir e Autorizar Baldeacao VUC"]
      UC03["UC03: Planejar Rota Customizada"]
    end

    subgraph MOD2["Modulo 2: Track AI e Gemeo Digital"]
      UC04["UC04: Orientar Conducao Eco-Driving"]
      UC05["UC05: Monitorar Integridade de Pecas 8 Subsistemas"]
      UC06["UC06: Prever Falha e Agendar Check-up em Hub"]
    end

    subgraph MOD3["Modulo 3: Logistica Reversa e Risco"]
      UC07["UC07: Alocar Frete de Retorno - Zero Frete Morto"]
      UC08["UC08: Orquestrar Revezamento em Hub - Lei Descanso"]
      UC09["UC09: Bloquear Rota Perigosa e Recalcular Desvio"]
    end

    subgraph MOD4["Modulo 4: Central Multimidia CarPlay"]
      UC10["UC10: Navegar Turn-by-Turn com Guia de Voz"]
      UC11["UC11: Visualizar 4 Cameras RotaCAM"]
      UC12["UC12: Acionar Torre, SOS ou Aviso a Familia"]
    end
  end

  IOT --> UC01
  IOT --> UC05
  IOT --> UC11

  EXT --> UC03
  EXT --> UC07
  EXT --> UC09

  TRACKAI --> UC01
  TRACKAI --> UC02
  TRACKAI --> UC04
  TRACKAI --> UC06
  TRACKAI --> UC07
  TRACKAI --> UC08
  TRACKAI --> UC09

  TOR --> UC01
  TOR --> UC02
  TOR --> UC03
  TOR --> UC05
  TOR --> UC06
  TOR --> UC07
  TOR --> UC08
  TOR --> UC09

  MOT --> UC04
  MOT --> UC08
  MOT --> UC10
  MOT --> UC11
  MOT --> UC12

  UC05 -. "<<extend>> anomalia termica/desgaste" .-> UC06
  UC09 -. "<<include>> alerta prioritario" .-> UC10
```

### 3.2 Diagrama de Classes
```mermaid
classDiagram
  class Caminhao {
    +String idVeiculo
    +String placa
    +String modelo
    +String tipoConjunto
    +Float pesoAtualTons
    +Float capacidadeMaxTons
    +Float consumoMedioKmL
    +Float custoAtualKm
    +String statusOperacional
    +String linkConectividade
    +calcularCustoRealKm() Float
    +atualizarPosicaoGPS(Float lat, Float lng) Void
  }

  class Motorista {
    +String idMotorista
    +String nome
    +String categoriaCNH
    +Int minutosAteDescanso
    +confirmarOrientacaoIA(String alertaId) Void
    +acionarSOS() Void
  }

  class TelemetriaOBD {
    +DateTime timestamp
    +Float nivelTanqueLitros
    +Float consumoInstantaneoKmL
    +Int rpmMotor
    +Float velocidadeKmh
    +Float tempFreiosC
    +Float pressaoPneusPSI
    +coletarPacoteCAN10Hz() TelemetriaOBD
    +criptografarPayloadAES256() ByteArray
  }

  class GemeoDigital {
    +String idReplica
    +Float integridadeGeralPct
    +DateTime ultimaSincronizacao
    +simularViagem(Rota rota) Float
    +avaliarSaudeSubsistemas() List~SubsistemaPeca~
    +gerarOrdemPreventiva(HubRevezamento hub) Void
  }

  class SubsistemaPeca {
    +Int numero
    +String chave
    +String nome
    +Int integridadePct
    +String leituraPrincipal
    +String parecerIA
    +detectarAnomalia() Boolean
  }

  class Rota {
    +String idRota
    +String origem
    +String destino
    +Float distanciaTotalKm
    +Float custoTotalLiquido
    +Int scoreRiscoAtual
    +List~Trecho~ trechos
    +aplicarDesvioSeguro(List~Trecho~ desvio) Void
    +calcularETA(Float velocidadeMedia) String
  }

  class Trecho {
    +String rodovia
    +Float distanciaMetros
    +Float indiceRelevo
    +Float indiceCriminalidade
    +Float indiceClima
    +Boolean bloqueado
  }

  class TrackAI {
    +Int latenciaMediaMs
    +calcularCustoRota(Caminhao cam, Rota rota) Float
    +calcularScoreRisco(Trecho trecho, Int hora) Int
    +recalcularRotaSub500ms(Caminhao cam, Rota rota) Rota
    +buscarMatchRetorno(Caminhao cam) FreteRetorno
    +sugerirBaldeacaoVUC(Caminhao cam) OrdemBaldeacaoVUC
    +orquestrarHub(Caminhao camA, Caminhao camB) HubRevezamento
  }

  class FreteRetorno {
    +String idCarga
    +String localColeta
    +Float pesoTons
    +Float receitaLiquidaBRL
    +Boolean alocado
    +alocarAoCaminhao(Caminhao cam) Void
  }

  class HubRevezamento {
    +String idHub
    +String nomeLocal
    +String rodoviaKm
    +DateTime janelaEncontro
    +validarLeiDescanso(Motorista mot) Boolean
    +registrarTrocaCarreta(Caminhao camA, Caminhao camB) Void
  }

  class OrdemBaldeacaoVUC {
    +String idOrdem
    +String hubUrbano
    +Int quantidadeVUCs
    +Float economiaEstimadaBRL
    +Boolean autorizada
    +autorizarTransferencia() Void
  }

  class CentralCarPlay {
    +String modoTela
    +Boolean modo3D
    +Boolean vozAtiva
    +exibirAlertaPrioritario(AlertaCabine alerta) Void
    +lerInstrucaoPorVoz(String texto) Void
    +alternarCameraRotaCAM(Int canal) Void
  }

  class AlertaCabine {
    +String idAlerta
    +String categoria
    +String mensagemSimples
    +Int prioridade
    +Boolean confirmado
  }

  Caminhao "1" --> "1" Motorista : conduzidoPor
  Caminhao "1" *-- "1" TelemetriaOBD : coleta10Hz
  Caminhao "1" -- "1" GemeoDigital : sincroniza
  GemeoDigital "1" *-- "8" SubsistemaPeca : monitora
  Caminhao "1" --> "1" Rota : percorre
  Rota "1" *-- "1..*" Trecho : compostaPor
  Caminhao "1" *-- "1" CentralCarPlay : embarca
  CentralCarPlay "1" o-- "0..*" AlertaCabine : exibe
  TrackAI ..> Rota : otimiza
  TrackAI ..> FreteRetorno : aloca
  TrackAI ..> HubRevezamento : agenda
  TrackAI ..> OrdemBaldeacaoVUC : recomenda
  TrackAI ..> AlertaCabine : emite
```

### 3.3 Diagrama de Sequência (Recálculo `<500 ms` por Risco, Frete de Retorno ou Falha Preditiva)
```mermaid
sequenceDiagram
  autonumber
  participant IOT as Sensores OBD-II / Starlink
  participant TWIN as Gemeo Digital (Cloud)
  participant TRACKAI as Motor Track AI (GPU)
  participant TORRE as Torre de Controle Web
  participant CAR as Central CarPlay (Cabine)

  IOT->>TWIN: Telemetria criptografada mTLS/AES-256 (GPS, Peso, RPM, Temp. Freios)
  TWIN->>TRACKAI: Atualiza estado do caminhao + consulta clima, risco e fretes

  alt Score de Risco >= 70 (Ex: BR-116 Serra as 22h + Chuva)
    TRACKAI->>TRACKAI: Bloqueia trecho e recalcula desvio BR-040 (< 500 ms)
    TRACKAI-->>TORRE: Atualiza Mapa Brasil, banner de alerta e KPI Risco (86 -> 19)
    TRACKAI-->>CAR: Push de rota desviada + Alerta simples + Leitura por voz
    CAR-->>IOT: Confirma recebimento via link redundante 5G/Starlink
  else Retorno Vazio Detectado (CAM-04 na BR-050)
    TRACKAI->>TRACKAI: Match geoespacial de carga 18t no corredor (< 500 ms)
    TRACKAI-->>TORRE: Exibe oportunidade (+R$ 6.400 liquidos)
    TORRE->>TRACKAI: Operador aprova alocacao do frete de retorno
    TRACKAI-->>CAR: Atualiza parada de coleta (Uberlandia Doca B) no Guia de Rota
  else Anomalia Preditiva no Gemeo Digital (Freio Eixo 2 a 214 C)
    TWIN->>TRACKAI: Sinaliza degradacao termica antes de pane
    TRACKAI-->>TORRE: Destaca peca #7 em vermelho no Raio-X e alerta operador
    TORRE->>TWIN: Agenda check-up preventivo no proximo Hub
    TRACKAI-->>CAR: Notifica motorista com orientacao simples de parada segura
  end
```

### 3.4 Diagrama de Estados (Ciclo Operacional do Caminhão)
```mermaid
stateDiagram-v2
  [*] --> EmPatio: Simulacao previa no Gemeo Digital
  EmPatio --> EmRotaOtima: Viagem iniciada (OBD-II + LEO ativos)

  EmRotaOtima --> DesvioSeguranca: Score de Risco >= 70 (RF06)
  DesvioSeguranca --> EmRotaOtima: Trecho critico contornado (Risco < 30)

  EmRotaOtima --> AlertaManutencao: Anomalia termica/vibracao (RF07)
  AlertaManutencao --> EmHubRevezamento: Check-up preventivo agendado

  EmRotaOtima --> EmHubRevezamento: Janela Lei do Descanso / Troca Carreta (RF05)
  EmHubRevezamento --> EmRotaOtima: Motorista ou semirreboque trocado

  EmRotaOtima --> EmBaldeacaoVUC: Restricao urbana ZMRC detectada (RF02)
  EmBaldeacaoVUC --> RetornoVazio: Carga transferida para VUCs

  EmRotaOtima --> RetornoVazio: Entrega final concluida sem carga de volta
  RetornoVazio --> MatchAlocado: Track AI + Torre alocam frete de retorno (RF04)
  MatchAlocado --> EmRotaOtima: Coleta realizada no corredor

  RetornoVazio --> EmPatio: Retorno a base concluido
```

### 3.5 Diagrama de Componentes (Arquitetura Enterprise vs. Protótipo)
```mermaid
flowchart TB
  subgraph EDGE["Camada de Borda e Cabine (Embarcado)"]
    OBD["Barramento CAN J1939 / OBD-II + Tanque + TPMS"]
    CAM["RotaCAM - 4 Cameras PoE IR"]
    JET["Edge AI - NVIDIA Jetson Orin + TPM 2.0"]
    NET["SD-WAN Hibrido - 5G Dual-SIM + Starlink LEO"]
    CP["Central Multimidia CarPlay - Prototipo"]
  end

  subgraph CLOUD["Camada Cloud Enterprise (SRS / Simulado)"]
    ING["Ingestao Streaming - Kafka / Flink"]
    DT["Gemeo Digital 10 Hz - 8 Subsistemas"]
    AI["Motor Track AI - NVIDIA H200 / cuOpt < 500ms"]
    EXT["APIs Externas - Google Routes / OSRM / Clima / Risco"]
  end

  subgraph WEB["Camada de Operacao (Prototipo)"]
    TOW["Torre de Controle Web - Mapa Brasil + KPIs"]
    INS["Garagem Virtual - Gemeo Digital WebGL (Three.js)"]
  end

  OBD --> JET
  CAM --> JET
  JET --> NET
  JET --> CP
  NET <--> ING
  ING --> DT
  DT <--> AI
  EXT --> AI
  AI --> TOW
  DT --> INS
  AI --> CP
  TOW --> AI
```
