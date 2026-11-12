# MODULE RELAY SMD — Revisão R01 — 2026-11-12
Zat Electronic · KiCad 10.0 · padrão Zat (doc 11)

## Troca de componente (autorizada) — U1
- PC817 -> Isolator:LTV-357T (SOP-4 2,54 mm, mesma pinagem 1 A / 2 K / 3 E / 4 C; equivalente EL357N).
  O PC817S (gull-wing DIP-4, terminais a ~10 mm) não soldava no footprint SOIC-4 (pads a 6,5 mm).
- Footprint: Package_SO:SO-4_4.4x3.6mm_P2.54mm (o do símbolo).
  Pads a 6,3 mm (antes 6,5 mm), 2 x 0,64 mm. Cada pad deslocou 0,1 mm; as trilhas continuam ligadas.

## Esquema
- Esquema plano -> capa A2 + 2 folhas: 02 RELÉ (opto + driver + relé), 03 CONEXÕES (J1 / J2 + PWR_FLAG).
- Reanotação: o LED L1 virou D1 (prefixo de LED). Diodo D1 -> D2, R3 -> R2, R4 -> R3, R2 -> R4. U1, Q1, K1, J1, J2, R1 iguais.
- Q1: Transistor_BJT:MMBT2222A + Package_TO_SOT_SMD:SOT-23. A biblioteca digikey não está instalada.
  Pads 0,11 mm mais para dentro; as trilhas continuam ligadas.
- D2 (roda-livre): 1N4007 (símbolo DO-41) -> Device:D, valor S1M. O S1M é o 1N4007 em SMA, footprint igual.
- J1/J2: ZAT_Connector:Screw_Terminal_01x03 + ZAT_TerminalBlock 03P DG306 (3D DG306). Pinos nos mesmos pontos.
- K1: ZAT_Relay_THT:Relay_SPDT_SANYOU_SRD_Series_Form_C_AY1RC2.
  Cópia do KiCad + 3D ${ZAT_3D}/RELE/RELÉ AY1RC2 12VDC 15A.STEP.
- PWR_FLAG em GND e +12V. Valores normalizados (220R, 4k7, 10k, 470R). Nenhuma severidade em "ignore".

## PCB (cobre: só os pads do U1 e do Q1 citados acima)
- Furos REF** -> H1..H4, "Not in schematic" (resolve duplicate_footprints e extra_footprint).
- Logos: courtyard real + "Not in schematic".
  Os 4 desenhos de parafuso foram afastados 1,2-1,5 mm dos furos (o courtyard encostava no do furo).
- Referências visíveis em F.SilkS 1,0 mm. A ref H3 fica entre o furo e o J2 (encosta 0,1 mm nos courtyards).
- Zona GND sem preenchimento salvo (pads mudaram): preencher com B. Simulação: todo o GND fica num só grupo.

## Biblioteca global (já gravada no PC)
- footprints/ZAT_Relay_THT.pretty (nova): Relay_SPDT_SANYOU_SRD_Series_Form_C_AY1RC2. fp-lib-table: + ZAT_Relay_THT.

## README
- Conferido contra o circuito: valores (R1 220R, R2 4k7, R3 470R, R4 10k), diagrama, peças (LTV-357T, S1M).
- Pinagem do J2 corrigida para o que está impresso na placa: 1 NO, 2 COMUM, 3 NC.

## Pontos de projeto
- IMPORTANTE: NÃO há isolação galvânica. O LED do opto volta para o mesmo GND do borne J1 que alimenta a bobina.
  A serigrafia "ISOLATED MODULE RELAY" e o README antigo diziam o contrário.
  Para isolar de verdade: borne separado para o GND da entrada (exige mudar o layout).
- MELHORIA: R3 470R dá ~21 mA no LED 0805; 1k reduz para ~10 mA.
- IMPORTANTE: as trilhas dos contatos (COMUM / NO / NC, até 125 VAC) estão no B.Cu dentro da zona GND (folga 0,3 mm).
  Para uso na rede: keepout da zona GND em volta dos contatos e do J2 (folga >= 3 mm) e conferir a creepage. Não alterado nesta revisão.

## Após abrir no KiCad
1. Reiniciar o KiCad (tabela de bibliotecas atualizada).
2. ERC no esquema.
3. PCB: B (preencher zonas) -> F8 (deve vir sem alterações) -> DRC.
