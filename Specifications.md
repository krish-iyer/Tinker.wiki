## Specification Table

<table width="850">
  <thead>
    <tr>
      <th>Function</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> Byte Format </td>
      <td> Little Endian </td>
    </tr>
    <tr>
      <td> Internal Register Size </td>
      <td> 64 Bit</td>
    </tr>
    <tr>
      <td> General Purpose Registers </td>
      <td> 32 : R0 - R31</td>
    </tr>
    <tr>
      <td> Stack Pointer </td>
      <td> R31 </td>
    </tr>
    <tr>
      <td> State Flags </td>
      <td> Not implemented  </td>
    </tr>
    <tr>
      <td> Instruction Length </td>
      <td> 4 Byte </td>
    </tr>
    <tr>
      <td> Integer Arithmetic </td>
      <td> 64 bit signed format </td>
    </tr>
    <tr>
      <td> Floating Point Arithmetic </td>
      <td> Double Precision <br> 
        <blockquote> <strong>Note</strong> : Does not support single-precision floating point arithmetic </blockquote>
      </td>
    </tr>
    <tr>
      <td> Double Precision Standard </td>
      <td> IEEE 754-2000 </td>
    </tr>
  </tbody>
</table>

## Instruction Format

```
  +----------++----------++----------++----------++----------+
  | OP. Code ||    rs    ||    r1    ||    r2    ||     L    | 
  +----------++----------++----------++----------++----------+
  0          4           9           14          19          31    
  +------------------------ 4 Byte --------------------------+
```

## Devices 

<table width="800">
  <thead>
    <tr>
      <th>Function</th>
      <th>Clock Cycles</th>
      <th>Input (64 bit)</th>
      <th>Output (64 bit)</th>
      <th colspan=2>Control Signal (2 bit)</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Adder</td>
      <td align="center">1</td>
      <td align="center">2</td>
      <td align="center">1</td>
      <td colspan=2, align="center">N/A</td>
      <td>Adds two signed values</td>
    </tr>
    <tr>
      <td rowspan=2>Shifter</td>
      <td rowspan=2, align="center">1</td>
      <td rowspan=2, align="center">2</td>
      <td rowspan=2, align="center">1</td>
      <td>0x00</td> 
      <td>right shift</td>        
      <td rowspan=2,>Sifts value at first port by value of the second port</td>
    </tr>
    <tr>
      <td>0x01</td>
      <td>left shift</td>
    </tr>
    <tr>
      <td rowspan=4>Logic</td>
      <td rowspan=4, align="center">1</td>
      <td rowspan=4, align="center">2</td>
      <td rowspan=4, align="center">1</td>
      <td>0x00</td>
      <td>NOT</td>        
      <td rowspan=4,>Bitwise operation</td>
    </tr>
    <tr>
      <td>0x01</td>
      <td>AND</td>
    </tr>
    <tr>
      <td>0x10</td>
      <td>OR</td>
    </tr>
    <tr>
      <td>0x11</td>
      <td>XOR</td>
    </tr>
    <tr>
      <td>Multiplier</td>
      <td align="center">3</td>
      <td align="center">2</td>
      <td align="center">1</td>
      <td colspan=2, align="center">N/A</td>
      <td>Multiplies two signed values</td>
    </tr>
    <tr>
      <td>Divider</td>
      <td align="center">8</td>
      <td align="center">2</td>
      <td align="center">1</td>
      <td colspan=2, align="center">N/A</td>
      <td>Divides two signed values</td>
    </tr>
    <tr>
      <td>Comparator</td>
      <td align="center">1</td>
      <td align="center">2</td>
      <td align="center">1</td>
      <td colspan=2, align="center">N/A</td>
      <td>Compare two signed values, 0 if they are equal else 1</td>
    </tr>
    <tr>
      <td>Two's Compliment</td>
      <td align="center">1</td>
      <td align="center">1</td>
      <td align="center">1</td>
      <td colspan=2, align="center">N/A</td>
      <td>Two's compliment</td>
    </tr>
    <tr>
      <td>Multi-ported Register File</td>
      <td align="center">1</td>
      <td align="center">4</td>
      <td align="center">4</td>
      <td colspan=2, align="center">Extend register file</td>
      <td><blockquote> <strong>Note</strong> : Supports 4 Concurrent Reads and 2 concurrent Write. Error on same address specified in the same operation. </blockquote></td>
    </tr>
    <tr>
      <td>Multiplexer</td>
      <td align="center">0.5</td>
      <td align="center">4</td>
      <td align="center">1</td>
      <td colspan=2, align="center"> 2 bit</td>
      <td>Routes input depending on the control signal</td>
    </tr>
    <tr>
      <td>Demultiplexer</td>
      <td align="center">0.5</td>
      <td align="center">1</td>
      <td align="center">4</td>
      <td colspan=2, align="center"> 2 bit</td>
      <td>Routes input depending on the control signal</td>
    </tr>
    <tr>
      <td>Register</td>
      <td align="center">0.5</td>
      <td align="center">1</td>
      <td align="center">1</td>
      <td colspan=2, align="center">N/A</td>
      <td>Holds a value outside register file</td>
    </tr>
    <tr>
      <td>Control Array (mxn)</td>
      <td align="center">1</td>
      <td align="center">n, m bit</td>
      <td align="center">1, m bit</td>
      <td colspan=2, align="center">N/A</td>
      <td>FIFO, pop at every clock. Used to control the flow.</td>
    </tr>
    <tr>
      <td>Add4</td>
      <td align="center">1, 32 bit</td>
      <td align="center">1, 32 bit</td>
      <td align="center">1</td>
      <td colspan=2, align="center">N/A</td>
      <td>Adds 4 to the unsigned value in first operand and produces output. For PC (program counter)</td>
    </tr>
    <tr>
      <td rowspan=4>Register File</td>
      <td rowspan=4, align="center">1</td>
      <td rowspan=4, align="center">2</td>
      <td rowspan=4, align="center">2</td>
      <td>0x00</td>
      <td>NOP</td>        
      <td rowspan=4,>Stores 32 register and operate in accordance with control signal <br>
      <blockquote> <strong>Note</strong> : Supports 2 Concurrent Reads and 1 Write. Error on same address in RR.  </blockquote>
      <ul>
        <li>NOP : The register file is idle</li>
        <li>R- : Deference address in the first operand and give to first output</li>
        <li>RR : Deference both first and second operand and give to first and second output</li>
        <li>W : Store the value on the first operand into the address specified by second operand</li>
      </ul> 
      </td>
    </tr>
    <tr>
      <td>0x01</td>
      <td>R-</td>
    </tr>
    <tr>
      <td>0x10</td>
      <td>RR</td>
    </tr>
    <tr>
      <td>0x11</td>
      <td>W</td>
    </tr>
  </tbody>
