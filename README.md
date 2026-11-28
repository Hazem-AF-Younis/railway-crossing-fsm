# Railway crossing controller (Verilog)

A four-state Mealy machine that closes a crossing gate and runs the warning flasher as a train passes from either direction. Three track sensors (west, crossing, east) tell it where the train is. I first built this as a graduate course project and re-implemented it here.

![State diagram](docs/railway-state-diagram.png)

## Design notes

- **Why Mealy.** In `FAR`, the outputs depend on the sensors directly, so the gate starts closing in the same clock cycle the train is detected, one cycle sooner than a Moore machine.
- **Why `LEAVING` is its own state.** An occupied outer sensor means "close the gate" for an arriving train but "do nothing" for the tail of a departing one. The sensors look the same in both cases; only the state tells them apart.
- Asynchronous reset returns the machine to `FAR`.

## Files

| File | What it is |
|---|---|
| `railway_crossing.v` | The controller |
| `railway_crossing_tb.v` | Self-checking testbench: walks a train through every position from both directions, then resets mid-crossing, checking outputs and state at each step |
| `docs/` | State diagram and simulation waveform |

![Simulation of an eastbound train](docs/railway-waveform.png)

## Running it

Any Verilog simulator works, for example Icarus Verilog:

```
iverilog -o tb railway_crossing.v railway_crossing_tb.v && vvp tb
```

More projects: [hazem-af-younis.github.io/projects](https://hazem-af-younis.github.io/projects/)
