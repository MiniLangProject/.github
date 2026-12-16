<p align="center">
  <img src="assets/minilang-project-hero-v2.jpg" alt="MiniLang Project — Native. Self-hosted. Practical." width="100%">
</p>

<p align="center">
  <strong>MiniLang compiles to native x64 executables for Windows, Linux and MinUX.</strong>
</p>

<p align="center">
  <a href="https://github.com/MiniLangProject/MiniLangCompilerML/releases/latest">Download the compiler</a> ·
  <a href="https://github.com/MiniLangProject/MiniLangCompilerML/blob/main/README-BINARY.md">Installation</a> ·
  <a href="https://github.com/MiniLangProject/MiniLangCompilerML/blob/main/docs/LANGUAGE_REFERENCE.md">Language reference</a> ·
  <a href="https://github.com/MiniLangProject/MiniLangCompilerML/blob/main/docs/ML2.md">Modern syntax guide</a>
</p>

## Classic and Modern syntax

Both compilers recognize **Classic** (`.ml`) and **Modern** (`.ml2`) by file extension.
The two syntaxes share the same type rules, standard library and runtime.
Classic and Modern modules can import each other, so you can switch one file at a time.

These programs square the numbers from 1 through 3. Both print `1`, `4` and `9` on separate lines.

<table>
<tr>
<th width="50%">Classic · <code>squares.ml</code></th>
<th width="50%">Modern · <code>squares.ml2</code></th>
</tr>
<tr>
<td valign="top">

```minilang
function square(n as int) returns int
  return n * n
end function

for i = 1 to 3
  print square(i)
end for
```

</td>
<td valign="top">

```minilang
int square(int n) {
  return n * n;
}

for (i in 1..=3) {
  print(square(i));
}
```

</td>
</tr>
<tr>
<td valign="top">Classic uses <code>as</code> and <code>returns</code> for types. Keywords such as <code>end for</code> close blocks.</td>
<td valign="top">Modern puts types first, encloses blocks in braces and ends simple statements with semicolons.</td>
</tr>
<tr>
<td>Logical operators &nbsp; <code>and</code> <code>or</code> <code>not</code></td>
<td>Logical operators &nbsp; <code>&amp;&amp;</code> <code>||</code> <code>!</code></td>
</tr>
</table>

Both `to` and `..=` include the last value. Modern also accepts the three-part loop `for (int i = 1; i <= 3; i++)`.

<details>
<summary><strong>Compile and run either example</strong></summary>

Extract the [latest compiler package](https://github.com/MiniLangProject/MiniLangCompilerML/releases/latest)
and save the example in its directory. For Classic, replace `squares.ml2`
with `squares.ml` in the commands below. Modern requires MiniLang 1.3.21 or later.

**Windows** (PowerShell)

```powershell
.\mlc.exe squares.ml2 squares.exe --target windows-x64
.\squares.exe
```

**Linux**

```sh
./mlc squares.ml2 squares --target linux-x64
./squares
```

For **MinUX**, follow the [platform setup instructions](https://github.com/MiniLangProject/MiniLangCompilerML/blob/main/README-BINARY.md)
and compile with `--target minux-x64 --pack`.

</details>

<details>
<summary><strong>Call a Classic function from Modern</strong></summary>

Save just the Classic `square` function, without the loop, in `math.ml`.
In the same directory, create `main.ml2` with these two statements.

```minilang
import "math.ml";

print(square(5));
```

Compile `main.ml2` as the entry file. The program prints `25`. See
[mixed projects](https://github.com/MiniLangProject/MiniLangCompilerML/blob/main/docs/ML2.md#syntax-selection-and-mixed-projects)
for package imports and syntax selection.

</details>

## Compilers and standard library

- [**MiniLangCompilerML**](https://github.com/MiniLangProject/MiniLangCompilerML) is written in MiniLang and can rebuild itself. It emits PE32+ for Windows and ELF64 for Linux and MinUX.
- [**MiniLangCompilerPy**](https://github.com/MiniLangProject/MiniLangCompilerPy) is the Python reference compiler. It can build the self-hosted compiler from source. The [compiler parity reports](https://github.com/MiniLangProject/MiniLangCompilerML/blob/main/COMPILER_PARITY.md) compare the binaries produced by both implementations.

MiniLang is dynamically typed, with optional type checks, classes, closures and garbage collection.
The [standard library](https://github.com/MiniLangProject/MiniLangCompilerML/tree/main/std) includes threads, testing, arbitrary-precision integers, TLS and configurable UDP sockets.
On Windows and Linux, you can also [import compiled MiniLang libraries](https://github.com/MiniLangProject/MiniLangCompilerML/blob/main/docs/NATIVE_LIBRARIES.md) as DLLs or shared objects.

## Built with MiniLang

| Project | What you can do |
| --- | --- |
| [**MiniIDE**](https://github.com/MiniLangProject/MiniIDE) | Edit, build, test and debug MiniLang projects in a native Windows IDE. |
| [**MiniDoc**](https://github.com/MiniLangProject/MiniDoc) | Generate HTML, Markdown and dependency graphs from Classic and Modern sources. Browse the [standard library API](https://github.com/MiniLangProject/MiniLangCompilerML/blob/main/docs/api/std/markdown/README.md) for an example. |
| [**MiniGui**](https://github.com/MiniLangProject/MiniGui) | Describe a desktop interface in `.mson` and handle events in MiniLang on Windows (Win32) and Linux (GTK). |
| [**MiniSQL**](https://github.com/MiniLangProject/MiniSQL) | Run a transactional SQL server with concurrent clients, TLS and replication on Windows and Linux. |
| [**MiniPixels**](https://github.com/MiniLangProject/MiniPixels) | Build 2D games with sprites, tilemaps, audio and optional 3D rendering on Windows and Linux. |
| [**MiniDoom**](https://github.com/MiniLangProject/MiniDoom) | Switch between software and OpenGL rendering in a multiplayer DOOM engine port for Windows and Linux. |
| [**MiniQuake**](https://github.com/MiniLangProject/MiniQuake) | Run the Quake engine on Windows and Linux with QuakeC and Protocol 15 support. |
| [**MiniQuake2**](https://github.com/MiniLangProject/MiniQuake2) | Play Quake II on Windows with a port of the 3.19 engine and `baseq2` game that supports Protocol 34. |
| [**MiniQuake3**](https://github.com/MiniLangProject/MiniQuake3) | Try the Quake III Arena engine on Windows. The playable preview runs the original game, client and UI bytecode. |

For the DOOM and Quake ports, see each repository for the required game data.

## Contributing

MiniLang and its projects were developed with extensive assistance from generative AI.
Questions, bug reports and contributions are welcome in the
[relevant project repository](https://github.com/orgs/MiniLangProject/repositories).
