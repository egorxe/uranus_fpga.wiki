Uranus FPGA uses configurable logic block. Each block contains **N** logic cells, **N** crossbar MUXes for internal interconnect, **K** inputs and **2*N** outputs. Configuration block for all block devices is also located here.

Each crossbar MUX can connect every logic cells output or some of inputs with one of logic cell inputs. We usually use 8 logic cell per one longic block and every fourth input goes to crossbar MUX.


![Logic block](https://user-images.githubusercontent.com/30298202/189929037-f5843d37-cbcb-4725-999e-f9d244f44c84.png)
Structure of Uranus FPGA logic block

