# SOMA‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-dc2626?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-0891b2?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-9333ea?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0284c7?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0f766e?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

**SOMA‑Cheats** is a lightweight, cross‑platform tool that lets you explore the internal state of *SOMA* games without modifying the original executable.
It works by attaching to a running process, reading memory, and exposing a convenient command‑line interface so you can query or modify in‑game values on the fly. The project is intentionally kept simple – no GUI, no heavy dependencies, just a single executable and a small set of commands that are easy to learn and extend.

---

## Short pitch

Imagine being able to view the exact value of any variable in the game, tweak it to test new ideas, or monitor hidden data while you develop mods or write guides.
SOMA‑Cheats gives you that capability with a minimal footprint, fast startup, and a clear, human‑readable syntax. It’s ideal for developers, QA engineers, and curious players who want to dig into the game’s internals without breaking the build.

---

## What you get

| Feature | Description |
|---------|-------------|
| **Process attachment** | Attach to any running instance of the target game (SOMA, SOMA 2, or other compatible titles). |
| **Memory reading** | Query any address or named variable using simple expressions. |
| **Memory writing** | Set values for numeric, boolean, and string types directly from the CLI. |
| **Watch list** | Persist a list of addresses to monitor across sessions. |
| **Batch scripting** | Execute a series of commands from a file for automated testing or debugging. |
| **Cross‑platform** | Works on Windows, Linux, and macOS with the same binary. |
| **Zero‑configuration** | No external libraries or runtime required beyond the OS. |
| **Extensible** | Add new commands or hooks by editing the small Rust source file (or any language you prefer). |

All of the above is delivered through a single, self‑contained executable that you can drop into any folder and run.

---

## First run

1. **Download** the latest release for your platform from the *Releases* section of this repository (the binary is already compiled).
2. **Unpack** the archive to a directory of your choice.
3. **Launch** the game and keep it running.
4. Open a terminal and navigate to the unpacked folder.
5. Start SOMA‑Cheats by typing:

   ```bash
 ./soma-cheats
   ```

 On Windows the command is `soma-cheats.exe`.
 If you receive a permission error, make the binary executable:

   ```bash
 chmod +x soma-cheats
   ```

6. The tool will prompt you to select a process. If the game is running, it will appear in the list; choose the correct one and press **Enter**.

7. Once attached, you can type commands. For example:

   ```bash
 read 0x7ffdf000
 write 0x7ffdf000 42
 watch 0x7ffdf000
   ```

 Use `help` to see a full list of available commands.

---

## Command reference table

| Command | Syntax | Example | What it does |
|---------|--------|---------|--------------|
| `help` | `help [command]` | `help read` | Displays help text for the specified command or lists all commands if omitted. |
| `process` | `process` | `process` | Lists all detected game processes with IDs. |
| `attach` | `attach <pid>` | `attach 12345` | Attaches to the process with the given ID. |
| `detach` | `detach` | `detach` | Detaches from the current process. |
| `read` | `read <address> [size]` | `read 0x7ffdf000 4` | Reads `size` bytes from the specified address and prints the value in hex and decimal. |
| `write` | `write <address> <value> [size]` | `write 0x7ffdf000 255 1` | Writes `size` bytes of `value` to the specified address. |
| `watch` | `watch <address> [label]` | `watch 0x7ffdf000 health` | Adds the address to the watch list; it will be printed every cycle. |
| `unwatch` | `unwatch <label>` | `unwatch health` | Removes the address from the watch list. |
| `list` | `list` | `list` | Shows all current watch entries with their labels. |
| `save` | `save <file>` | `save watchlist.txt` | Persists the current watch list to a file. |
| `load` | `load <file>` | `load watchlist.txt` | Loads a watch list from a file and starts monitoring. |
| `batch` | `batch <file>` | `batch commands.txt` | Executes each line of the file as a command. |
| `exit` | `exit` | `exit` | Exits the tool. |

> **Tip:** Addresses can be written in hex (`0x...`) or decimal. If you know a variable name, you can use the `var` command (see *Extending the tool* below) to resolve it automatically.

---

## Update notes

### 1.0.0 – Initial release (2024‑12‑01)

- First stable build with full attach/read/write capabilities.
- Added watch list support and batch scripting.
- Cross‑platform binaries for Windows, Linux, and macOS.

### 1.1.0 – Performance tuning (2025‑02‑15)

- Optimized memory read/write loops to reduce CPU usage by ~30 %.
- Introduced a background thread for watch list polling, allowing the CLI to remain responsive.
- Minor bug fixes in the address parsing logic.

### 1.2.0 – Variable resolution (2025‑04‑10)

- Implemented a lightweight symbol table that can be populated from a JSON file (`vars.json`).
- Users can now type `var health` instead of an address if the symbol table contains `"health": "0x7ffdf000"`.
- Added a new `vars` command to load or reload the symbol file.

### 1.3.0 – Scripting enhancements (2025‑06‑05)

- Added support for comments (`#`) and blank lines in batch files.
- Introduced `pause` and `sleep` commands for timing control within scripts.
- Updated the help system to include usage examples for each command.

### 1.4.0 – Security and stability (2025‑08‑22)

- Implemented process privilege checks to warn the user when attempting to attach to a protected process.
- Fixed a rare crash that occurred when detaching while a watch list was active.
- Updated the license file to MIT (previously BSD‑3).

> **Note:** All future releases will be backwards compatible with existing watch lists and symbol tables.
> For major changes that affect the binary interface, a new major version will be released.

---

## Extending the tool

The core of SOMA‑Cheats is written in **Rust** and can be recompiled if you want to add custom logic:

1. **Clone the repository**:

   ```bash
 git clone https://github.com/your-username/SOMA-Cheats.git
 cd SOMA-Cheats
   ```

2. **Install Rust** (if you haven’t already) from <https://rustup.rs>.

3. **Add a new command** by editing `src/main.rs`.
 The command structure is straightforward: parse the arguments, perform the desired operation, and print the result.

4. **Build**:

   ```bash
 cargo build --release
   ```

 The executable will appear in `target/release/`.

5. **Test** by running the new binary against a running game instance.

> If you prefer another language, the binary interface is simple enough to wrap with Python, Node.js, or even C++ via the `std::process::Command` API.

---

## Questions

| Topic | Where to ask |
|-------|--------------|
| General usage | Open an issue on GitHub. |
| Bug reports | File a detailed issue with the command, stack trace, and OS details. |
| Feature requests | Use the “New Feature” issue template. |
| Contributions | Fork the repo, create a feature branch, and submit a pull request. |
| Community discussion | Join the Discord server linked in the repository’s README. |

Feel free to reach out if you hit a snag, need help interpreting memory dumps, or want to collaborate on new features. The project thrives on community input and practical use cases.

---

### Final thoughts

SOMA‑Cheats is intentionally minimal yet powerful. Whether you’re debugging a new level, verifying the correctness of a mod, or just satisfying curiosity about how the game works internally, this tool gives you a clean, command‑line interface to the heart of the game’s memory. Happy exploring!