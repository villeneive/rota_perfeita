# PROPOSTA DE PROJETO DE ENGENHARIA DE SOFTWARE — SISTEMA ROTA PERFEITA

> **Documento Acadêmico-Técnico (Especificação & Proposta de Projeto)**  
> **Padrões de Referência:** ISO/IEC/IEEE 29148 (Engenharia de Requisitos) · ISO/IEC 25010 (Qualidade de Software) · UML 2.5 · Scrum  
> **Baseline Oficial de Dados:** Proposta `PROP-TT-2026-012` ([`PROPOSTA_ORCAMENTARIA_12M.md`](./PROPOSTA_ORCAMENTARIA_12M.md)), [`DOCUMENTACAO_ENGENHARIA_DE_DADOS.md`](./DOCUMENTACAO_ENGENHARIA_DE_DADOS.md) e código-fonte do protótipo ([`index.html`](./index.html), [`style.css`](./style.css), [`script.js`](./script.js)).

---

## 1. Identificação do Projeto e Dados Institucionais

### 1.1 Cabeçalho Acadêmico
- **Instituição de Ensino:** IFAC — Instituto Federal de Educação, Ciência e Tecnologia do Acre
- **Curso:** Sistemas para Internet — 2º Período
- **Disciplina:** Engenharia de Software
- **Professor:** Flávio Miranda
- **Equipe / Autores:** Eduardo Amaro · Pedro Antunes · Sandro Rodrigo · Thierry Barrozo · Villeneive Dias
- **Data de Entrega:** 04/12/2026
- **Repositório Oficial:** `https://github.com/villeneive/rota_perfeita`

### 1.2 Identificação da Organização Proponente (Razão Social)
A integradora tecnológica definida na proposta comercial do projeto (`PROP-TT-2026-012`) é a equipe **Truck Tracker**. Para atender à formalização empresarial exigida na disciplina, adota-se o seguinte enquadramento societário acadêmico:

| Campo | Especificação | Procedência |
|---|---|---|
| **Razão Social** | **Truck Tracker Tecnologia e Sistemas Logísticos Ltda.** | Formalização acadêmica da marca **Truck Tracker** |
| **Nome Fantasia** | **Truck Tracker** | Oficial do projeto (`PROP-TT-2026-012`) |
| **Natureza Jurídica** | Sociedade Empresária Limitada (LTDA) · Lucro Presumido (`~14%` sobre serviços/software) | Alinhado à DRE da `PROP-TT-2026-012` |
| **CNPJ** | Em constituição *(empresa acadêmica — disciplina de Engenharia de Software)* | Formalização acadêmica |
| **CNAE Principal** | `6202-3/00` — Desenvolvimento e licenciamento de programas de computador customizáveis | Enquadramento compatível com o Bloco C (SaaS/Engenharia) |
| **Produto / Sistema** | **Rota Perfeita** (Torre de Controle Logística, Gêmeo Digital, Motor **Track AI** e `AppMotorista` CarPlay) | Oficial do projeto |
| **Escopo-Alvo (Cliente-Tipo)** | Transportadora de cargas pesadas com **650 caminhões** (`10.500 km/mês` por veículo · `6.825.000 km/mês` na frota) | Oficial (`PROP-TT-2026-012`) |

---

## 2. Resumo Executivo

O **Rota Perfeita** é uma plataforma de **Torre de Controle Logística orientada a dados em tempo real** projetada para frotas de transporte rodoviário de cargas pesadas no Brasil (escopo de **650 caminhões**). A solução integra telemetria embarcada (barramento CAN SAE J1939 / OBD-II, sonda capacitiva de diesel, sensores térmicos de freio/eixo, trava de baú, TPMS de 22 pneus e sistema **RotaCAM** com 4 câmeras Full-HD IP68 IR + MDVR SSD), conectividade híbrida (**Dual-SIM 5G/4G Multi-Operadora** + contingência satelital M2M em 100% da frota e **100 terminais satelitais Starlink LEO** alocados nos corredores de sombra BR-153, BR-163 e BR-364), **Gêmeo Digital 1:1** (8 subsistemas) e o motor preditivo **Track AI** com latência de recálculo inferior a `500 ms` (`p99`).

