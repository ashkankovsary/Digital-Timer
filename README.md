# Digital Timer

A 24-hour digital timer (`HH:MM:SS`) designed and simulated in **Proteus**, built from the ground up out of basic logic gates and JK flip-flops, with no ready-made counter ICs.

You can load any valid start time, reset the timer at any moment, and if the time you enter is out of range the design refuses to load it and lights an error LED. When the timer reaches `23:59:59` it wraps around to `00:00:00`.

![Top-level schematic](images/01-top-level.png)

## Features

- **24-hour counting** from `00:00:00` to `23:59:59`, driven by a 1 Hz clock
- **Asynchronous load (set)** of any valid time through BCD switches
- **Asynchronous reset** to `00:00:00`
- **Input validation**: an out-of-range time is never loaded. The red `ERROR` LED lights up, and six per-field LEDs (`D1`–`D6`) show which field is wrong
- **Automatic wrap-around** from `23:59:59` back to `00:00:00`
- **Built from scratch**: JK flip-flops, AND / OR / NOT gates and nothing else
- **Reused components**: wherever something needs counting or checking, an existing custom component is reused instead of building a new one (for example, the same `COUNTER10` is the units digit of seconds, minutes and hours)

## Demo

The set-time section: BCD input switches, the validity checker (`L1`), the load gate (`LR1`), the per-field error LEDs (`D1`–`D6`) and the displays that echo the entered value.

![Set and check section](images/02-set-and-check.png)

Loading an invalid time. The set switches hold `38:24:00`, which is not a valid time, and `LOAD` is switched on. The red `ERROR` LED lights up, the green `LOAD` LED stays off, `D6` and `D5` mark the hour field as invalid, and the timer on top keeps running instead of taking the invalid value.

![Loading an invalid time](images/03-load-error-demo.png)

## Inputs and indicators

| Name | Kind | Description |
|---|---|---|
| `clk` | Input, pulse generator (1 Hz) | Counting clock. Only the seconds-units counter is clocked by it directly |
| `reset` | Input, logic state | Asynchronous reset of all counters to `00:00:00` (active high) |
| `LOAD` | Input, logic toggle | Request to load the time that is set on the switches |
| `h11 h10`, `h03`–`h00` | Inputs, logic states | Hour tens (2 bits) and hour units (4 bits), BCD |
| `m12`–`m10`, `m03`–`m00` | Inputs, logic states | Minute tens (3 bits) and minute units (4 bits), BCD |
| `s12`–`s10`, `s03`–`s00` | Inputs, logic states | Second tens (3 bits) and second units (4 bits), BCD |
| Top 7-segment displays | Output | Current time: blue = hours, green = minutes, red = seconds |
| Bottom 7-segment displays | Output | The value currently set on the input switches |
| `LOAD` LED (green) | Output | On when a load is requested and the time is valid |
| `ERROR` LED (red) | Output | On when a load is requested and the time is invalid |
| `D6` `D5` `D4` `D3` `D2` `D1` | Output | Live per-field error: hour tens, hour units, minute tens, minute units, second tens, second units |

## How to use

1. Open `digital-timer.pdsprj` in Proteus and start the simulation.
2. Optionally set `reset` to 1 and back to 0 to bring the timer to `00:00:00`.
3. Set the wanted time on the BCD switches. The bottom displays show what you entered, and `D1`–`D6` light up for any field that is invalid.
4. Switch `LOAD` to 1.
   - Valid time: the green `LOAD` LED lights up and the timer takes the set value.
   - Invalid time: the red `ERROR` LED lights up and the timer is left untouched.
5. Switch `LOAD` back to 0. The timer continues counting from the loaded time.

## Design

### Block hierarchy

```
Top level
├── S1  SECOND  0–59 counter:  COUNTER10 (units) → COUNTER6 (tens)
├── S2  MINUTE  0–59 counter:  COUNTER10 (units) → COUNTER6 (tens)
├── S3  HOUR    0–23 counter:  COUNTER10 (units) → COUNTER2 (tens), plus 24 detection
├── L1  time validity checker
│   ├── CHECKFOUR    hour tens
│   ├── CHECKTHREE   hour units (depends on the hour tens)
│   │   └── CHECKONE
│   ├── CHECKTWO     minute tens, second tens
│   ├── CHECKONE     minute units, second units
│   └── AND_7        combines all checks into one "valid" signal
└── LR1 LED-ERROR    load gate with the ERROR and LOAD LEDs
```

### Counters

| Component | Flip-flops | Counts | Rolls over at | Detected by |
|---|---|---|---|---|
| `COUNTER10` | 4 | 0 to 9 | 10 (`1010`) | `q3 AND q1` |
| `COUNTER6` | 3 | 0 to 5 | 6 (`110`) | `q2 AND q1` |
| `COUNTER2` | 2 | 0 to 2 | 3 (`11`) | `q1 AND q0` |

