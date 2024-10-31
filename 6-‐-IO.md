I/O can behave differently for separate _Memory Channel_ values. This page seeks to provide a guide on how they each behave.

<h3>Main Memory and the Callstack</h3>

Operations to _Main Memory_ and the _Callstack_ are regular and predictable; each handle manual operations the same way: for any value of _MAR_, if a _ld_ is performed, the data at the address in _MAR_ overwrites _MDR_; if a _st_ is performed, the data at the address in _MAR_ is overwritten with the contents of _MDR_.

<h3>Secondary Storage</h3>

Operations to secondary storage work on the basis of controlling the position of the file-read and the data that is read as separate things:-

<table>
 <tr>
  <th>Memory Channel</th>
  <th>Instruction</th>
  <th>Operation Performed</th>
 </tr>
 <tr>
  <td rowspan="2">inp</td>
  <td>ld</td>
  <td>The position of the file-pointer is placed in <i>MDR</i> (it is 0 at the start of the disk)</td>
 </tr>
 <tr>
  <td>st</td>
  <td>The position of the file-pointer is set to the contents of <i>MDR</i> (0 is the start of the disk)</td>
 </tr>
 <tr>
  <td rowspan="2">out</td>
  <td>ld</td>
  <td>The byte on the disk at the file-pointer overwrites <i>MDR</i>, and then the file-pointer is incremented by 1</td>
 </tr>
 <tr>
  <td>st</td>
  <td>The lowest byte in <i>MDR</i> overwrites the byte on the disk at the file-pointer, and then the file-pointer is incremented by 1</td>
</table>

<h3>Screen Buffer</h3>

The handling for screen buffer operations is currently unimplemented.

<h3>External Peripherals</h3>

The handling for operations to external peripherals is currently unimplemented.