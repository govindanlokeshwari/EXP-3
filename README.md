## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** |Lokeshwari.G | **Reg. No.:** |26018135 |
|---|---|---|---|
| **Date:** |03/12/2026 | **Batch / Section:** |26ODJ166 |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

<img width="760" height="680" alt="Screenshot 2026-12-03 105235" src="https://github.com/user-attachments/assets/d58c7897-5db5-4f21-8769-c5deffc11054" />


**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection
<img width="707" height="537" alt="image" src="https://github.com/user-attachments/assets/6983888b-622c-45da-b88a-012ee361935f" />

## B. CROSS CONNECTION

### Circuit diagram
<img width="858" height="605" alt="Screenshot 2026-12-03 105048" src="https://github.com/user-attachments/assets/b34d108c-80e9-4444-9c97-1a4ca0765c32" />


**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

<img width="1075" height="771" alt="Screenshot 2026-12-03 103703" src="https://github.com/user-attachments/assets/b6f18fca-d129-45e0-97d9-f78caccc09c5" />


## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation
Input:
<img width="1047" height="643" alt="Screenshot 2026-12-03 102654" src="https://github.com/user-attachments/assets/a3bc55f8-fd5a-43b2-bec0-679180e9be2c" />
Output:
<img width="1036" height="491" alt="Screenshot 2026-12-03 102724" src="https://github.com/user-attachments/assets/ba173b0a-da46-45ff-8cef-8f6007427dff" />

**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

Input:
<img width="1022" height="570" alt="Screenshot 2026-12-03 102742" src="https://github.com/user-attachments/assets/861fe6b2-3991-4d99-a719-efc805547a12" />
Output:
<img width="1011" height="487" alt="Screenshot 2026-12-03 102802" src="https://github.com/user-attachments/assets/77199b1a-74a2-4405-be7f-7d9d98c8c7bd" />



**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
