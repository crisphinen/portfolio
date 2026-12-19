---
title: "Research"
---

I work on circuit design and on the security of the systems those circuits run. Most of my time goes to analog and mixed-signal VLSI, digital VLSI, and programmable ASICs. More recently I have been working on hardware security, machine learning, and what happens when LLM agents are given control of real systems.

**Research interests:** Mixed-signal VLSI design · Digital VLSI design · Programmable ASIC design · Semiconductor devices · Hardware and IoT security · Network security · Machine learning · LLM agents for hardware design · LLM agent security

---

## Current Work

### Defending LLM Network Agents Against False Telemetry Diagnoses
{{< project-figure src="img/img-telemetry.png" alt="System architecture and threat model for telemetry corroboration" caption="Unauthenticated injection over syslog, SNMP, and a streaming datagram, with L1 provenance and L2 device-state checks before the agent." >}}
An LLM agent that reads live telemetry and reconfigures devices is only as reliable as the telemetry it reads. A false diagnosis sent over unauthenticated syslog, SNMP, or streaming telemetry steered a GPT-4o agent into a route hijack, a monitoring shutdown, or an access-list deletion in 100% of trials. Template sanitization did not help much: reformatted messages evaded our adapted AIOpsShield in 85–100% of trials. Provenance-Anchored Corroboration (PAC) is an LLM-free filter that checks each recognized fault claim against live device state before the agent sees it. It withheld every recognized false-fault advisory for the three attack objectives. Unlike withholding every advisory, it kept the true ones it could check, which raised repair of one silent fault from 25 to 59 of 60 trials. It still misses advisories that name no action. *(Under review)*
{{< /project-figure >}}

