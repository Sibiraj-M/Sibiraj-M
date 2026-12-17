# Sibiraj M

**RTL design and verification** · M.E. VLSI Design at Government College of Technology, Coimbatore

I write RTL in Verilog and build self-checking testbenches in SystemVerilog. I’m interested in entry-level design verification, RTL and FPGA roles.

[LinkedIn](https://www.linkedin.com/in/sibirajmuhunthan/) · [Project portfolio](https://github.com/Sibiraj-M/Protocol/blob/main/PORTFOLIO.md)

## Featured projects

| Project | What the test checks | Passing simulation |
| --- | --- | --- |
| [I²C master and slave](https://github.com/Sibiraj-M/Protocol/tree/main/03.I2c) | Address ACKs, error flags, stored bytes and readback data | [5 write/read pairs](https://github.com/Sibiraj-M/Protocol/blob/main/03.I2c/result.txt) |
| [AMBA APB](https://github.com/Sibiraj-M/Protocol/tree/main/01.APB) | 32-bit data read back from six addresses | [6 comparisons](https://github.com/Sibiraj-M/Protocol/blob/main/01.APB/05.Output) |
| [UART loopback](https://github.com/Sibiraj-M/Protocol/tree/main/02.UART) | Received bytes compared with transmitted bytes | [0x41 and 0x55](https://github.com/Sibiraj-M/Protocol/blob/main/02.UART/result.txt) |
| [SystemVerilog verification](https://github.com/Sibiraj-M/SystemVerilog-Verification) | A class-based half-adder scoreboard and a separate exhaustive full-adder test | [5 random checks](https://github.com/Sibiraj-M/SystemVerilog-Verification/blob/main/01.Half_Adder/07.Scoreboard.sv) · [8 full-adder cases](https://github.com/Sibiraj-M/SystemVerilog-Verification/blob/main/02.Full_adder/06.Exhaustive_tb.sv) |
| [Four-bit ripple-carry adder](https://github.com/Sibiraj-M/VERILOG) | Explicit wiring and a generate loop compared separately against arithmetic addition | [512 inputs per implementation](https://github.com/Sibiraj-M/VERILOG/blob/main/4.combinational%20circuits_2/052.Ripple%20Carry%20Adder%20tb.v) |

## Debugging an I²C acknowledgement

The slave stored the expected byte, yet the master reported a missing acknowledgement. The slave had released SDA before the master sampled it. A [hold state](https://github.com/Sibiraj-M/Protocol/blob/main/03.I2c/03.i2c_slave.sv) now keeps SDA low through the ninth clock high period. The [testbench](https://github.com/Sibiraj-M/Protocol/blob/main/03.I2c/04.tb.sv) fails if either the ACK flag or the data is wrong.

To reproduce the simulations, run `bash run.sh` from the root of [Protocol](https://github.com/Sibiraj-M/Protocol) or [SystemVerilog-Verification](https://github.com/Sibiraj-M/SystemVerilog-Verification). Tested with Verilator 5.054, Make and a C++ compiler.

## Language exercises

[SystemVerilog classes and arrays](https://github.com/Sibiraj-M/SystemVerilog) · [HDLBits solutions](https://github.com/Sibiraj-M/HDL_BITS)
