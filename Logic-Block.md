Uranus FPGA uses configurable logic block. Each block contains **N** logic cells, **N** crossbar MUXes for internal interconnect, **K** inputs and **2*N** outputs. Configuration block for all block devices is also located here.

Each crossbar MUX can connect every logic cells output or some of inputs with one of logic cell inputs. We usually use 8 logic cell per one longic block and every fourth input goes to crossbar MUX.

Config block is a simple shift register, that receives config data from input interface and pop it to the next logic block. Configuration is completed when all config shift register chain if filled.

![Logic block](https://user-images.githubusercontent.com/30298202/189947854-47a2fbd2-fabd-44fa-bf5d-accf98579e6a.png)
Structure of Uranus FPGA logic block


