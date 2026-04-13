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

As of v0.4-alpha, graphical operations are supported via the _Screen Buffer_. Because of the complexity of graphics operations, the way these are handled is implemented in a fairly different way to the other I/O operations.

Each operation involving the _Screen Buffer_ requires a _st_ operation in the _inp_ or _out_ file (either can be used), at address 2 in _MAR_. The value in _MDR_ must not the instruction itself, but rather the memory address of the instruction in _MEM_. This is because each instruction takes up a variable number of cells.

The structure of an instruction passed to the _Graphics API_ is always the instruction itself, followed by the parameters it expects.
Some instructions return values. They do this by overwriting the memory in the cells after the instruction opcode. This means these cells must be occupied before executing these instructions.

<b>Note:</b> SWAP_BUFFERS can be called to ensure that the window is visible, even if SET_WINDOW_VISIBILITY has already been called.

Each instruction supported by the _Graphics API_ can be seen in the table below:-

<table>
 <tr>
  <th>Instruction</th>
  <th>Parameters</th>
  <th>Name</th>
  <th>Description</th>
 </tr>
 <tr>
  <td>0</td>
  <td>width, height</td>
  <td>SET_WINDOW_DIMENSIONS</td>
  <td>Set the <i>width</i> and <i>height</i> of the window, in pixels.</td>
 </tr>
 <tr>
  <td>1</td>
  <td>width, height, depth</td>
  <td>SET_WORKING_DIMENSIONS</td>
  <td>Set the maximum values for <i>width</i>, <i>height</i>, and <i>depth</i> of the world, as referenced by the program.</td>
 </tr>
 <tr>
  <td>2</td>
  <td>length, title</td>
  <td>SET_WINDOW_TITLE</td>
  <td>Set the title of the window to a new <i>title</i>, of <i>length</i> characters.</td>
 </tr>
 <tr>
  <td>3</td>
  <td>visible</td>
  <td>SET_WINDOW_VISIBILITY</td>
  <td>Set whether or not the window is visible on the screen. If <i>visible</i> is non-zero, the window will be visible.</td>
 </tr>
 <tr>
  <td>4</td>
  <td>fullscreen</td>
  <td>SET_WINDOW_FULLSCREEN</td>
  <td>Set whether or not the window is fullscreen (using the primary monitor). If <i>fullscreen</i> is non-zero, the window will be fullscreen.</td>
 </tr>
 <tr>
  <td>5</td>
  <td>vsync</td>
  <td>SET_WINDOW_VSYNC</td>
  <td>Set whether or not the window uses vsync. If <i>vsync</i> is zero, vsync is disabled; otherwise, the swap interval is set to <i>vsync</i>. This should be 1 for standard vsync.</td>
 </tr>
 <tr>
  <td>6</td>
  <td>r, g, b, a, x0, y0, z0, x1, y1, z1, x2, y2, z2</td>
  <td>DRAW_TRIANGLE</td>
  <td>Draw a triangle of colour (<i>r</i>, <i>g</i>, <i>b</i>, <i>a</i>) (0-255), with vertexes at (<i>x0</i>, <i>y0</i>, <i>z0</i>), (<i>x1</i>, <i>y1</i>, <i>z1</i>), (<i>x2</i>, <i>y2</i>, <i>z2</i>).
 </tr>
 <tr>
  <td>7</td>
  <td></td>
  <td>SWAP_BUFFERS</td>
  <td>Swap the buffers (draw the _Screen Buffer_ to the screen).</td>
 </tr>
 <tr>
  <td>8</td>
  <td>projection</td>
  <td>SET_PROJECTION</td>
  <td>Set the projection used to draw. If _projection_ is 0, orthographic projection is used; otherwise, perspective projection is used.</td>
 </tr>
 <tr>
  <td>9</td>
  <td></td>
  <td>CLEAR_BUFFERS</td>
  <td>Clears the depth and colour buffers for the screen.</td>
 </tr>
 <tr>
  <td>10</td>
  <td>closure</td>
  <td>GET_WINDOW_SHOULD_CLOSE</td>
  <td>Sets _closure_ to non-zero if the window should close (i.e. if the user has pressed 'close').</td>
 </tr>
 <tr>
  <td>11</td>
  <td>width, height</td>
  <td>GET_WINDOW_DIMENSIONS</td>
  <td>Set _width_ and _height_ to the current dimensions of the window in pixels.</td>
 </tr>
