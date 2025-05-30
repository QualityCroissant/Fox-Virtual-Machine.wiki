For this section, the mnemonics and abstractions used will be those implemented in _Fox Assembly_. However, a different implementation of an assembly language for this architecture could handle things differently. Such alternative implementations, again, would be welcomed. Additionally, all opcodes or operands being 64 bits in-size leaves room for extensions and modifications to the architecture, and thus the number of instructions will not change in the future, to encourage such endeavours.

As to how opcodes, operands, and data are stored in the binary format used by _Fox_, everything is, again, of a size matching the 64 bit word-size of the architecture overall. Each opcode, operand, or other datum are stored in a space of 64 bits each. Operands simply follow the opcode in the next arbitrary number of 64 bit slots, for the amount required for that opcode. For example, the instruction _a+_, which requires no operands, would only take up one 64 bit slot. However, the instruction _mv mdr acc_ would use three 64 bit slots, one for _mv_, the next for _mdr_, and the next for _acc_.

<h3>Instructions</h3>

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
  <td>js</td>
  <td><i>address</i></td>
  <td>Set <i>CEA</i> to <i>address</i> if <i>Accumulator</i> is set (non-zero)</td>
 </tr>
 <tr>
  <td>6</td>
  <td>jc</td>
  <td><i>address</i></td>
  <td>Set <i>CEA</i> to <i>address</i> if <i>Accumulator</i> is clear (zero)</td>
 </tr>
 <tr>
  <td>7</td>
  <td>a+</td>
  <td></td>
  <td>Add the contents of <i>Data</i> to <i>Accumulator</i> and store the result in <i>Accumulator</i></td>
 </tr>
 <tr>
  <td>8</td>
  <td>a-</td>
  <td></td>
  <td>Subtract the contents of <i>Data</i> from <i>Accumulator</i> and store the result in <i>Accumulator</i></td>
 </tr>
 <tr>
  <td>9</td>
  <td>a!</td>
  <td></td>
  <td>Invert the bits of the <i>Accumulator</i></td>
 </tr>
 <tr>
  <td>10</td>
  <td>ai</td>
  <td></td>
  <td>Increment the <i>Accumulator</i> by 1</td>
 </tr>
 <tr>
  <td>11</td>
  <td>ad</td>
  <td></td>
  <td>Decrement the <i>Accumulator</i> by 1</td>
 </tr>
 <tr>
  <td>12</td>
  <td>a*</td>
  <td></td>
  <td>Multiply the contents of <i>Accumulator</i> by <i>Data</i> and store the result in <i>Accumulator</i></td>
 </tr>
 <tr>
  <td>13</td>
  <td>a/</td>
  <td></td>
  <td>Divide the <i>Accumulator</i> by <i>Data</i> and store the result in <i>Accumulator</i></td>
 </tr>
 <tr>
  <td>14</td>
  <td>a&</td>
  <td></td>
  <td>Logically AND the bits of <i>Accumulator</i> with the bits of <i>Data</i> and store the result in <i>Accumulator</i></td>
 </tr>
 <tr>
  <td>15</td>
  <td>a|</td>
  <td></td>
  <td>Logically OR the bits of <i>Accumulator</i> with the bits of <i>Data</i> and store the result in <i>Accumulator</i></td>
 </tr>
 <tr>
  <td>16</td>
  <td>a^</td>
  <td></td>
  <td>Logically XOR the bits of <i>Accumulator</i> with the bits of <i>Data</i> and store the result in <i>Accumulator</i></td>
 </tr>
 <tr>
  <td>17</td>
  <td>al</td>
  <td></td>
  <td>Left shift bits of <i>Accumulator</i> by 1, <i>Data</i> amount of times</td>
 </tr>
 <tr>
  <td>18</td>
  <td>ar</td>
  <td></td>
  <td>Right shift bits of <i>Accumulator</i> by 1, <i>Data</i> amount of times</td>
 </tr>
 <tr>
  <td>19</td>
  <td>gt</td>
  <td></td>
  <td>Set the <i>Accumulator</i> to non-zero if it is greater than <i>Data</i>, otherwise set it to zero</td>
 </tr>
 <tr>
  <td>20</td>
  <td>lt</td>
  <td></td>
  <td>Set the <i>Accumulator</i> to non-zero if it is less than <i>Data</i>, otherwise set it to zero</td>
 </tr>
 <tr>
  <td>21</td>
  <td>ge</td>
  <td></td>
  <td>Set the <i>Accumulator</i> to non-zero if it is greater than or equal to <i>Data</i>, otherwise set it to zero</td>
 </tr>
 <tr>
  <td>22</td>
  <td>le</td>
  <td></td>
  <td>Set the <i>Accumulator</i> to non-zero if it is less than or equal to <i>Data</i>, otherwise set it to zero</td>
 </tr>
 <tr>
  <td>23</td>
  <td>eq</td>
  <td></td>
  <td>Set the <i>Accumulator</i> to non-zero if it is equal to <i>Data</i>, otherwise set it to zero</td>
 </tr>
 <tr>
  <td>24</td>
  <td>ne</td>
  <td></td>
  <td>Set the <i>Accumulator</i> to non-zero if it is not equal to <i>Data</i>, otherwise set it to zero</td>
 </tr>
 <tr>
  <td>25</td>
  <td>cl</td>
  <td><i>address</i></td>
  <td>Jump to <i>address</i> after pushing <i>CEA</i> onto the <i>Callstack</i></td>
 </tr>
 <tr>
  <td>26</td>
  <td>rt</td>
  <td></td>
  <td>Jump to the address on the <i>Callstack</i> at <i>CSP</i>, then pop this address off of the <i>Callstack</i></td>
 </tr>
 <tr>
  <td>27</td>
  <td>fi</td>
  <td></td>
  <td>Terminate program execution and initiate the shutdown process (should be included at the end of all programs that are expected to reach the end of their execution)</td>
 </tr>
