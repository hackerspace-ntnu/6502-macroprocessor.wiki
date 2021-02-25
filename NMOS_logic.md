*Assumes familiarity with logic gates*

The 6502 consists of about 4500 n-channel MOSFET transistors.
These transistors are connected in various ways to implement digital combinational logic gates. This article explains NMOS transistors from a digital perspective. However, transistors are analog devices, and their exact behavior depends on many factors which will not discussed here. Understanding the analog behavior of transistors is not necessary for understanding the function of transistors in digital circuits, but there are many good sources explaining it on the Internet.

# Analog operation

NMOS transistors have three terminals: source (S), drain (D) and gate (G).
The current flowing through the source and drain is determined by the the voltages at the terminals.
Ideally, no current flows into or out of the gate.
The voltage from gate to source is denoted *Vgs*. *Vds* is the drain-to-source voltage.
Each transistor has a threshold voltage property *Vth*.
The current characteristics of the NMOS transistor can be divided into 3 regions (or modes of operation):

- Cut-off/inactive region, when *Vgs < Vth*
  - No current flows
- Linear/triode region, when *Vgs > Vth* and *Vds < Vgs - Vth*
  - The current is determined by *Vgs* and *Vds*
  - For a constant *Vgs*, the current is almost proportional to *Vds*, approximating Ohm's law
- Saturation/active region, when *Vgs > Vth* and *Vds > Vgs - Vth*
  - The current is mostly determined by *Vgs*
  - For a constant *Vgs*, the current is mostly constant

![Curve showing the relationship between Vds, Vgs and the current](img/nmos_ivds_curve.svg)

In addition, all NMOS transistors have an intrinsic "body" diode.
Current flows from source to drain through this diode in the unusual case of *Vds < 0*.

# Digital operation

In digital circuits, there exists only two voltage levels: LOW (Vss/GND ground) and HIGH (Vdd).
All wires in the circuit have capacitance, and a piece of wire is charged up to a HIGH voltage level (pulled up) by current flowing into the wire (propagating) from another HIGH-level wire.
A wire is discharged down to LOW (pulled down) when current flows out of the wire to another LOW-level wire.
If a piece of wire is only connected to other wires at the same voltage level, it will keep the same voltage level.

Typically all the NMOS transistors in the circuit will have a threshold voltage *LOW < Vth < HIGH*.
This means that the NMOS transistors will only operate in the cut-off and saturation modes.
Transistors which are part of logic gates typically have their source connected directly to LOW.
In such a configuration, a HIGH level on the gate results in the transistor operating in saturation mode (as *HIGH>Vth*), essentially connecting the source and drain wires, pulling the drain down to LOW.