</table>

The coördinate system used to draw to the screen references (0, 0, -1) as the bottom-left (negative numbers are in 2's-complement form). Positive x is rightwards, positive y is upwards, and negative z is forwards (away from the camera). anything greater than -1 is not visible on the screen.

The default width, height, and depth of the working-dimensions (the maximum values of x, y, and z), are 1280, 720, and 1280 respectively.
The default projection mode is orthographic.
The default title for the window is "FVMR Screen".
VSYNC is off by default.

The buffers are not cleared when the program starts, and the window is hidden in windowed-mode (not fullscreen) by default.
Executing the _fi_ instruction will close the window as the VM shuts down.

<h3>Keyboard</h3>

As of v0.8-beta, input from the keyboard can be detected and read, when the window for the screen buffer is made visible and selected by the user. Keypresses are stored in a buffer (the _Keypress Queue_) from which they can be read. The handling of keyboard operations is done in a similar manor to that of _Secondary Storage_ operations:-

<table>
 <tr>
  <th>Memory Channel</th>
  <th>Instruction</th>
  <th>Operation Performed</th>
 </tr>
 <tr>
  <td rowspan="2">inp</td>
  <td>ld</td>
  <td>The next keypress event in the <i>Keypress Queue</i> is dequeued and placed in the <i>MDR</i> in the format<br>[2 bytes 0s][1 byte action][1 byte modifiers][4 bytes GLFW key code].<br>If there are no keypresses in the <i>Keypress Queue</i>, the <i>MDR</i> is set to 0.</td>
 </tr>
 <tr>
  <td>st</td>
  <td>The next keypress event in the <i>Keypress Queue</i> is dequeued and placed in the <i>MDR</i> in the format<br>[2 bytes 0s][1 byte action][1 byte modifiers][4 bytes plaftorm-specific scancode].<br>If there are no keypresses in the <i>Keypress Queue</i>, the <i>MDR</i> is set to 0.</td>
 </tr>
 <tr>
  <td rowspan="2">out</td>
  <td>ld</td>
  <td>The number of keypresses in the <i>Keypress Queue</i> is placed in the <i>MDR</i></td>
 </tr>
 <tr>
  <td>st</td>
  <td>The value stored in the <i>MDR</i> is interpreted as a GLFW key code, and translated into its corresponding platform-specific scancode. This value then overwrites the <i>MDR</i>.</td>
</table>

Different platforms will send different scancodes for the same keys, though they will remain consistent for the individual platforms.

GLFW key codes are numbers assigned to keyboard-keys which aim to be the same for all platforms. A list of them can be found <a href="https://www.glfw.org/docs/latest/group__keys.html">here</a>.

The modifiers and action that are a part of each keypress are also from GLFW. The bits for the byte for modifiers will have a value of 1 for every modifier that is active for the keypress and 0 for every modifier that isn't. Which bits mean what modifiers can be found <a href="https://www.glfw.org/docs/latest/group__mods.html">here</a>. The action byte can have one of the following values, depending on what the keypress event was:-

<table>
 <tr>
  <th>Value</th>
  <th>Meaning</th>
 </tr>
 <tr>
  <td>0</td>
  <td>The key was released</td>
 </tr>
 <tr>
  <td>1</td>
  <td>The key was pressed</td>
 </tr>
 <tr>
  <td>2</td>
  <td>The key was held down until it repeated (should only be used for inputting text)</td>
 </tr>
 <tr>
  <td>4294967295 (-1 or [ffff'ffff]x)</td>
  <td>Key unknown</td>
 </tr>
</table>