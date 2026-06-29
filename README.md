<div align="center">

<img src="imagem_1.png" alt="MODULE RELAY SMD — Vista Superior" width="800"/>

# MODULE RELAY SMD

**Módulo de relé isolado com acionamento por nível alto (High Level Trigger), circuito totalmente SMD, isolação óptica via PC817 e relé 12VDC / 15A**

[![KiCad](https://img.shields.io/badge/KiCad-10-blue?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![Relé](https://img.shields.io/badge/Rel%C3%A9-12VDC%2015A-darkred)](.)
[![Isolação](https://img.shields.io/badge/Isola%C3%A7%C3%A3o-%C3%93ptica%20PC817-orange)](.)
[![Trigger](https://img.shields.io/badge/Trigger-High%20Level-green)](.)
[![ZAT ELECTRONIC](https://img.shields.io/badge/Feito%20por-ZAT%20Electronic-black)](.)
[![Made in Brazil](https://img.shields.io/badge/Made%20in-Brazil%20%F0%9F%87%A7%F0%9F%87%B7-009c3b)](.)

</div>

---

## 📋 Índice

- [MODULE RELAY SMD](#module-relay-smd)
  - [📋 Índice](#-índice)
  - [Visão Geral](#visão-geral)
  - [Renders 3D](#renders-3d)
  - [Funcionalidades](#funcionalidades)
  - [Diagrama de Funcionamento](#diagrama-de-funcionamento)
  - [Especificações Técnicas](#especificações-técnicas)
  - [Lista de Materiais](#lista-de-materiais)
  - [Pinagem dos Conectores](#pinagem-dos-conectores)
    - [J1 — Entrada (Controle)](#j1--entrada-controle)
    - [J2 — Saída (Carga)](#j2--saída-carga)
  - [Aplicações](#aplicações)
  - [Estrutura do Repositório](#estrutura-do-repositório)
  - [Como Usar](#como-usar)
    - [Conexão básica com Arduino / ESP32](#conexão-básica-com-arduino--esp32)
    - [Exemplo de código Arduino](#exemplo-de-código-arduino)
  - [⚠️ Avisos de Segurança](#️-avisos-de-segurança)
  - [Sobre](#sobre)

---

## Visão Geral

**MODULE RELAY SMD** é um módulo de acionamento de relé com **isolação galvânica total** entre o circuito de controle e a carga, projetado pela **ZAT ELECTRONIC** utilizando **KiCad 10**. O módulo foi desenvolvido com componentes **SMD** para um layout compacto e profissional.

O circuito utiliza o optoacoplador **PC817S** para isolar eletricamente o sinal de controle (proveniente de microcontroladores como Arduino, ESP32, etc.) do circuito de potência. O transistor **MMBT2222A** (SOT-23) aciona a bobina do relé de **12VDC / 15A**, capaz de comutar cargas de até **15A em 125VAC ou 24VDC**.

> ⚡ **High Level Trigger** — o relé é acionado com sinal lógico alto (+3,3V ou +5V) no pino de entrada, com proteção por isolação óptica para máxima segurança do microcontrolador.

---

## Renders 3D

<div align="center">

<img src="imagem_1.png" alt="Vista Superior" width="700"/>

*Vista superior — relé, optoacoplador PC817S, transistor SOT-23 e bornes KRE*

<br/>

<img src="imagem_2.png" alt="Vista Isométrica" width="700"/>

*Vista isométrica — layout compacto com componentes SMD e relé de potência PTH*

</div>

---

## Funcionalidades

- ✅ **Relé 12VDC / 15A** — bobina 12VDC, contatos 15A 125VAC / 15A 24VDC
- ✅ **Isolação óptica via PC817S** — proteção galvânica total entre controle e carga
- ✅ **Transistor MMBT2222A-TP** (SOT-23) — driver de base para acionamento da bobina
- ✅ **Diodo de roda livre 1N4007** (SMD SMA) — proteção contra tensão reversa da bobina
- ✅ **LED de status SMD 0805** — indicação visual de relé acionado
- ✅ **High Level Trigger** — compatível com 3,3V e 5V (Arduino, ESP32, Raspberry Pi, etc.)
- ✅ **Bornes KRE parafuso** (3 pinos, passo 5,0mm) — conexão robusta para entrada e saída
- ✅ **Layout SMD compacto** — projetado com KiCad 10, resistores em 0805
- ✅ **Made in Brazil** — serigrafia na PCB

---

## Diagrama de Funcionamento

```
Microcontrolador / Sinal de Controle
        │
    +IN ●──[R1 470Ω]──► PC817S (LED interno)
    GND ●──────────────► PC817S (GND interno)
                               │
                         (Isolação óptica)
                               │
                        PC817S (Transistor)
                               │
              +12V ──[R2]──► Base MMBT2222A
                               │
                        Coletor MMBT2222A
                               │
                    [R3]──► Bobina K1 (Relé 12V)
                               │
                         [D1 1N4007] ← Flyback
                               │
                        GND ───┘

                    Contatos do Relé (J2 — OUT)
                    ┌──────────────────────────┐
                    │  COM │  NO  │  NC        │
                    └──────────────────────────┘
                    Carga: até 15A / 125VAC
```

---

## Especificações Técnicas

| Parâmetro | Valor |
|-----------|-------|
| **Relé** | 12VDC / 15A |
| **Tensão da Bobina** | 12VDC |
| **Corrente máx. de carga (AC)** | 15A @ 125VAC |
| **Corrente máx. de carga (DC)** | 15A @ 24VDC |
| **Tipo de contato** | SPDT (Form C) — NO, NC, COM |
| **Tensão de alimentação do módulo** | +12V |
| **Tensão de controle (sinal IN)** | 3,3V a 5V (High Level Trigger) |
| **Isolação** | Óptica — PC817S |
| **Transistor driver** | MMBT2222A-TP (SOT-23, NPN) |
| **Diodo de proteção** | 1N4007 (SMD SMA) |
| **LED de status** | SMD 0805 |
| **Resistores** | SMD 0805 |
| **Conectores** | Borne KRE parafuso 3 pinos, passo 5,0mm |
| **Ferramenta de Projeto** | KiCad 10 |
| **Tipo de montagem** | SMD + PTH (relé e bornes) |

---

## Lista de Materiais

| Ref | Componente | Valor / Parte | Encapsulamento |
|-----|-----------|--------------|----------------|
| K1 | Relé de Potência | 12VDC / 15A | PTH (bobina SMD pad) |
| U1 | Optoacoplador | PC817S | SOP-4 SMD |
| Q1 | Transistor NPN | MMBT2222A-TP | SOT-23 SMD |
| D1 | Diodo de Roda Livre | 1N4007 | SMA SMD |
| L1 | LED de Status | LED | 0805 SMD |
| R1 | Resistor de entrada (opto) | 470Ω | 0805 SMD |
| R2 | Resistor de base (transistor) | 4,7KΩ | 0805 SMD |
| R3 | Resistor pull-down | 10KΩ | 0805 SMD |
| R4 | Resistor de LED | 220Ω | 0805 SMD |
| J1 | Borne de Entrada (Controle) | +12V, +IN, GND | KRE 3 pinos 5,0mm |
| J2 | Borne de Saída (Carga) | COM, NO, NC | KRE 3 pinos 5,0mm |

---

## Pinagem dos Conectores

### J1 — Entrada (Controle)

| Pino | Sinal | Descrição |
|------|-------|-----------|
| 1 | +12V | Alimentação da bobina do relé |
| 2 | +IN | Sinal de controle (3,3V–5V = relé ON) |
| 3 | GND | Terra comum |

### J2 — Saída (Carga)

| Pino | Sinal | Descrição |
|------|-------|-----------|
| 1 | COM | Terminal comum do relé |
| 2 | NO | Normalmente aberto (fecha quando acionado) |
| 3 | NC | Normalmente fechado (abre quando acionado) |

---

## Aplicações

- 🏠 **Automação residencial** — acionamento de lâmpadas, tomadas e ventiladores
- 🤖 **Projetos com Arduino e ESP32** — controle de cargas AC com isolação galvânica
- 🏭 **Automação industrial leve** — acionamento de solenoides, motores e atuadores
- 💡 **Controle de iluminação** — painéis de LED de alta potência e luminárias
- 🔌 **Proteção de circuitos** — isolação entre lógica de baixa tensão e rede elétrica
- 📡 **IoT e domótica** — integração com sistemas MQTT, Home Assistant, etc.

---

## Estrutura do Repositório

```
MODULE_RELAY_SMD/
├── MODULE_RELAY_SMD.kicad_pro    # Arquivo de projeto KiCad
├── MODULE_RELAY_SMD.kicad_sch    # Esquemático (KiCad 10)
├── MODULE_RELAY_SMD.kicad_pcb    # Layout da PCB (KiCad 10)
├── MODULE_RELAY_SMD.kicad_prl    # Configurações locais do projeto
├── packages3D/                   # Modelos 3D arquivados (STEP / WRL)
│   ├── PC817S.STEP
│   ├── Relé_12VDC_15A.STEP
│   ├── DG306-5.0-03P-12-00AH.STEP
│   ├── Transistor-sot-23.step
│   └── ...
├── fp-info-cache                 # Cache de footprints
├── imagem_1.png                  # Render superior da PCB
├── imagem_2.png                  # Render isométrico da PCB
└── README.md
```

---

## Como Usar

### Conexão básica com Arduino / ESP32

```
Arduino / ESP32          MODULE RELAY SMD
─────────────────        ─────────────────
GND          ────────►   J1 - GND
5V ou 3.3V   ────────►   (não conectar aqui)
Pino digital ────────►   J1 - +IN

Fonte 12VDC (+) ──────►  J1 - +12V
Fonte 12VDC (-) ──────►  J1 - GND

Carga AC/DC  ────────►   J2 - COM + NO (ou NC)
```

### Exemplo de código Arduino

```cpp
#define RELAY_PIN 7

void setup() {
  pinMode(RELAY_PIN, OUTPUT);
  digitalWrite(RELAY_PIN, LOW); // relé desligado na inicialização
}

void loop() {
  digitalWrite(RELAY_PIN, HIGH); // aciona o relé
  delay(1000);
  digitalWrite(RELAY_PIN, LOW);  // desaciona o relé
  delay(1000);
}
```
## ⚠️ Avisos de Segurança

> 🔴 **ATENÇÃO — TENSÕES PERIGOSAS**

- Este módulo pode comutar tensões de **rede elétrica (110V / 220V AC)**. Manuseie com extremo cuidado.
- **Nunca toque nos terminais J2 (OUT)** enquanto houver carga CA conectada e o circuito energizado.
- Utilize **caixa de proteção** adequada quando instalar em ambientes com acesso de pessoas.
- Respeite a **corrente máxima de 15A** nos contatos do relé.
- A isolação óptica protege o microcontrolador, mas **não substitui normas de segurança elétrica**.
- Projeto destinado a **profissionais e experimentadores experientes**.

---

## Sobre

<div align="center">

Projetado por **ZAT ELECTRONIC**

*MODULE RELAY SMD — Made in Brazil 🇧🇷*

[![KiCad](https://img.shields.io/badge/Projetado%20com-KiCad-blue)](https://www.kicad.org/)
[![Open Source Hardware](https://img.shields.io/badge/Open%20Source-Hardware-brightgreen)](https://www.oshwa.org/)

</div>