</table>

<h3>Codes</h3>

<table>
 <tr>
  <th>Memory Channel</th>
  <th>Mnemonic</th>
  <th>Description</th>
 </tr>
 <tr>
  <td>0</td>
  <td>mem</td>
  <td>Main Memory</td>
 </tr>
 <tr>
  <td>1</td>
  <td>inp</td>
  <td>Input</td>
 </tr>
 <tr>
  <td>2</td>
  <td>out</td>
  <td>Output</td>
 </tr>
 <tr>
  <td>3</td>
  <td>cst</td>
  <td>Callstack</td>
 </tr>
</table>

Registers gp0-gp7 are implemented as of v0.8-beta:

<table>
 <tr>
  <th>Register</th>
  <th>Mnemonic</th>
  <th>Description</th>
 </tr>
 <tr>
  <td>0</td>
  <td>mch</td>
  <td>Memory Channel</td>
 </tr>
 <tr>
  <td>1</td>
  <td>mar</td>
  <td>Memory Address Register</td>
 </tr>
 <tr>
  <td>2</td>
  <td>mdr</td>
  <td>Memory Data Register</td>
 </tr>
 <tr>
  <td>3</td>
  <td>acc</td>
  <td>Accumulator</td>
 </tr>
 <tr>
  <td>4</td>
  <td>dat</td>
  <td>Data</td>
 </tr>
 <tr>
  <td>5</td>
  <td>cea</td>
  <td>Current Execution Address</td>
 </tr>
 <tr>
  <td>6</td>
  <td>csp</td>
  <td>Callstack Pointer</td>
 </tr>
 <tr>
  <td>7</td>
  <td>gp0</td>
  <td>General Purpose Register 0</td>
 </tr>
 <tr>
  <td>8</td>
  <td>gp1</td>
  <td>General Purpose Register 1</td>
 </tr>
 <tr>
  <td>9</td>
  <td>gp2</td>
  <td>General Purpose Register 2</td>
 </tr>
 <tr>
  <td>10</td>
  <td>gp3</td>
  <td>General Purpose Register 3</td>
 </tr>
 <tr>
  <td>11</td>
  <td>gp4</td>
  <td>General Purpose Register 4</td>
 </tr>
 <tr>
  <td>12</td>
  <td>gp5</td>
  <td>General Purpose Register 5</td>
 </tr>
 <tr>
  <td>13</td>
  <td>gp6</td>
  <td>General Purpose Register 6</td>
 </tr>
 <tr>
  <td>14</td>
  <td>gp7</td>
  <td>General Purpose Register 7</td>
 </tr>
