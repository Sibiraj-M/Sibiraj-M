# Sibiraj M

**RTL Design & Verification** · M.E. VLSI Design · Government College of Technology, Coimbatore

I design digital circuits in Verilog and write SystemVerilog testbenches to check how they behave. My current interests are protocol verification, RTL design and FPGA development.

[LinkedIn](https://www.linkedin.com/in/sibirajmuhunthan/) · [Project portfolio](https://github.com/Sibiraj-M/Protocol/blob/main/PORTFOLIO.md)

## Selected projects

| Project | What I built | Explore |
| --- | --- | --- |
| [SystemVerilog verification](https://github.com/Sibiraj-M/SystemVerilog-Verification) | A class-based half-adder testbench with randomized inputs, mailboxes, a monitor and a scoreboard. | [Scoreboard](https://github.com/Sibiraj-M/SystemVerilog-Verification/blob/main/01.Half_Adder/07.Scoreboard.sv) · [Test results](https://github.com/Sibiraj-M/SystemVerilog-Verification/blob/main/01.Half_Adder/11.Output) |
| [AMBA APB](https://github.com/Sibiraj-M/Protocol/tree/main/01.APB) | A 32-bit master and slave with read and write tasks to exercise bus transfers. | [Testbench](https://github.com/Sibiraj-M/Protocol/blob/main/01.APB/04.Testbench.v) · [Waveform](https://github.com/Sibiraj-M/Protocol/blob/main/01.APB/OUTPUT_WAVEFORM.png) |
| [UART loopback](https://github.com/Sibiraj-M/Protocol/tree/main/02.UART) | A transmitter and receiver connected over an internal serial line. The testbench sends `0x41` and `0x55`. | [RTL](https://github.com/Sibiraj-M/Protocol/blob/main/02.UART/UART_top.v) · [Testbench](https://github.com/Sibiraj-M/Protocol/blob/main/02.UART/UART_tb.v) |
| [I²C](https://github.com/Sibiraj-M/Protocol/tree/main/03.I2c) | A master and slave with a testbench that checks acknowledgements during five write/read cycles. | [Testbench](https://github.com/Sibiraj-M/Protocol/blob/main/03.I2c/04.tb.sv) · [Simulation log](https://github.com/Sibiraj-M/Protocol/blob/main/03.I2c/output.txt) |

## A closer look at verification

Did five passing checks exercise every half-adder input? In the [recorded run](https://github.com/Sibiraj-M/SystemVerilog-Verification/blob/main/01.Half_Adder/11.Output), the input pairs were `01`, `01`, `10`, `00` and `11`. All four binary combinations appeared, with `01` repeated. The scoreboard checked both sum and carry each time. A different random seed could leave a case untested.

## More code

- [Verilog RTL](https://github.com/Sibiraj-M/VERILOG) — compare two implementations of a four-bit ripple-carry adder using the same testbench.
- [SystemVerilog](https://github.com/Sibiraj-M/SystemVerilog) — explore arrays, object copying, inheritance and virtual methods.
- [HDLBits](https://github.com/Sibiraj-M/HDL_BITS) — browse my solutions for combinational logic, sequential circuits and arithmetic.
