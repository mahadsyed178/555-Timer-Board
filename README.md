# 555-Timer-Board
The 555 Timer IC is one of the most popular ICs in electronics. It can be used in different applications such as LED blinking, pulse generation, time delay circuits, and oscillators.
This is a **555 timer astable oscillator that blinks an LED**, powered from 5 V.

**Main circuit (right):**
- An LM555 (U1) runs in astable mode. R1 (1k) and R2 (1k) charge and discharge the 47 µF timing capacitor, and the 555's output (pin 3) toggles continuously.
- The output drives LED D1 through the 1k current-limiting resistor R3, so the LED flashes.
- C1 (100 nF) on the CONT pin (5) filters noise on the control voltage.
- RST (pin 4) is tied high to +5V, so the timer is always enabled.
- The 10k pot (RV1) is wired between the timing node and the TRIG/THRES pins. Those inputs draw almost no current, so it probably has little effect on the blink rate. You may want to re-check that wiring if it was meant to be a frequency adjustment.

**Blink rate:** f ≈ 1.44 / ((R1 + 2·R2) × C) = 1.44 / (3 kΩ × 47 µF) ≈ **10 Hz**.

**Power and board items (left):**
- J1 is a 2-pin screw terminal for the +5V and GND input.
- C2 (10 nF) is a power-rail decoupling capacitor.
- H1–H4 are mounting holes, all tied to GND.
