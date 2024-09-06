For this section, the mnemonics and abstractions used will be those implemented in _Fox Assembly_. However, a different implementation of an assembly language for this architecture could handle things differently. Such alternative implementations, again, would be welcomed. Additionally, all opcodes or operands being 64 bits in-size leaves room for extensions and modifications to the architecture, and thus the number of instructions will not change in the future, to encourage such endeavours.

As to how opcodes, operands, and data are stored in the binary format used by _Fox_, everything is, again, of a size matching the 64 bit word-size of the architecture overall. Each opcode, operand, or other datum are stored in a space of 64 bits each. Operands simply follow the opcode in the next arbitrary number of 64 bit slots, for the amount required for that opcode. For example, the instruction _a+_, which requires no operands, would only take up one 64 bit slot. However, the instruction _mv mdr acc_ would use three 64 bit slots, one for _mv_, the next for _mdr_, and the next for _acc_.

Instructions:-

<table>
 <tr>
  <th>Opcode</th>
  <th>Mnemonic</th>
  <th>Operands</th>
  <th>Description</th>
 </tr>
 <tr>
  <td>0</td>
  <td>pl</td>
  <td><i>value register</i></td>
  <td>Place a raw <i>value</i> into <i>register</i>
 </tr>
 <tr>
  <td>1</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>2</td>
  <td>st</td>
  <td></td>
  <td>Store <i>MDR</i> at <i>MAR</i> in the selected <i>MCH</i></td>
 </tr>
 <tr>
  <td>3</td>
  <td>ld</td>
  <td></td>
  <td>Load into <i>MDR</i> the data at <i>MAR</i> in the selected <i>MCH</i></td>
 </tr>
 <tr>
  <td>4</td>
  <td>jm</td>
  <td><i>address</i></td>
  <td>Set <i>CEA</i> to <i>address</i></td>
 </tr>
 <tr>
  <td>5</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>6</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>7</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>8</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>9</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>10</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>11</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>12</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>13</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>14</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>15</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>16</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>17</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>18</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>19</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>20</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>21</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>22</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>23</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>24</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>25</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>26</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
 <tr>
  <td>27</td>
  <td>mv</td>
  <td><i>register1 register2</i></td>
  <td>Move the contents of <i>register1</i> into <i>register2</i></td>
 </tr>
</table>