### Interpretable Open-Set IoT Intrusion Detection
{{< project-figure src="img/img-nids.png" alt="Overview of the CBM and NeSy-NIDS architectures" caption="A concept bottleneck with test-time intervention and a learned-threshold rule bank with a neural fallback, both scored for OOD by Mahalanobis distance." >}}
Two things go wrong with ML-based intrusion detection: you cannot tell why traffic was flagged, and attacks absent from training pass as known ones. The paper tests whether interpretable models solve both. It compares Concept Bottleneck Models, which classify through human-defined concepts, with NeSy-NIDS, which learns thresholds for expert-written rules alongside a neural network, on CTU-IoT-23, CIC-IoT-2023 and TON_IoT. The jointly trained and hybrid CBMs and NeSy-NIDS match a neural network on known traffic, but their concepts and rules do not account for their class decisions. Only the sequentially trained CBM decides from its concepts, and its vocabulary caps its accuracy. On CTU-IoT-23, NeSy-NIDS reaches an OOD AUROC of 0.904, against 0.874 for the neural network, and the gain holds across five training samples and six held-out hosts. On CIC-IoT-2023, every concept and rule model detects fewer unknown attacks than the neural network. No neural model keeps its accuracy on a capture period it has not seen. Interpretable detectors need fidelity diagnostics, evaluation at the deployed threshold and capture-disjoint tests. *(Under review)* [Code](https://github.com/crisphinen/interpretable-nids)
{{< /project-figure >}}

---

## Past Projects

### 16-Term Signed MAC Accelerator on a Basys 3 FPGA
{{< project-figure src="img/img-mac-arch.png" alt="MAC architecture with weight and activation memories, four multipliers, product registers, an adder tree and an accumulator" caption="Reference MAC architecture: four signed multipliers, registered products, an adder tree, and a feedback accumulator." >}}
*(ECE 528 course project)*  
Multiply-accumulate is the basic operation of neural network inference hardware. This accelerator computes a 16-term dot product of signed 8-bit weights and activations sent from a host PC. The values arrive over UART as a 32-byte frame and are stored in two writable memories, one for weights and one for activations. The datapath multiplies four pairs in parallel, registers the products, sums them in an adder tree, and adds the sum to a 32-bit accumulator. Four such groups complete one dot product, and the result returns to the host as four bytes.
{{< /project-figure >}}

{{< project-figure src="img/img-mac.jpg" alt="Block diagram of the final implementation and two photos of the Basys 3 board showing the result" caption="Final implementation from the host to the accumulator, and the Basys 3 display showing both halves of the result 0xFFFFD515 (−10,987)." >}}
The first version used separate UART receive and transmit blocks. The final version uses the Vivado AXI UART Lite core instead. A custom AXI4-Lite bridge polls its status register, reads incoming bytes, and queues the result bytes. The design is written in Verilog and targets the Artix-7 on a Digilent Basys 3 board.

It was verified at three levels: the MAC datapath alone in simulation, the full UART path in simulation, and the physical board against a Python reference. All three board tests matched, including one with the extreme values −128 and 127, and new data loaded each time without a reset. The routed design **meets timing at 100 MHz** with +4.411 ns of setup slack and zero DRC violations. It uses 263 LUTs, 247 registers and six DSP slices, with an estimated on-chip power of 0.08 W.
{{< /project-figure >}}

### Sneak Path Mitigation in a Crossbar-Based AI Accelerator
{{< project-figure src="img/img-crossbar.png" alt="Passive 3x3 crossbar schematic in Cadence Virtuoso with a resistor at each intersection" caption="Before: passive 3×3 crossbar in Cadence Virtuoso, with a resistor at each intersection and nothing to block sneak currents." >}}
*(ECE 510 course project)*  
Memristor crossbars multiply a vector by a matrix in one analog step. Each cell's conductance stores a weight, and the cell currents add up along each column. In a passive array, current also leaks through unselected cells, which corrupts the reading. I simulated this in a 3×3 array, with resistors standing in for the memristors. The target cell should give 1 µA, but the column read 35.3 µA, an error of **3,430%**. Most of the excess takes one route through three neighbouring cells: R12, R22, then R21. Together they offer 30 kΩ, while the target cell R11 is 1 MΩ, so the unwanted path carries far more current than the cell being read.
{{< /project-figure >}}

{{< project-figure src="img/img-crossbar-1d1r.png" alt="1D1R crossbar schematic in Cadence Virtuoso with a diode in series with each resistor" caption="After: 1D1R diode-modified crossbar, with a diode in series with every resistor. The circled nodes are the ones plotted below." >}}
I placed a diode in series with each resistor, which makes a one-diode-one-resistor (1D1R) cell. The selected cell still conducts, but a sneak current would have to cross a diode backwards, so it is blocked. The diode's saturation current sets the trade-off. If it is too low, the forward voltage drop cuts the signal. If it is too high, reverse leakage brings the sneak current back. I compared 10⁻¹⁴, 10⁻⁸ and 10⁻⁶ A and chose 10⁻⁸ A, a Schottky-like value that keeps both effects small.

The usual alternative puts a transistor in every cell (1T1R). That isolates cells more completely, but a transistor takes more area and more processing steps than a two-terminal diode. The 1D1R cell trades some accuracy for a smaller, simpler array.
{{< /project-figure >}}

{{< project-figure src="img/img-crossbar-result.png" alt="Spectre transient simulation of the 1D1R crossbar showing a steady column current of about 0.93 microamps" caption="Spectre transient simulation of the 1D1R crossbar. The column output (magenta) settles at about 0.93 µA, and the unselected cell (green) carries almost no current." >}}
With the diodes in place, the column reads about 0.93 µA, which brings the error from 3,430% to **under 10%**. The target cell itself (red, opposite sign) carries about 0.88 µA, so its diode drops roughly 0.12 V of the 1 V input. That drop explains most of the remaining gap.

An error of this size can be acceptable for networks with weights of 4 bits or fewer, while higher precision would need calibration. Reverse leakage adds up as the array grows, so I estimate that these diode settings suit arrays up to roughly 50×50 to 100×100.
{{< /project-figure >}}

### Full-Custom CMOS XOR Gate Layout and Verification
{{< project-figure src="img/img-xor.png" alt="Full custom CMOS layout in Cadence Virtuoso" caption="Full custom CMOS layout in Cadence Virtuoso, 45nm GPDK45. Zero DRC/LVS violations." >}}
A 2-input CMOS XOR gate taken from schematic to physical layout in a 45nm process (GPDK45), built on a complementary pass-transistor topology. Clean on both DRC and LVS.
{{< /project-figure >}}

### Wireless Localization on Constrained Hardware
{{< project-figure src="img/img-localization.png" alt="Wireless localization system architecture" caption="WAP-based fingerprinting pipeline with radio map, classifier, and multi-device message broker." >}}
*(BTech Thesis)*  
A localization framework for IoT nodes that locate themselves rather than relying on a server, reaching **99% accuracy** with a 3 second average response time. Published at IEEE CONECCT 2024.
{{< /project-figure >}}
