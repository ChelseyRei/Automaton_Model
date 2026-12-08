<div align="center">

<img src="static/pup-logo.png" alt="Polytechnic University of the Philippines seal" width="150" height="150">

**Polytechnic University of the Philippines**
College of Computer and Information Sciences

# Automated Water-Supply and Safety Handling System for Washing Machines Using a Moore Machine

Automata and Language Theory: Interactive Simulator

</div>

---

## About the model

This project formalizes the control layer of a fully automatic, single-tub, top-loading washing machine as a **Moore machine**, `M = (Q, Σ, Δ, δ, λ, q₀)`. In a Moore machine the outputs depend only on the current state, so what the machine does at any moment is fully predictable. Every state has at most one next state for each input, and an input with no defined transition is ignored (`δ(q, a) = q`).

The model has **13 states**, **10 inputs** and **5 output devices**, and it focuses on water supply and user safety:

- **Standard cycle:** Idle, Fill, Wash, Wash-Drain, Rinse, Rinse-Drain, Spin, Done. Each stage hands off to the next only when its own signal arrives, so no stage can be skipped.
- **Water-loss protocol:** if `no_water` arrives during Fill or Rinse, the machine holds in a Wait state with the alarm on and the inlet open. `water_back` resumes the cycle. `wait_timeout` moves it to an Overtime state where all outputs are off, and `start` returns to the matching Wait state.
- **Lid safety:** the lid matters only during Spin. `lid_open` pauses the motor and `lid_close` resumes the spin.
- **Emergency stop:** `stop` returns the machine to Idle from every state except Idle.

| State | Name | Output λ(q) | JFLAP |
|---|---|---|---|
| q0 | Idle | Ø | O |
| q1 | Fill | {inlet} | I |
| q2 | Wash | {motor} | M |
| q3 | Wash-Drain | {drain} | D |
| q4 | Rinse | {inlet, motor} | I-M |
| q5 | Rinse-Drain | {drain} | D |
| q6 | Spin | {drain, motor} | D-M |
| q7 | Done | {beep} | B |
| q8 | Paused | Ø | F |
| q9 | Wait-Fill | {inlet, alarm} | I-A |
| q10 | Wait-Rinse | {inlet, alarm} | A-I-M-O |
| q11 | Overtime-Fill | Ø | O |
| q12 | Overtime-Rinse | Ø | O |

#

| Input | JFLAP | Input | JFLAP |
|---|---|---|---|
| `start` | `s` | `wait_timeout` | `t` |
| `water_full` | `w` | `lid_open` | `o` |
| `timer_done` | `d` | `lid_close` | `c` |
| `drained` | `g` | `stop` | `x` |
| `no_water` | `n` | `water_back` | `f` |

## The web simulator

`app.py` is a small Flask app. The Python backend holds the formal definition of the machine and evaluates input strings. The browser shows an animated washing machine that reacts to the current state, plus a JFLAP-style state diagram with the active state and the traversed transition highlighted.

- Enter signals by typing them (paper names such as `start, water_full`, JFLAP letters such as `s, w`, or compact strings such as `swd`) or by clicking the symbol buttons.
- **Step** advances one transition at a time. **Instant output** evaluates the whole string at once. **Reset** returns to q0 (Idle).
- The preset test cases cover the normal full cycle, water loss and recovery, water timeout and restart, the lid safety pause, the emergency stop and an invalid transition.
- A run **succeeds** (green) when every transition is defined and it ends in q7 Done, or in q0 Idle after a stop. Otherwise it **fails** (red).
- The **JFLAP strict** checkbox switches how undefined inputs are handled. Unchecked, they are ignored and the machine holds its state (the paper's behavior). Checked, the string is rejected at the first undefined input, as JFLAP does.
- Light and dark mode can be switched from the cover page and from the header. Clicking the header returns to the cover page.

## How to run

**Requirements:** Python 3.9 or newer and Flask.

1. Open a terminal in the project folder (the one containing `app.py`).
2. Install Flask:
   ```
   pip install flask
   ```
3. Start the app:
   ```
   python app.py
   ```
4. Open **http://127.0.0.1:5000** in your browser and click the drum to launch the simulator.
5. Press `Ctrl + C` in the terminal to stop the server.

**Project structure**

```
Automaton_Model/
├── app.py                 # Flask server, Moore machine logic and web interface
├── static/
│   └── pup-logo.png       # PUP seal shown in this README and in the app
└── README.md
```

**Troubleshooting**

- *The logo does not appear:* make sure `pup-logo.png` is inside the `static` folder, then hard-refresh the page with `Ctrl + F5`.
- *Port 5000 is already in use:* change `port=5000` on the last line of `app.py` to another number, such as `5001`.
- *Changes do not show up:* stop the server, run `python app.py` again and hard-refresh the page.

## Presented by

- Cabutotan, Geneva Mae S.
- Mirasol, Melbern M.
- Navarro, Divino L.
- Silva, Chelsey Claire V.