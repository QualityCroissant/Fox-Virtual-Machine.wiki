![image](https://github.com/user-attachments/assets/413ebfd6-6765-406f-bb44-1f5c2b7d7008)
_Fox_ architecture is inspired primarily by x86/x64 and a little by PIC Microcontroller architecture. However, it is more simplistic than both of these systems in multiple ways. By staying familiar and not trying to introduce too many new concepts, the aim is to make the architecture as easy to work with as possible.

In _Fox_, every size matches the word-size of 64 bits (8 bytes): opcodes are 64 bits, operands are 64 bits each, memory addresses are 64 bits each, the data at the addresses in memory take 64 bits each, etc. However, there is one exception to this rule, and that is reading/writing to _Input_ and _Output_, for _Standard I/O_ and _Secondary Storage_. In this case, only the lowest byte of the Memory Data Register is written or read to (_Fox_ uses little-Endian).

To describe the inner-workings of _Fox_ architecture in a more clear way, here is a flowchart showing the steps taken from boot-to-end of any given ROM:
![image](https://github.com/user-attachments/assets/41d4efdf-7260-4459-b119-03e50d88743a)
Concerning I/O, this is the main way that a given process can interact with everything on the machine, not just external Input and Output: both Main Memory and the Callstack are interacted with through this facet as well.

Every I/O operation is performed using the _MAR_, the _MDR_, and the _MCH_. The _MCH_, or _Memory Channel_, is used to select which area of I/O read/write operations will affect. It can contain the values 0, 1, 2, 3, for _Main Memory_, _Input_, _Output_, and _Callstack_ respectively. Any read/write operations will reference the value in _MCH_ in order to determine how the values in _MAR_ and _MDR_ should be handled.

For loading and storing values to both the _Callstack_ and _Main Memory_, _MAR_ is simply the arbitrary number of the cell where a select 64 bits of data is stored. The addresses in each ranges from 0 to _x_, where _x_ is the maximum address possible by the amount of RAM the particular machine has. In a read to _Main Memory_ or the _Callstack_, all 64 bits of the data at the address indicated by _MAR_ overwrite the contents of the _MDR_. In a write to _Main Memory_ or the _Callstack_, all 64 bits of data in the _MDR_ overwrite the contents of the address indicated by _MAR_.

_Input_ and _Output_ are slightly more complex. For each, If _MAR_ contains 0, _Standard I/O_ will be used for the operation, and any reads or writes will only affect the lowest byte of _MDR_. If _MAR_ contains 1, _Secondary Storage_ will be used for the operation, and any reads or writes will only affect the lowest byte of _MDR_. If _MAR_ contains 2, this indicates that an operation involving the _Screen Buffer_ will occur, and if MAR contains 3 or more, this indicates that an operation involving an external _Peripheral_ with a custom _File Descriptor_ will be occur. However, specific operations for these last two cases are currently unimplemented, and operations involving Secondary Storage will be redefined in the future.

Introduced in v0.1-alpha, for operations involving _Secondary Storage_ specifically, _Input_ and _Output_ as discrete faculties are repurposed slightly: if _MCH_ is set to _Input_, a _store_ operation will set the current offset (in bytes) from the first byte of the disk to _MDR_, only using the first four bytes of it, and as a signed integer; a _load_ operation will write the current offset from the first byte of the disk to _MDR_. Moreover, if _MCH_ is set to _Output_, a _store_ operation will overwrite the byte at the current offset on the disk with the lowest byte of _MDR_, thereafter incrementing the offset by one byte, and a _load_ operation will overwrite the lowest byte of _MDR_ with the byte on the disk at the current offset, again thereafter incrementing the offset by one byte.

Other than managing I/O, the remainder of _Fox_ architecture is fairly simple:-

Calling simply pushes the address of the call onto the _Callstack_, and updates the _Callstack_ Pointer (_CSP_) to the topmost address of the _Callstack_ currently containing an address (addresses are pushed from _Callstack_ address 0, upwards). Returning simply sets _CEA_ equal to the value at the address of _CSP_ in the _Callstack_, and then decrements _CSP_.

Any arithmetic operations are performed using _Data_ and the _Accumulator_, or just the _Accumulator_ for unary operations. All binary arithmetic operations are performed using the _Accumulator_ as the left operand and _Data_ as the right, and the result of the operation overwrites the contents of the _Accumulator_.

Other notable extras:-

_rom_ being loaded into _Main Memory_ means that program memory and data memory are not separated. Additionally, values can freely be moved between registers, absolving the architecture of the need to implement many multiple-operand instructions.