Na camada de operação, o sistema entrega duas interfaces sincronizadas: a **Torre de Controle Web** (rastreamento nacional, planejamento de rotas, Garagem Virtual 3D e gestão de hubs) e o **`AppMotorista` (Central Multimídia CarPlay 10")**, projetado segundo as Heurísticas de Usabilidade de Nielsen.

---

## 3. Contextualização do Problema, Finalidade e Objetivos

### 3.1 Problema de Negócio
Operações de transporte rodoviário pesado enfrentam cinco gargalos críticos diretamente atacados pelo sistema:
1. **Consumo elevado de diesel:** impacto combinado de peso bruto (PBTC), altimetria e condução fora da faixa ideal de rotação/velocidade.
2. **Frete morto (retorno vazio):** viagens de volta sem carga alocada reduzem a rentabilidade operacional da frota.
3. **Roubo de carga, clima severo e zonas de sombra celular:** ausência de bloqueio dinâmico de trechos perigosos por faixa horária e perda de comunicação em corredores remotos (Norte e Centro-Oeste).
4. **Ociosidade operacional e risco trabalhista (Lei nº 13.103/2015):** dificuldade de sincronizar descansos obrigatórios com trocas de motorista ou semirreboque (*drop-and-hook*).
5. **Manutenção corretiva na estrada e restrições urbanas (ZMRC):** panes mecânicas imprevistas e entrada ineficiente de carretas pesadas em áreas urbanas com restrição de circulação.

### 3.2 Finalidade do Projeto
A finalidade do **Rota Perfeita** é **substituir a gestão reativa de frotas pesadas por uma operação orientada a dados em tempo real**, capaz de reduzir custos por quilômetro (`R$/km`), aumentar a segurança viária e patrimonial, prevenir falhas mecânicas e assegurar conformidade legal (Lei do Descanso e LGPD).

### 3.3 Objetivo Geral
Especificar, prototipar e estruturar a implantação de um ecossistema integrado de software, IA preditiva e telemetria (**Rota Perfeita + Track AI**) para monitorar, simular e otimizar rotas, custos, manutenção e segurança de uma frota de **650 caminhões pesados**.

### 3.4 Objetivos Específicos (Mensuráveis)
- **Redução de Combustível:** alcançar economia estimada de **-8,5% em diesel** (`R$ 1.180.000/mês` na premissa base, sujeita à validação de baseline real no piloto de 50 caminhões na Semana 6).
- **Redução de Frete Morto:** alocar cargas de retorno em corredor compatível (premissa de `15%` das viagens ociosas, gerando `R$ 585.000/mês` em receita bruta ou `R$ 175.500/mês` considerando margem líquida de `30%`).
- **Gestão de Risco em Tempo Real:** bloquear automaticamente trechos com *Score de Risco Dinâmico* $SR(t) \ge 70$ e recalcular desvios seguros em **`< 500 ms` (`p99`)**.
- **Manutenção Preditiva 1:1:** monitorar os **8 subsistemas críticos** via Gêmeo Digital para reduzir corretivas em rodovia e sinistros (`R$ 347.500/mês` estimados na proposta).
- **Conformidade Legal e Usabilidade:** validar automaticamente jornadas segundo a **Lei nº 13.103/2015**, aplicar pseudonimização e RBAC conforme a **LGPD (Lei nº 13.709/2018)** e cumprir **WCAG AAA** (`contraste >= 7:1`) na cabine.

---

## 4. O que o Projeto Entrega (Escopo, Artefatos e Não-Escopo)

### 4.1 Módulos Funcionais do Sistema
1. **Torre de Controle Web (`Dashboard` & Planejador de Rotas):** mapa rodoviário nacional com tráfego ao vivo, lista filtrável de rastreamento, KPIs operacionais (`R$/km`, eficiência de rota, custos), Planejador de Rotas Customizadas, aprovação de frete de retorno e gestão de Hubs/baldeação ZMRC.
2. **Garagem Virtual 3D — Gêmeo Digital 1:1:** visualizador WebGL (`Three.js`) com modo Raio-X, engate/desengate de carreta e diagnóstico individualizado dos **8 subsistemas**:
   1. `engine` — Motor Turbo-Diesel & Injeção (`CAN SAE J1939`)
   2. `gearbox` — Transmissão Automatizada & Embreagem (`Sensor TCU — 12 vel.`)
   3. `tanks` — Tanques de Diesel Duplos & Arla 32 (`Sonda Capacitiva ±0,2%`)
   4. `starlink` — Antena Starlink LEO + Câmeras **RotaCAM** (`SD-WAN + 4 Câmeras PoE IR`)
   5. `coupling` — Quinta Roda, Pino-Rei & Suspensão Ar (`Células de Carga + Trava`)
   6. `battery` — Sistema 24V, Alternador & Edge AI TPM (`NVIDIA Jetson Orin + TPM 2.0`)
   7. `brakes` — Freios Pneumáticos ABS/EBS de 6 Eixos (`Sensores Térmicos + Lonas`)
   8. `tires` — Conjunto de 22 Pneus (`Sensores sem fio TPMS`)
3. **Central Multimídia de Cabine (`AppMotorista` / CarPlay):** guia *turn-by-turn* em nível de rua (separando visualmente trecho percorrido da rota ativa), leitura e comandos por voz, alternância das 4 câmeras **RotaCAM**, botão SOS/Torre e alertas prioritários sem jargão técnico.
4. **Motor Preditivo Track AI & Plataforma de Dados:** pipeline de streaming (`< 500 ms`) + *Medallion Lakehouse* (Bronze, Silver e Gold) para cálculo de custo real, Score de Risco, Eco-Driving, Match de Frete de Retorno e manutenção preditiva.

### 4.2 Entregáveis de Engenharia Já Produzidos no Repositório
- **Protótipo Web Executável:** [`index.html`](./index.html), [`style.css`](./style.css) e [`script.js`](./script.js).
- **Documentação de Requisitos e UML:** [`README.md`](./README.md), [`docs/img/diagrama_casos_de_uso_uml.jpg`](./docs/img/diagrama_casos_de_uso_uml.jpg) e [`docs/img/diagrama_classes_uml.jpg`](./docs/img/diagrama_classes_uml.jpg).
- **Documentação de Engenharia de Dados:** [`DOCUMENTACAO_ENGENHARIA_DE_DADOS.md`](./DOCUMENTACAO_ENGENHARIA_DE_DADOS.md) e PDF executivo correspondente.
- **Proposta Técnico-Comercial e Orçamentária:** [`PROPOSTA_ORCAMENTARIA_12M.md`](./PROPOSTA_ORCAMENTARIA_12M.md) e PDFs comerciais correspondentes.

### 4.3 Distinção: Protótipo Funcional Atual vs. Arquitetura-Alvo de Produção

| Camada | Implementado no Protótipo Atual (`script.js` / `index.html`) | Especificado para Produção (`PROP-TT-2026-012` — 650 Caminhões) |
|---|---|---|
| **Frota & Telemetria** | **16 veículos simulados** (`CAM-01`, `CAM-04`, `CAM-08`, `CAM-12`, `CAM-15`, `CAM-19`, `CAM-23`, `CAM-27`, `CAM-31`, `CAM-35`, `CAM-39`, `CAM-42`, `CAM-45`, `CAM-48`, `CAM-51`, `CAM-54`) com física geodésica real em `m/s` (`Haversine`) e saúde individualizada dos 8 subsistemas. | **650 kits físicos embarcados** (+ 20 kits reserva RMA): Central 10" 24V, Gateway CAN J1939/OBD-II + Edge AI, 4 câmeras RotaCAM + MDVR SSD, sensores de tanque/freios/baú/TPMS, Dual-SIM 5G/4G + M2M e **100 terminais Starlink LEO**. |
| **Mapas & Roteirização** | Motor `GoogleRealtimeSlippyMap` (Web Mercator + tiles Google Maps + fallback vetorial procedural + OSRM/Google Routes) e CarPlay sincronizado. | Licenças corporativas Google Maps Platform (Routes API / Traffic), Radar Climático, bases de risco criminal e conector ERP/TMS (`MDF-e`/`CT-e`). |
| **IA & Dados (Track AI)** | Funções `calcRouteCost` e `calcRiskScore` executadas no cliente com os coeficientes calibrados ($\alpha=0{,}28$, $\beta=0{,}12$, $C_{manut}=0{,}92$). | Cluster Cloud + GPU sob demanda, Broker MQTT + Apache Kafka + Apache Flink, *Medallion Lakehouse* (Bronze/Silver/Gold) e segurança Zero-Trust (`TPM 2.0`/`mTLS 1.3`/`AES-256-GCM`). |

### 4.4 Fora do Escopo (Não-Escopo)
- Substituição do ERP contábil/fiscal da transportadora (a plataforma apenas se integra via conector `MDF-e`/`CT-e`).
- Execução física de reparos mecânicos ou fornecimento de peças de reposição automotiva (o sistema prevê falhas e agenda check-ups nos hubs).
- Condução autônoma (níveis SAE 4/5): a **Track AI** atua como assistente preditivo e de apoio à decisão, preservando o controle humano do veículo.

---

## 5. Stakeholders e Atores do Sistema

| Stakeholder / Ator | Papel no Domínio | Interação Principal |
|---|---|---|
| **Diretoria / Gestor da Transportadora** | Patrocinador do contrato; acompanha custo/km, ROI e auditoria legal. | Consome KPIs e relatórios consolidados da camada Gold. |
| **Central de Controle (Operador)** | Ator primário humano; monitora a frota 24x7 e aprova decisões operacionais. | Opera Torre Web, Garagem Virtual 3D, alocação de frete de retorno, hubs e baldeação VUC. |
| **Motorista de Caminhão** | Ator primário humano; conduz o veículo e executa desvios/paradas. | Interage com o `AppMotorista` (CarPlay: voz, rotas, RotaCAM e SOS). |
| **Sensores do Caminhão (IoT / CAN / RotaCAM)** | Ator de sistema embarcado responsável pela coleta de dados físicos. | Envia streams CAN J1939, GPS, sonda de tanque, peso, temperatura, TPMS e eventos ADAS/DMS. |
| **Equipe de Manutenção / Hubs** | Operação de pátio responsável por check-ups preventivos e *drop-and-hook*. | Recebe agendamentos preventivos e janelas de troca de motorista/carreta. |
| **Equipe Truck Tracker** | Proponente e mantenedora da solução (engenharia, implantação e SaaS). | Desenvolve, implanta nos 650 veículos e opera suporte Nível 3 (SLA `99,9%`). |

---

## 6. Engenharia de Requisitos (SRS — ISO/IEC/IEEE 29148)

### 6.1 Requisitos Funcionais (`RF01` a `RF08`)

| ID | Módulo | Especificação do Requisito Funcional | Prioridade (MoSCoW) | Critério de Aceite |
|---|---|---|---|---|
| **RF01** | Telemetria e Consumo Real | Integrar sonda capacitiva de tanque (`±0,2%`) e barramento CAN SAE J1939/OBD-II para calcular em tempo real o custo exato em `R$/km`, ajustando a rota por peso atual (PBTC) e relevo. | **Must Have** | Exibir `R$/km` atualizado dinamicamente conforme peso, relevo e consumo instantâneo. |
| **RF02** | Baldeação Urbana (ZMRC) | Analisar peso, cubagem e restrições municipais de circulação para recomendar baldeação de carreta pesada para VUC/Toco em hubs urbanos. | **Should Have** | Gerar recomendação de baldeação com estimativa de economia e registrar autorização da Central de Controle. |
| **RF03** | Track AI — Eco-Driving | Monitorar condução (RPM, frenagens bruscas e inércia) para orientar marcha/velocidade ideal em linguagem simples na cabine. | **Must Have** | Emitir instrução curta por voz/tela no `AppMotorista` respeitando o limite de 1 alerta simultâneo. |
| **RF04** | Logística Reversa | Detectar caminhões em retorno vazio (frete morto) e alocar cargas compatíveis no corredor da rota com rateio de custo marginal. | **Must Have** | Apresentar carga compatível com receita líquida estimada e atualizar parada de coleta após aprovação do operador. |
| **RF05** | Hubs e Lei do Descanso | Calcular janelas e hubs estratégicos para troca de motoristas ou semirreboques (*drop-and-hook*), respeitando a Lei nº 13.103/2015. | **Should Have** | Bloquear qualquer agendamento que viole o limite legal de jornada/descanso do motorista. |
| **RF06** | Gestão de Risco Dinâmico | Cruzar manchas criminais por faixa horária, severidade climática, valor da carga, fadiga e área de sombra para bloquear trechos críticos ($SR(t) \ge 70$) e desviar automaticamente. | **Must Have** | Ao atingir $SR(t) \ge 70$, bloquear trecho no grafo, recalcular desvio e notificar Torre e `AppMotorista`. |
| **RF07** | Manutenção Preditiva | Processar sinais térmicos/vibração dos 8 subsistemas e eventos **RotaCAM** para prevenir panes na rodovia e eliminar pontos cegos. | **Must Have** | Sinalizar subsistema anômalo no Gêmeo Digital 3D e permitir agendamento preventivo no próximo Hub. |
| **RF08** | Multimídia (`AppMotorista`) | Exibir navegação *turn-by-turn*, 4 câmeras **RotaCAM** e alertas sonoros/visuais não-técnicos segundo as Heurísticas de Nielsen. | **Must Have** | Sincronizar rota e alertas com a Torre em tempo real, com leitura por voz e confirmação em 1 toque. |

### 6.2 Requisitos Não Funcionais (`RNF01` a `RNF07` — ISO/IEC 25010)

| ID | Atributo de Qualidade | Especificação Mensurável |
|---|---|---|
| **RNF01** | **Desempenho / Latência** | Recalcular rota ativa e Score de Risco em **`< 500 ms` (p99)** via motor **Track AI** em cluster Cloud/GPU. |
| **RNF02** | **Confiabilidade / Conectividade** | Operar com failover Dual-SIM 5G/4G + contingência M2M / Starlink LEO e buffer local SQLite criptografado em borda para **zero perda de pacotes** e navegação offline integral. |
| **RNF03** | **Manutenibilidade / Gêmeo Digital** | Manter réplica virtual 1:1 por caminhão (1 Hz nominal; até `10 Hz` em burst de anomalia) padronizada nos 8 subsistemas. |
| **RNF04** | **Segurança (Zero-Trust)** | Identidade de hardware via **TPM 2.0** (X.509), transporte **mTLS 1.3**, criptografia **AES-256-GCM** ponta a ponta (incluindo cache SQLite), detecção de *jamming* e trava satelital. |
| **RNF05** | **Usabilidade / Acessibilidade** | Interface de cabine sem jargão técnico, contraste `>= 7:1` (**WCAG AAA**), alvos de toque `>= 48 px`, no máximo 1 alerta prioritário por vez e leitura por voz. |
| **RNF06** | **Disponibilidade & SLA** | Disponibilidade mínima de **`99,9%`** em regime 24x7 para plataforma SaaS/Cloud, com suporte Nível 3 e **20 kits reserva (RMA / ~3%)** nos hubs. |
| **RNF07** | **Conformidade Legal** | Pseudonimização de motoristas nas camadas analíticas Silver/Gold e RBAC auditável (**LGPD — Lei nº 13.709/2018**), retenção curta para clipes internos DMS e conformidade com a **Lei nº 13.103/2015**. |

### 6.3 Regras de Negócio (`RN01` a `RN05`)

- **RN01 — Custo Total Líquido da Rota ($CT_{rota}$) e Custo Real por km ($C_{km}$)** *(implementado em [`script.js`](file:///home/antigravity/villeneive/rota_perfeita/script.js#L3-L8) com $\alpha = 0{,}28$, $\beta = 0{,}12$ e $C_{manut} = \text{R\$ } 0{,}92/\text{km}$)*:
  $$CT_{rota} = \sum_{i=1}^{n} d_i \cdot \left[ \frac{P_{diesel}}{\eta_0} \cdot \left(1 + 0{,}28 \cdot \frac{M_{carga,i}}{M_{max}} + 0{,}12 \cdot I_{relevo,i}\right) + 0{,}92 \right] + C_{pedagio}(E) + C_{motorista}(t) + C_{baldeacao} - R_{retorno}$$
  $$C_{km} = \frac{CT_{rota}}{\sum_{i=1}^{n} d_i}$$

- **RN02 — Score de Risco Dinâmico ($SR(t) \in [0, 100]$)** *(implementado em [`script.js`](file:///home/antigravity/villeneive/rota_perfeita/script.js#L10-L12))*:
  $$SR(t) = \min\Big(100,\; 100 \cdot \big(0{,}35 \cdot I_{crim}(r,h) + 0{,}25 \cdot I_{clima}(r,t) + 0{,}20 \cdot V_{carga} + 0{,}10 \cdot F_{condutor}(t) + 0{,}10 \cdot S_{sombra}(r)\big)\Big)$$
  **Gatilho:** se $SR(t) \ge 70$, o trecho $r$ é bloqueado e a **Track AI** gera desvio seguro em `< 500 ms`.

- **RN03 — Deduplicação Idempotente Pós-Sombra:** pacotes sincronizados após reconexão do buffer offline utilizam `event_id` (UUIDv7) e chave de partição `id_veiculo` no Kafka para evitar duplicidade.
- **RN04 — Validação da Lei do Descanso:** toda troca em Hub (`ParadaNoHub`) requer validação prévia via `verificarLeiDescanso()` / `validarLeiDescanso()` conforme a Lei nº 13.103/2015.
- **RN05 — Política de Alerta Único em Cabine:** o `AppMotorista` exibe apenas o alerta de maior prioridade por vez para evitar sobrecarga cognitiva do condutor.

### 6.4 Matriz de Rastreabilidade (Requisitos × Casos de Uso Oficiais × Classes)

| Requisito | Casos de Uso (`docs/img/diagrama_casos_de_uso_uml.jpg`) | Classes Principais (`docs/img/diagrama_classes_uml.jpg`) |
|---|---|---|
| **RF01** | Monitorar consumo de combustível; Medir peso da carga; Acompanhar indicadores operacionais | `Caminhao`, `TelemetriaEGemeoDigital`, `Rota`, `CentralDeControle` |
| **RF02** | Alocar cargas e reduzir frete morto; Acompanhar indicadores operacionais | `Carga`, `HubRevezamento`, `CentralDeControle` |
| **RF03** | Conduzir caminhão; Monitorar condução e jornada | `Motorista`, `AppMotorista`, `TrackAI` |
| **RF04** | Alocar cargas e reduzir frete morto | `CentralDeControle`, `Carga`, `TrackAI` |
| **RF05** | Planejar revezamento de motoristas (`«include»` Verificar jornada e períodos de descanso) | `CentralDeControle`, `Motorista`, `HubRevezamento`, `ParadaNoHub` |
| **RF06** | Escolher rota (`«extend»` Receber sugestões de rota) | `TrackAI`, `Rota`, `AppMotorista`, `CentralDeControle` |
| **RF07** | Monitorar manutenção de peças; Acompanhar troca de pneus | `TelemetriaEGemeoDigital`, `Caminhao`, `TrackAI` |
| **RF08** | Conduzir caminhão; Escolher rota (`«extend»` Receber sugestões de rota) | `Motorista`, `AppMotorista`, `Rota` |

---

## 7. Arquitetura de Software e Modelagem UML

### 7.1 Arquitetura e Volumetria de Dados (650 Caminhões)
O sistema adota **Arquitetura Orientada a Eventos (EDA)** no padrão **Kappa + Medallion Lakehouse** combinado a **Edge Computing**:
- **Borda (Edge):** pré-processamento no veículo e armazenamento de vídeo bruto **RotaCAM** no MDVR SSD local, enviando à nuvem apenas telemetria compactada e clipes de incidentes (~`2.600 clipes/dia`).
- **Ingestão e Streaming (*Speed Layer*):** MQTT + Apache Kafka + Apache Flink (`~800 evt/s` nominais; pico `6.500 evt/s`), alimentando o Gêmeo Digital e a **Track AI** em `< 500 ms`.
- **Armazenamento (*Medallion Lakehouse*):** **Bronze** (raw imutável Parquet/Iceberg, 24 meses), **Silver** (limpo/deduplicado UTC/WGS84, 36 meses) e **Gold** (Star Schema + Feature Store, 60 meses). Volume estimado: **`~20,6 GB/dia` (`~618 GB/mês` / `~7,4 TB/ano`)**, aderente ao orçamento de nuvem do Bloco B (`R$ 88.000/mês`).

### 7.2 Diagrama de Casos de Uso (UML)
Alinhado exatamente ao diagrama oficial do projeto ([`docs/img/diagrama_casos_de_uso_uml.jpg`](./docs/img/diagrama_casos_de_uso_uml.jpg)):

![Diagrama de Casos de Uso — Sistema de Gestão Logística](./docs/img/diagrama_casos_de_uso_uml.jpg)

```mermaid
flowchart LR
  CC(["Central de Controle"])
  MOT(["Motorista de Caminhao"])
  SENS(["Sensores do Caminhao"])

  subgraph SGL["Sistema de Gestao Logistica (Rota Perfeita)"]
    UC_REV["Planejar revezamento de motoristas"]
    UC_JOR["Verificar jornada e periodos de descanso"]
    UC_CAR["Alocar cargas e reduzir frete morto"]
    UC_MON["Monitorar conducao e jornada"]
    UC_IND["Acompanhar indicadores operacionais"]

    UC_COND["Conduzir caminhao"]
    UC_ROTA["Escolher rota"]
    UC_SUG["Receber sugestoes de rota"]

    UC_COMB["Monitorar consumo de combustivel"]
    UC_PESO["Medir peso da carga"]
    UC_MAN["Monitorar manutencao de pecas"]
    UC_PNEU["Acompanhar troca de pneus"]
  end

  CC --> UC_REV & UC_CAR & UC_MON & UC_IND
  UC_REV -. "<<include>>" .-> UC_JOR

  MOT --> UC_COND & UC_ROTA & UC_SUG
  UC_SUG -. "<<extend>>" .-> UC_ROTA

  SENS --> UC_COMB & UC_PESO & UC_MAN & UC_PNEU
```

### 7.3 Diagrama de Classes do Domínio (UML)
Alinhado exatamente ao diagrama oficial do projeto ([`docs/img/diagrama_classes_uml.jpg`](./docs/img/diagrama_classes_uml.jpg)):

![Diagrama de Classes UML — Sistema de Gestão Logística Rota Perfeita](./docs/img/diagrama_classes_uml.jpg)

```mermaid
classDiagram
  class CentralDeControle {
    -String idOperacao
    -Int frotaAtiva
    -Float custoMedioKm
    -Float economiaTotalBRL
    +planejarRevezamento() void
    +aprovarFreteRetorno() void
    +autorizarBaldeacaoVUC() void
    +acompanharIndicadores() void
  }
  class Motorista {
    -String idMotorista
    -String nome
    -String categoriaCNH
    -Int minutosAteDescanso
    +conduzirCaminhao() void
    +verificarLeiDescanso() Boolean
    +confirmarAlertaIA() void
    +acionarSOS() void
  }
  class AppMotorista {
    -String modoNavegacao
    -Boolean vozAtiva
    -String ultimoAlerta
    -Int camerasConectadas
    +exibirAlertaEcoDriving() void
    +exibirDesvioSeguranca() void
    +notificarParadaHub() void
    +lerInstrucaoPorVoz() void
  }
  class Carga {
    -String idCarga
    -String tipoProduto
    -Float pesoTons
    -Boolean freteRetorno
    -Boolean requerVUC
    +alocarFreteRetorno() void
    +calcularRateioCusto() Float
    +sugerirBaldeacaoVUC() void
  }
  class Caminhao {
    -String idVeiculo
    -String placa
    -String modelo
    -Float capacidadeMaxTons
    -Float custoAtualKm
    -String linkConexao
    +calcularCustoRealKm() Float
    +atualizarPosicaoGPS() void
  }
  class TrackAI {
    -Int latenciaMediaMs
    -Int limiteScoreRisco
    -String modeloPreditivo
    +recalcularRotaSub500ms() Rota
    +preverFalhaMecanica() Boolean
    +buscarFreteRetorno() Carga
    +orientarEcoDriving() String
  }
  class HubRevezamento {
    -String idHub
    -String nomeLocal
    -String rodovia
    -Float km
    -DateTime janelaEncontro
    +validarLeiDescanso() Boolean
    +registrarTrocaCarreta() void
    +realizarBaldeacaoVUC() void
  }
  class ParadaNoHub {
    -DateTime dataHora
    -String responsavelTroca
    -String tipoOperacao
    +registrarEvento() void
  }
  class TelemetriaEGemeoDigital {
    -Float nivelCombustivelL
    -Float pesoAtualTons
    -Float desgastePecasPct
    -Float pressaoPneusPSI
    -Float saudeGeralPct
    +coletarOBD2Criptografado() void
    +enviarVia5GSatelite() void
    +simularDesgasteNuvem() Float
  }
  class Rota {
    -String idRota
    -String origem
    -String destino
    -Float distanciaKm
    -Int scoreRiscoAtual
    +bloquearTrechoPerigoso() void
    +aplicarDesvioSeguro() void
    +calcularCustoTotal() Float
  }

  CentralDeControle "1" --> "1..*" Motorista : gerencia
  CentralDeControle "1" --> "0..*" Carga : aloca
  Motorista "1" --> "1" AppMotorista : utiliza
  Motorista "1" --> "1" Caminhao : conduz
  Caminhao "1" --> "0..*" Carga : transporta
  Caminhao "1" --> "1" TelemetriaEGemeoDigital : possui
  Caminhao "1..*" --> "1" Rota : segue
  TrackAI "1" --> "1..*" Caminhao : monitora
  TrackAI "1" --> "1..*" AppMotorista : envia alertas
  TrackAI "1" --> "1..*" Rota : otimiza
  TelemetriaEGemeoDigital ..> Rota : ajusta custo
  Carga "0..*" -- "0..*" HubRevezamento : passa por
  ParadaNoHub .. HubRevezamento : registra evento
```

### 7.4 Diagrama de Sequência (Fluxos Críticos `< 500 ms`)
```mermaid
sequenceDiagram
  autonumber
  participant SENS as Sensores / OBD-II / Starlink
  participant TWIN as TelemetriaEGemeoDigital
  participant AI as TrackAI (GPU)
  participant CC as CentralDeControle (Web)
  participant APP as AppMotorista (CarPlay)

  SENS->>TWIN: Pacote CAN J1939 criptografado (mTLS/AES-256)
  TWIN->>AI: Atualiza estado + consulta clima, risco e fretes

  alt Score de Risco >= 70 (RF06)
    AI->>AI: Bloqueia trecho e recalcula desvio (< 500 ms)
    AI-->>CC: Atualiza Mapa, alerta e KPI de risco
    AI-->>APP: Push de rota desviada + instrucao por voz
  else Retorno Vazio Detectado (RF04)
    AI->>AI: Busca Carga compativel no corredor (< 500 ms)
    AI-->>CC: Sugere alocacao de frete de retorno
    CC->>AI: Operador aprova alocacao
    AI-->>APP: Insere parada de coleta na Rota ativa
  else Anomalia Preditiva no Gemeo Digital (RF07)
    TWIN->>AI: Sinaliza degradacao termica/mecanica
    AI-->>CC: Destaca subsistema no Raio-X 3D
    CC->>TWIN: Agenda ParadaNoHub preventiva
    AI-->>APP: Notifica motorista com orientacao de parada segura
  end
```

### 7.5 Diagrama de Estados (Ciclo Operacional do Caminhão)
```mermaid
stateDiagram-v2
  [*] --> EmPatio: Simulacao previa no Gemeo Digital
  EmPatio --> EmRotaOtima: Viagem iniciada (OBD-II + Rede ativos)
  EmRotaOtima --> DesvioSeguranca: Score de Risco >= 70 (RF06)
  DesvioSeguranca --> EmRotaOtima: Trecho critico contornado
  EmRotaOtima --> AlertaManutencao: Anomalia detectada (RF07)
  AlertaManutencao --> EmHubRevezamento: Check-up preventivo agendado
  EmRotaOtima --> EmHubRevezamento: Janela Lei do Descanso (RF05)
  EmHubRevezamento --> EmRotaOtima: Troca concluida (ParadaNoHub)
  EmRotaOtima --> EmBaldeacaoVUC: Restricao urbana ZMRC (RF02)
  EmBaldeacaoVUC --> RetornoVazio: Carga transferida para VUCs
  EmRotaOtima --> RetornoVazio: Entrega concluida sem carga de volta
  RetornoVazio --> MatchAlocado: Frete de retorno aprovado (RF04)
  MatchAlocado --> EmRotaOtima: Coleta realizada no corredor
  RetornoVazio --> EmPatio: Retorno a base
```

---

## 8. Processo de Desenvolvimento, Equipe e Garantia de Qualidade (QA)

### 8.1 Metodologia e Governança
- **Framework Ágil:** **Scrum** com **12 Sprints de 2 semanas (24 semanas)** distribuídas nos **4 Marcos Físico-Financeiros** da `PROP-TT-2026-012`, seguidos de sustentação SaaS/DataOps até o Mês 12.
- **Gestão de Configuração:** versionamento em **Git/GitHub** (`villeneive/rota_perfeita`), revisão de código por pares, validação de sintaxe (`node --check script.js`) e controle de contratos de dados via *Schema Registry*.

### 8.2 Equipe de Desenvolvimento do Projeto (5 Desenvolvedores)
O desenvolvimento do sistema e da documentação técnica do projeto **Rota Perfeita** é conduzido por **5 desenvolvedores** (2º Período de Sistemas para Internet — IFAC):
- **Integrantes:** **Eduardo Amaro**, **Pedro Antunes**, **Sandro Rodrigo**, **Thierry Barrozo** e **Villeneive Dias**.
- **Frentes técnicas cobertas pela equipe:** Arquitetura & Desenvolvimento Web (Torre de Controle e Mapas), Visualização 3D WebGL (`Three.js` / Gêmeo Digital) & UX de Cabine (`AppMotorista` CarPlay), Engenharia de Dados & Lógica Preditiva (**Track AI**), Engenharia de Requisitos & Modelagem UML, e Garantia de Qualidade (QA) & Documentação.
*(Nota: na escala industrial da proposta comercial `PROP-TT-2026-012`, o Bloco C prevê ampliação para 8 profissionais dedicados durante os 12 meses de implantação em campo nos 650 caminhões e suporte Nível 3 24x7.)*

### 8.3 Estratégia de Testes e Qualidade (QA)
1. **Testes Unitários e de Contrato:** validação de `calcRouteCost`, `calcRiskScore`, física geodésica (`Haversine`) e contrato `telemetry.can.raw.v1` (com *Dead Letter Queue* para pacotes inválidos).
2. **Testes de Integração e Bancada CAN:** leitura SAE J1939, deduplicação idempotente após perda de sinal (buffer SQLite) e integração ERP/TMS (`MDF-e`/`CT-e`).
3. **Testes de Carga e Desempenho:** simulação de pico de `6.500 evt/s` garantindo latência **`< 500 ms` (`p99`)**.
4. **Testes de Segurança (SecOps):** atestação `TPM 2.0`, `mTLS 1.3`, `AES-256-GCM` e simulação de *jamming*.
5. **Validação em Campo (Piloto):** validação de usabilidade (Heurísticas de Nielsen / `WCAG AAA`) e medição do **baseline real de consumo de diesel** nos primeiros **50 caminhões** (Semana 6) antes da escala para 650 veículos.

---

## 9. Cronograma Macro, Orçamento e Viabilidade Econômica (`PROP-TT-2026-012`)

### 9.1 Cronograma Físico-Financeiro (24 Semanas + Sustentação até Mês 12)

| Marco | Prazo | Frota Ativa | Entregas Principais | Desembolso (`BRL`) | % |
|---|---|---:|---|---:|---:|
| **1. Mobilização & Piloto** | Semanas 1–6 | **50** | 1º lote de hardware, Cloud/Kafka Zero-Trust, parser CAN, Bronze/Silver, app base e **baseline real de diesel**. | `R$ 3.551.550,00` | 30% |
| **2. Escala Fase I** | Semanas 7–12 | **300** | Camada Gold (Star Schema), Gêmeo Digital 1:1, Torre Web + CarPlay homologados em 300 caminhões. | `R$ 3.551.550,00` | 30% |
| **3. Escala Fase II** | Semanas 13–18 | **650** | **Track AI** em produção (predição de peças, risco `< 500 ms`, Eco-Driving, frete de retorno, hubs/ZMRC). | `R$ 2.959.625,00` | 25% |
| **4. Go-Live & SaaS** | Semanas 19–24 *(+ até M12)* | **650** | Conector ERP/TMS, treinamento de 650+ motoristas, aceite definitivo e sustentação SaaS 24x7 (`SLA 99,9%`). | `R$ 1.775.775,00` | 15% |
| **Total Contratual (Ano 1)** | **12 Meses** | **650** | **650 Caminhões Modernizados + Plataforma Completa + Suporte 24x7** | **`R$ 11.838.500,00`** | **100%** |

### 9.2 Resumo Orçamentário e Análise de Viabilidade em 3 Cenários
- **Investimento Ano 1:** **`R$ 11.838.500,00`** (`R$ 18.213,08`/caminhão · folga de `R$ 161.500,00` / `1,35%` abaixo do teto de `R$ 12.000.000,00`):
  - **Bloco A (Hardware Embarcado, Conectividade e Instalação 24V — 65,1%):** `R$ 7.704.500,00`
  - **Bloco B (Cloud, GPU, APIs e Mensageria IoT — 8,9%):** `R$ 1.056.000,00`
  - **Bloco C (Engenharia Truck Tracker, IA, Implantação e SaaS — 26,0%):** `R$ 3.078.000,00`
- **Custo Recorrente do Cliente no Ano 2 (SaaS + Cloud):** `R$ 1.914.000,00/ano` (`R$ 245,38`/caminhão/mês).
- **Retorno da Transportadora (Auditado em 3 Cenários — `DOCUMENTACAO_ENGENHARIA_DE_DADOS.md`):**

| Indicador Financeiro | Cenário Proposta | Cenário Ajustado *(margem 30% no frete retorno)* | Cenário Conservador *(diesel 5%, manut. 50%, frete 30%)* |
|---|---:|---:|---:|
| Benefício mensal pleno (`BRL`) | `R$ 2.112.500` | `R$ 1.703.000` | `R$ 1.043.368` |
| Payback (operação plena) | 5,6 meses | 7,0 meses | 11,3 meses |
| **Payback (instalação gradual 50→300→650)** | **Mês 9** | **Mês 10** | **Mês 15** |
| **ROI Ano 1 (instalação gradual)** | **65,7%** | **33,6%** | **-18,2%** |
| **Saldo acumulado em 24 meses (`BRL`)** | **`R$ 31.209.950`** | **`R$ 22.494.152`** | **`R$ 8.454.537`** |

---

## 10. Matriz de Riscos do Projeto

| ID | Risco Identificado | Categoria | Prob. | Impacto | Estratégia de Mitigação |
|---|---|---|---:|---:|---|
| **R01** | Perda de sinal celular em corredores remotos (BR-153, BR-163, BR-364). | Técnico | Alta | Alto | Dual-SIM 5G/4G + M2M em 100% da frota + **100 Starlink LEO** nas rotas críticas + buffer SQLite com deduplicação. |
| **R02** | Baseline real de diesel divergir da premissa (`-8,5%`). | Negócio | Média | Alto | Medir **baseline real** na camada Gold durante o piloto de **50 caminhões (Semana 6)** antes da escala. |
| **R03** | Estouro de orçamento por câmbio (folga de `1,35%` no teto de `R$ 12M`) ou nuvem/vídeo. | Financeiro | Média | Alto | FinOps no Bloco B (auto-scaling GPU, Parquet/Zstd) e retenção de vídeo bruto no MDVR SSD local. |
| **R04** | Resistência cultural ou distração dos motoristas na cabine. | Operacional | Média | Alto | Interface `AppMotorista` validada por Heurísticas de Nielsen (`WCAG AAA`, voz, 1 alerta por vez) + treinamento em pátio. |
| **R05** | Tentativa de fraude, interceptação ou *jamming* em roubo de carga. | Segurança | Média | Crítico | Arquitetura Zero-Trust (`TPM 2.0`, `mTLS 1.3`, `AES-256-GCM`), detecção de *jamming* e trava satelital. |
| **R06** | Falha de hardware embarcado parando veículo em operação. | Operacional | Baixa | Médio | **20 kits reserva (RMA / ~3%)** posicionados nos hubs para substituição imediata. |

---

## 11. Considerações Finais e Referências

O projeto **Rota Perfeita** integra Engenharia de Requisitos, Modelagem UML, Arquitetura Orientada a Eventos, Engenharia de Dados, Segurança Zero-Trust, Usabilidade e Análise de Viabilidade Econômica, com rastreabilidade direta entre o protótipo executável e a especificação de produção.

### Referências Técnicas, Normativas e Documentais
- **ISO/IEC/IEEE 29148:2018** — *Systems and software engineering — Life cycle processes — Requirements engineering*.
- **ISO/IEC 25010:2023** — *Systems and software Quality Requirements and Evaluation (SQuaRE)*.
- **SAE J1939** — *Serial Control and Communications Heavy Duty Vehicle Network*.
- **W3C WCAG 2.1 (Nível AAA)** e **10 Heurísticas de Usabilidade de Jakob Nielsen**.
- **Brasil — Lei nº 13.103/2015** (Lei do Motorista Profissional / Lei do Descanso).
- **Brasil — Lei nº 13.709/2018** (Lei Geral de Proteção de Dados Pessoais — LGPD).
- **Artefatos do Repositório:** [`index.html`](./index.html) · [`style.css`](./style.css) · [`script.js`](./script.js) · [`PROPOSTA_ORCAMENTARIA_12M.md`](./PROPOSTA_ORCAMENTARIA_12M.md) · [`DOCUMENTACAO_ENGENHARIA_DE_DADOS.md`](./DOCUMENTACAO_ENGENHARIA_DE_DADOS.md).
