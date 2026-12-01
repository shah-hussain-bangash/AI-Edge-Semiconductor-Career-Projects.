# Verifying an INT8 dot-product reference design

**Shah Hussain Bangash · Dubai, UAE**  
**Scope:** Educational digital design and reproducible software verification.

### The engineering problem

A dot product is a building block in matrix multiplication and neural-network layers. I reduced the design to two signed INT8 products so I could reason precisely about signs, accumulator width and how to compare a hardware implementation with an independent mathematical expectation.

### My engineering contribution

I modeled the arithmetic in Python and included a Verilog implementation and a self-checking testbench. The design uses signed inputs and a 32-bit accumulator. For example, summing two products of `−128 × −128` gives **32,768**, which is outside the range of a signed 16-bit accumulator even though each product fits in 16 bits.

```mermaid
flowchart LR
  A["Two signed INT8 pairs"] --> B["Signed products"]
  B --> C["32-bit sum"]
  C --> D["Compare with expected output"]
```

### What was verified

| Check | Result |
| --- | --- |
| Worked example | `[2, −3] · [4, 5] = −7`. |
| [Python reference](software/mac_reference.py) | Re-ran the repository script on Python 3.12.14. All **6 edge vectors and 2,000 random vectors** passed in the original learning repository at revision `def771d`. |
| [Full-adder exercise](software/full_adder.py) | Checks all **8 combinations** of its three bit inputs. |
| [Verilog](rtl/int8_dot2.v) and [testbench](rtl/tb_int8_dot2.v) | Source reviewed. The testbench defines six vectors and checks busy and valid timing. RTL simulation was outside the verification completed for this write-up. |

Run the reference and full-adder checks from the repository root:

```bash
python3 projects/int8-dot-product-reference/software/mac_reference.py
python3 projects/int8-dot-product-reference/software/full_adder.py
```

### Next evidence to collect

From this case study’s directory, run the following commands with Icarus Verilog to simulate the testbench.

```bash
iverilog -g2012 -o /tmp/int8_dot2_tb rtl/int8_dot2.v rtl/tb_int8_dot2.v
vvp /tmp/int8_dot2_tb
```

Retain the simulator version and the waveform, then synthesize the design to measure timing and resource use. FPGA measurements and the full accelerator capstone remain open. This study records verified reference arithmetic and its accompanying RTL design.
