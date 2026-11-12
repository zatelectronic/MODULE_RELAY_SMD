<div align="center">

<img src="imagem_1.png" alt="MODULE RELAY SMD — Vista Superior" width="800"/>

# MODULE RELAY SMD

**Módulo de relé isolado com acionamento por nível alto (High Level Trigger), circuito totalmente SMD, acionamento por optoacoplador (LTV-357T) e relé 12VDC / 15A**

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

**MODULE RELAY SMD** é um módulo de acionamento de relé com **acionamento por optoacoplador** (a entrada +IN e a bobina usam o mesmo GND do borne J1: não há isolação galvânica entre controle e alimentação; os contatos do relé são isolados da bobina), projetado pela **ZAT ELECTRONIC** utilizando **KiCad 10**. O módulo foi desenvolvido com componentes **SMD** para um layout compacto e profissional.

O circuito utiliza o optoacoplador **LTV-357T** (SOP-4, equivalente EL357N) para acoplar o sinal de controle (proveniente de microcontroladores como Arduino, ESP32, etc.) do circuito de potência. O transistor **MMBT2222A** (SOT-23) aciona a bobina do relé de **12VDC / 15A**, capaz de comutar cargas de até **15A em 125VAC ou 24VDC**.

> ⚡ **High Level Trigger** — o relé é acionado com sinal lógico alto (+3,3V ou +5V) no pino de entrada, com o LED do optoacoplador como carga do pino do microcontrolador.

---

## Renders 3D

<div align="center">

<img src="imagem_1.png" alt="Vista Superior" width="700"/>

*Vista superior — relé, optoacoplador SOP-4, transistor SOT-23 e bornes KRE (render da versão original)*

<br/>

<img src="imagem_2.png" alt="Vista Isométrica" width="700"/>

*Vista isométrica — layout compacto com componentes SMD e relé de potência PTH*

</div>

---

## Funcionalidades

- ✅ **Relé 12VDC / 15A** — bobina 12VDC, contatos 15A 125VAC / 15A 24VDC
- ✅ **Optoacoplador LTV-357T** (SOP-4) — aciona o driver; controle e bobina compartilham o GND
- ✅ **Transistor MMBT2222A** (SOT-23) — driver de base para acionamento da bobina
- ✅ **Diodo de roda livre S1M** (SMA, equivalente SMD do 1N4007) — proteção contra tensão reversa da bobina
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
    +IN ●──[R1 220Ω]──► U1 LTV-357T (LED, pino 1) ── pino 2 ── GND
                               │ (acoplamento óptico)
    +12V ─────────────► U1 coletor (pino 4)
                        U1 emissor (pino 3) ──[R2 4,7kΩ]──┬──► Base Q1 MMBT2222A
                                                        [R4 10kΩ]
                                                          │
                                                         GND
    +12V ──┬──────────────┬─────────[R3 470Ω]──[D1 LED]──┐
       [Bobina K1]   [D2 S1M] (roda livre)               │
           └──────────────┴──────────────────────────────┴──► Coletor Q1 (emissor no GND)

                    Contatos do Relé (J2 — OUT)
                    ┌──────────────────────────┐
                    │  NO  │ COMUM │  NC       │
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
| **Optoacoplador** | LTV-357T (SOP-4) — GND comum com a bobina |
| **Transistor driver** | MMBT2222A (SOT-23, NPN) |
| **Diodo de proteção** | S1M (SMA) |
| **LED de status** | SMD 0805 |
| **Resistores** | SMD 0805 |
| **Conectores** | Borne KRE parafuso 3 pinos, passo 5,0mm |
| **Ferramenta de Projeto** | KiCad 10 |
| **Tipo de montagem** | SMD + PTH (relé e bornes) |

---

## Lista de Materiais

| Ref | Componente | Valor / Parte | Encapsulamento |
|-----|-----------|--------------|----------------|
| K1 | Relé de Potência | AY1RC2 12VDC / 15A | PTH (pinagem SANYOU SRD) |
| U1 | Optoacoplador | LTV-357T (equiv. EL357N) | SOP-4 2,54 mm SMD |
| Q1 | Transistor NPN | MMBT2222A | SOT-23 SMD |
| D2 | Diodo de Roda Livre | S1M (1N4007 SMD) | SMA SMD |
| D1 | LED de Status | LED | 0805 SMD |
| R1 | Resistor de entrada (LED do opto) | 220Ω | 0805 SMD |
| R2 | Resistor série da base | 4,7kΩ | 0805 SMD |
| R4 | Resistor pull-down da base | 10kΩ | 0805 SMD |
| R3 | Resistor do LED de status | 470Ω | 0805 SMD |
| J1 | Borne de Entrada (Controle) | +12V, +IN, GND | KRE 3 pinos 5,0mm |
| J2 | Borne de Saída (Carga) | NO, COMUM, NC | KRE 3 pinos 5,0mm |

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
| 1 | NO | Normalmente aberto (fecha quando acionado) |
| 2 | COMUM | Terminal comum do relé |
| 3 | NC | Normalmente fechado (abre quando acionado) |

---

## Aplicações

- 🏠 **Automação residencial** — acionamento de lâmpadas, tomadas e ventiladores
- 🤖 **Projetos com Arduino e ESP32** — controle de cargas AC
- 🏭 **Automação industrial leve** — acionamento de solenoides, motores e atuadores
- 💡 **Controle de iluminação** — painéis de LED de alta potência e luminárias
- 🔌 **Proteção de circuitos** — isolação entre lógica de baixa tensão e rede elétrica
- 📡 **IoT e domótica** — integração com sistemas MQTT, Home Assistant, etc.

---

## Estrutura do Repositório

```
MODULE_RELAY_SMD/
├── MODULE_RELAY_SMD.kicad_pro    # Arquivo de projeto KiCad 10
├── MODULE_RELAY_SMD.kicad_sch    # Esquemático: capa A2 (índice das folhas)
├── RELAY.kicad_sch               # Folha 02: optoacoplador + driver + relé
├── CONN.kicad_sch                # Folha 03: bornes IN / OUT + PWR_FLAG
├── MODULE_RELAY_SMD.kicad_pcb    # Layout da PCB (KiCad 10)
├── MODULE_RELAY_SMD.kicad_prl    # Configurações locais
├── MODULE_RELAY_SMD.kicad_dru    # Regras customizadas (vazio: version 1)
├── Zat_TitleBlock.kicad_wks      # Title block ZAT ELECTRONIC
├── packages3D/                   # Modelos 3D arquivados (referência)
├── imagem_1.png                  # Render superior da PCB
├── imagem_2.png                  # Render isométrico da PCB
├── LEIA-ME_REVISAO_R01.md        # O que mudou na revisão R01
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