</table>

> ## **Notes**
 - The interpretation of the value depends on the instruction that manipulates it. For example, a value R0 can hold a 64-bit signed integer, a 64-bit unsigned integer, a 64-bit Boolean array, a 64-bit double-precision number, or any other interpretation.
 - For hazards, detect in ID and schedule it accordingly


## Control Register

```
  +----------++----------++----------++----------++----------++----------++----------++----------++----------++----------++----------++----------++----------++----------+                    
  | Reg      ||ctrl_out_1||ctrl_out_1||ctrl_out_4||ctrl_out_2||ctrl_out_1||ctrl_out_1||ctrl_out_3||ctrl_out_3||ctrl_out_3||ctrl_out_1||ctrl_out_1||ctrl_out_1||ctrl_out_1|                     
  +----------++----------++----------++----------++----------++----------++----------++----------++----------++----------++----------++----------++----------++----------+                    
  |Dev. Ctrl.||reg_f R   ||reg_f R   ||reg_f W   ||Data. W_EN|| ALU[0]   || ALU[1]   || MUX[0]   || Extend.  || MUX[1]   || ALU[2]   || ALU[3]   || ALU[4]   || ALU[5]   |                     
  +----------++----------++----------++----------++----------++----------++----------++----------++----------++----------++----------++----------++----------++----------+                    
             0           1           2           3           4           5           6           7           8           9           10          11          12   
             +---------------------------------------------------------------------- 13 Bits ----------------------------------------------------------------------------+
```

The ALU control bits:
```
Dec   Instr.   Bin.
0     add:     00_0000
1     sub:     00_0001
2     mul:     00_0010
3     div:     00_0011
4     not:     00_0100
5     and:     00_0101
6     or:      00_0110
7     xor:     00_0111
8     shiftr:  00_1000
9     shiftl:  00_1001
Pass ALU input-1: 11 1111
```

The 4x1 mux control bits:
```
BIN.  MUX SEL.
00:   extend
01:   data_mem_out
10:   ALU output 
```