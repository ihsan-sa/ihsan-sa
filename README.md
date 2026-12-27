## Hi, I'm Ihsan

I'm an EE at UWaterloo building agent systems for hardware engineering, with a background in hardware design, signal integrity, and power electronics.

I built [The Hive](https://hivelab.ca) ([open source](https://github.com/ihsan-sa/hive)), a self-improving agent system where agents spawn one another and collaborate in a shared sandbox. Agent behaviour is set by model judgement of the architecture rather than hard rules. The agents build their own deterministic tools and share a single knowledge base.

So far, The Hive has built:
- 60+ PCBs, with two manufactured, tested, and brought up by the agents
- two chip designs, including a charge-pump PLL on a Tiny Tapeout shuttle
- firmware for its boards
- its own software, with 480+ releases
- small interpretability studies on GPT-2 and Pythia-70m, with predictions written down first
- research loops which only keep a change if it clearly wins

Where it's going is prompt to hardware product. Right now it's just me with claude subscriptions and a server at home.

Before The Hive there was [autobox](https://github.com/ihsan-sa/autobox), where agents merged over 3,400 PRs across 26 repos in 8 weeks.

My co-ops have all been hardware. At Arista I worked on signal integrity on 224G links and power for co-packaged optics. At Fab2 I worked on a 200 W GaN inverter for RF plasma. At aiRadar I worked on power electronics.

I'm looking for a January to April 2027 co-op. You can reach me at hi@ihsan.cc

### Where to start

- [hive](https://github.com/ihsan-sa/hive) · the Hive: a team of Claude Code agents on your own machine
- [pcb-flow](https://github.com/Hive-RSI-Lab/hive-pcb-flow) · written circuit brief to an order-ready JLCPCB package; [hwde-boards](https://github.com/ihsan-sa/hwde-boards) has the boards it made
- [chip-flow](https://github.com/Hive-RSI-Lab/hive-chip-flow) · Claude Code skills for chip design with open tools; [ece298a-pll](https://github.com/ihsan-sa/ece298a-pll) is the PLL
- [interp](https://github.com/Hive-RSI-Lab/interp) · small interpretability experiments on GPT-2 and Pythia, with predictions written first
- [hive-autoresearch](https://github.com/Hive-RSI-Lab/hive-autoresearch) · research loops that keep a change only if it clearly wins
- [hifi-lite](https://github.com/Hive-RSI-Lab/hifi-lite) · a streaming amplifier the agents designed, with the full design record
- [lesson-builder](https://github.com/ihsan-sa/lesson-builder) · course notes and slides into lessons with an AI tutor inside
- [Ionic-Thruster-and-HVPC](https://github.com/ihsan-sa/Ionic-Thruster-and-HVPC) · 50 kV converter and EHD thruster, behind my research paper
