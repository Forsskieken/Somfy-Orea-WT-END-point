# Somfy-Orea-WT-END-point
In home assistance with a 2PM Shelly Gen4 one can set endpoints.
First make sure the Shelly 2PM GEN4 is in Switch position.
<img width="1528" height="442" alt="image" src="https://github.com/user-attachments/assets/2b0eca5f-0b45-4737-969c-cc368df1d42c" />


One can alter the switch1  and switch0 if one used wago. Brown to black and black to brown, or switch 
O1 and O2 with the swap inputs.
<img width="1499" height="724" alt="image" src="https://github.com/user-attachments/assets/12d6549a-c3a5-444e-9643-afd714eec027" />



In Home Assistant make a card:

The card:
```
type: vertical-stack
title: Luifel — afstellen (TIJDELIJK)
cards:
  - type: grid
    columns: 1
    square: false
    cards:
      - type: button
        name: Stap 1 · Beide 3 s
        icon: mdi:swap-vertical-bold
        tap_action:
          action: perform-action
          perform_action: script.awning_stap1
      - type: button
        name: Stap 2 · Op 3 s
        icon: mdi:arrow-up-bold
        tap_action:
          action: perform-action
          perform_action: script.awning_stap2
      - type: button
        name: Stap 3 · Neer (tot STOP)
        icon: mdi:arrow-down-bold
        tap_action:
          action: perform-action
          perform_action: script.awning_stap3
      - type: button
        name: Stap 4a · Op kort (tik)
        icon: mdi:chevron-up
        tap_action:
          action: perform-action
          perform_action: script.awning_stap4a
      - type: button
        name: Stap 4b · Op tot knikje (loop)
        icon: mdi:arrow-up-bold
        tap_action:
          action: perform-action
          perform_action: script.awning_stap4b
      - type: button
        name: Stap 5 · Beide 3 s
        icon: mdi:swap-vertical-bold
        tap_action:
          action: perform-action
          perform_action: script.awning_stap5
  - type: button
    name: STOP — alles uit
    icon: mdi:stop-circle
    tap_action:
      action: perform-action
      perform_action: script.awning_stop
  - type: grid
    columns: 2
    square: false
    cards:
      - type: button
        name: Oprollen (tot STOP)
        icon: mdi:arrow-up-bold-outline
        tap_action:
          action: perform-action
          perform_action: script.awning_loop_op
      - type: button
        name: uitklappen (tot STOP)
        icon: mdi:arrow-down-bold-outline
        tap_action:
          action: perform-action
          perform_action: script.awning_loop_neer
```          
As a script I used this:
```
awning_stop:
  alias: Luifel afstellen – STOP (alles uit)
  sequence:
    - service: switch.turn_off
      target: { entity_id: [switch.drukknop0, switch.drukknop1] }
 
awning_loop_op:
  alias: Luifel oprollen
  sequence:
    - service: switch.turn_on
      target: { entity_id: switch.drukknop1 }

awning_loop_neer:
    alias:  Luifel afrollen
    sequence:
      - service: switch.turn_on
        target: { entity_id: switch.drukknop0 }

 
awning_stap1:
  alias: Luifel afstellen – Beide 3 s (instelpuls)
  sequence:
    - service: switch.turn_on
      target: { entity_id: [switch.drukknop0, switch.drukknop1] }
    - delay: "00:00:03.30"
    - service: switch.turn_off
      target: { entity_id: [switch.drukknop0, switch.drukknop1] }

awning_stap2:
  alias: Luifel afstellen – Op 3 s (instelpuls)
  sequence:
    - service: switch.turn_on
      target: { entity_id: switch.drukknop1 }
    - delay: "00:00:03.30"
    - service: switch.turn_off
      target: { entity_id: switch.drukknop1}

awning_stap3:
  alias: Luifel afstellen – Neer LOOP (uitrollen tot STOP)
  sequence:
    - delay: "00:00:00.30"
    - service: switch.turn_on
      target: { entity_id: switch.drukknop0 }

awning_stap4a:
  alias: Luifel afstellen – Op 0,5 s (tik)
  sequence:
    - service: switch.turn_on
      target: { entity_id: switch.drukknop1 }
    - delay: "00:00:00.60"
    - service: switch.turn_off
      target: { entity_id: switch.drukknop1 }

awning_stap4b:
  alias: Luifel afstellen – Op LOOP (inrollen tot STOP)
  sequence:
    - service: switch.turn_on
      target: { entity_id: switch.drukknop1 }
    - delay: "00:00:04.60"
    - service: switch.turn_off
      target: { entity_id: switch.drukknop1 }

awning_stap5:
  alias: Luifel afstellen – Beide 3 s (instelpuls)
  sequence:
    - service: switch.turn_on
      target: { entity_id: [switch.drukknop0, switch.drukknop1] }
    - delay: "00:00:03.30"
    - service: switch.turn_off
      target: { entity_id: [switch.drukknop0, switch.drukknop1] }

awning_reset:
  alias: Luifel resetten 8 s (instelpuls)
  sequence:
    - service: switch.turn_on
      target: { entity_id: [switch.drukknop0, switch.drukknop1] }
    - delay: "00:00:09"
    - service: switch.turn_off
      target: { entity_id: [switch.drukknop0, switch.drukknop1] }
 ```         
