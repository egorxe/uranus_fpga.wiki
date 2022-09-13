Uranus FPGA logic 6-input cell contains fracturable LUT4 and one D-flip flop. First logic cell output (**output0**) can be synchronous or asynchronous (selecting by MX2). Scecond output is used for LUT3 low asynchronous output  in fracturable LUT operation mode of logic cell. It is worth noting, that in fracturable mode each LUT3 has independent inputs.

![LUT](https://user-images.githubusercontent.com/30298202/189946292-62588ac3-550f-47e7-b80b-a3922c8b5858.png)
Uranud FPGA logic cell structure

Logic cell config register maping:

|17|16|15:8|7:0|
|--|--|----|---|
|frac(1-enabled)|MX2(0-async)|LUT low|LUT high|

