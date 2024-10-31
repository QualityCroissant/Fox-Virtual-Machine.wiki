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
 </tr>
</table>