The number in each name is the counter's upper limit, so `COUNTER2` counts up to 2.

All three are built the same way, only the number of flip-flops and the detected state differ.

### How it works

**Counting.** Every flip-flop is a JK flip-flop with `J = K = 1` (tied to VCC), so it toggles on every active clock edge. The flip-flops are falling-edge triggered and the `!Q` output of each one clocks the next one, which makes a ripple up-counter.

**Carry.** Each counter has an AND gate that detects its first invalid state (`10`, `6` or `3`). That same signal does two jobs: it resets the counter to 0 (`r`), and it is the `nclk` output. When the counter falls back to 0, the falling edge of `nclk` clocks the next digit. The chain is:

```
clk → seconds units → seconds tens → minutes units → minutes tens → hours units → hours tens
```

**24-hour wrap-around.** In the hour counter an AND gate looks at bit 1 of the tens digit (value 2) and bit 2 of the units digit (value 4). When both are 1 the time has reached `24`, and both digits are reset, so `23:59:59` is followed by `00:00:00`.

**Asynchronous reset.** `reset` goes into the `RESET` pin of every flip-flop through an `OR_3` gate, together with the wrap-around signal and the load-clear signal described below. It works independently of the clock.

**Asynchronous load.** For every flip-flop, with `s` being the matching set bit:

```
SET   = load AND s
RESET = (load AND NOT s) OR r OR reset
```

So while `load` is active each bit is forced to the wanted value, with no clock involved.

**Validation.** Before the `load` signal reaches the counters it goes through `LR1`:

```
LOAD  = i AND valid        (green LED, and the load signal for the counters)
ERROR = i AND NOT valid    (red LED)
```

`i` is the load toggle and `valid` is the output of `L1`. This way an invalid time can never reach the counters.

### Validity checker

`L1` contains six check blocks. Each one produces 1 when its field is valid, and `AND_7` combines them into the single `valid` signal (its seventh input is tied high). The `NOT` gates after the checks produce the per-field error signals for `D1`–`D6`.

| Field | Valid values | Block |
|---|---|---|
| Hour tens | 0 to 2 | `CHECKFOUR` |
| Hour units | 0 to 9 when the tens is 0 or 1, 0 to 3 when the tens is 2 | `CHECKTHREE` |
| Minute tens | 0 to 5 | `CHECKTWO` |
| Minute units | 0 to 9 | `CHECKONE` |
| Second tens | 0 to 5 | `CHECKTWO` |
| Second units | 0 to 9 | `CHECKONE` |

Together they accept exactly the times from `00:00:00` to `23:59:59`. Because the hour-units check depends on the hour tens, `D5` also lights up whenever the hour tens is 3.

### Module schematics

<details>
<summary>Counters</summary>

**0–59 counter (inside S1 and S2)**

![0-59 counter](images/04-counter-0-59.png)

**COUNTER10**

![COUNTER10](images/05-counter10.png)

**COUNTER6**

![COUNTER6](images/06-counter6.png)

**Hour counter (inside S3)**

![Hour counter](images/07-hour-counter.png)

**COUNTER2**

![COUNTER2](images/08-counter2.png)

</details>

<details>
<summary>Load gate and validity checker</summary>

**LR1 (LED-ERROR)**

![LR1](images/09-led-error.png)

**L1 (time validity checker)**

![L1](images/10-time-checker.png)

**CHECKONE**

![CHECKONE](images/11-check-one.png)

**CHECKTWO**

![CHECKTWO](images/12-check-two.png)

**CHECKTHREE**

![CHECKTHREE](images/13-check-three.png)

**CHECKFOUR**

![CHECKFOUR](images/14-check-four.png)

</details>

## Design notes

- **Ripple, not fully synchronous.** Only the seconds-units counter is clocked by `clk`. Every other stage is clocked by the carry of the one before it, so changes ripple through the chain.
- **Transient states.** Because a roll-over is detected and cleared asynchronously, each counter passes through its first invalid state (`10`, `6`, `3`, and `24` for the hours) for a very short time, a few gate delays, before it is reset. That brief state is also what produces the carry pulse. In the Proteus simulation it is so short that it never shows up on the displays. On real hardware it would be a short glitch on the outputs, and a fully synchronous counter design would avoid it.
- **Inputs are not debounced.** `LOAD` and `reset` are ideal logic switches in the simulation. A mechanical button on real hardware would need debouncing.

## Repository structure

```
digital-timer/
├── digital-timer.pdsprj   Proteus project
├── README.md
├── LICENSE
├── .gitignore
└── images/                Schematics and screenshots used in this README
```

## Requirements

- Proteus 8.17 (the project was saved with this release)

## License

This project is released under the [MIT License](LICENSE).
