# 🚨 Active Buzzer — Emergency & Danger Alert

An Arduino project using an **active buzzer module** to produce an urgent emergency alarm pattern. Great for alert systems, security triggers, or any project that needs a loud danger signal.

---

## 📦 Hardware Required

| Component | Quantity |
|---|---|
| Arduino UNO | 1 |
| Active Buzzer Module | 1 |
| USB Cable | 1 |
| Jumper Wires | 5 |

---

## 🔌 Wiring

| Buzzer Pin | Arduino Pin |
|---|---|
| S (Signal) | Digital 3 |
| – (Negative) | GND |
| + (Positive) | 5V |

---

## ⚙️ How It Works

The active buzzer has a built-in oscillator, so it only needs a HIGH/LOW signal to make sound — no frequency control needed.

The alarm pattern runs in a loop:
1. **3 short fast beeps** — initial alert
2. **1 long tone** — danger hold
3. **5 rapid beeps** — urgent escalation
4. **Short pause** — then repeats

---

## 📋 Specifications

| Property | Value |
|---|---|
| Working Voltage | 3.3V – 5V |
| Interface | Digital |
| Module Size | 30 × 20 mm |
| Weight | 4g |

---

## 📝 Notes

- Uses `digitalWrite()` only — no PWM or `tone()` needed
- The active buzzer produces **one fixed pitch** — the urgency comes from the beep pattern
- To stop the alarm, simply upload a blank sketch or set the pin LOW

