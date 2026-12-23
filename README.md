# Power Traffic Jam

Interactive companion simulation for Jim Santana AI's article on AI-driven power grid congestion management (Google DeepMind's CANOS-PST and CANOS-Switch, topology optimization, and phase-shifting transformers).

Play live in your browser: https://jimsantana1.github.io/power-traffic-jam/

## How it works
- Runs a real linear DC power-flow solver in the browser on a 10-substation regional grid.
- Tap substation switches (topology optimization) and adjust phase-shifting transformer valves (PSTs) to steer electricity around overloaded red corridors as evening demand climbs.
- Compare your grid cost against the costly old way (redispatch), or tap **Ask CANOS AI** to watch a fast solver evaluate 1,296 grid states in milliseconds.