</table>

<h3>Memory-Channel-Specific Addresses</h3>

If _Input_ or _Output_ is the selected _Memory Channel_, the possible values for _MAR_ mean different things.

<table>
 <tr>
  <th>Value of <i>MAR</i></th>
  <th>Area Written-to or Read-from when <i>Input</i> or <i>Output</i> is the current <i>Memory Channel</i></th>
 </tr>
 <tr>
  <td>0</td>
  <td>Standard I/O</td>
 </tr>
 <tr>
  <td>1</td>
  <td>Secondary Storage</td>
 </tr>
 <tr>
  <td>2</td>
  <td>Screen Buffer (implemented as of v0.4-alpha)</td>
 </tr>
 <tr>
  <td>3</td>
  <td>Keyboard (implemented as of v0.8-beta)</td>
 </tr>
 <tr>
  <td>4+</td>
  <td>Currently unimplemented</td>
 </tr>
</table>

<h3><i>Fox Assembly</i>-Specific Syntaxes</h3>

<table>
 <tr>
  <th>Syntax</th>
  <th>Meaning</th>
 </tr>
 <tr>
  <td><i>label</i>= <i>...</i></td>
  <td>Replace all instances of <i>label</i> with <i>...</i> for the entirety of the source document
 </tr>
 <tr>
  <td>
   <table>
    <tr>
     <td><i>label</i>:</td>
    </tr>
    <tr>
     <td><i>label</i>: <i>...</i></td>
    </tr>
   </table>
  </td>
  <td>Replace all instances of <i>label</i> with the address of the instruction that it is placed before for the entirety of the source document</td>
 </tr>
 <tr>
  <td>[<i>text</i>]s</td>
  <td>Store the bytes of <i>text</i> from this point downwards, each byte at the lowest byte of their own 64 bit cell</td>
 </tr>
 <tr>
  <td>[<i>number</i>]d</td>
  <td>Store the 64-bit base-10 (decimal) <i>number</i> at this point</td>
 </tr>
 <tr>
  <td>[<i>number</i>]x</td>
  <td>Store the 64-bit base-16 (hexadecimal) <i>number</i> at this point</td>
 </tr>
 <tr>
  <td>[<i>number</i>]o</td>
  <td>Store the 64-bit base-8 (octal) <i>number</i> at this point</td>
 </tr>
 <tr>
  <td>[<i>number</i>]b</td>
  <td>Store the 64-bit base-2 (binary) <i>number</i> at this point</td>
 </tr>
 <tr>
  <td>; <i>...</i></td>
  <td>Do not process anything between the ; and a newline or end-of-file</td>
 </tr>
</table>

<h3>Things to watch out for</h3>

_Fox Assembly_ uses whitespace to separate tokens. Any amount of whitespace can be used, but it must be included. For example, _zero= [0]b_ is valid syntax, but _zero=[0]b_ is not, and nor is _zero =[0]b_, nor _zero = [0]b_.

~At this point in time, hexadecimal numbers must use uppercase letters and not lowercase letters. This will be changed in-future, but for now something like _[5D]x_ is valid whilst _[5d]x_ is not.~ This is amended as of v0.3-alpha!