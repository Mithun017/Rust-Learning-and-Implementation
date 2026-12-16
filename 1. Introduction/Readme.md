# 1. Introduction

This section covers the **Introduction** and **Environment Setup** nodes from the [Rust Developer Roadmap](https://roadmap.sh/rust).

---

## 1. What is Rust?
Rust is a modern **systems programming language** focused on:
- **Performance:** Compiles directly to fast machine code (like C/C++), with no garbage collector pauses.
- **Memory Safety:** Prevents common bugs like null pointer dereferences and data races **at compile time**.
- **Reliability:** A helpful compiler that catches mistakes before your program ever runs.

---

## 2. Why Use Rust?
- **Fast & Safe:** You get C/C++ speed without manual memory-management crashes.
- **Great Tooling:** `cargo` handles building, testing, formatting, and dependencies out of the box.
- **Versatile:** Used for CLI tools, web backends, game engines, WebAssembly (WASM), and embedded systems.

---

## 3. Environment Setup

### Installing Rust and Cargo
Rust is installed via **rustup** (the Rust toolchain manager). Verify your installation in a terminal:
```powershell
rustc --version
cargo --version
```

### IDEs and Rust Toolchains
- **VS Code** with the **rust-analyzer** extension (recommended for autocomplete, inline types, and instant error hints).
- On Windows, Rust's `msvc` toolchain uses the Visual Studio C++ linker (`link.exe`).

### Rust REPL (Rust Playground)
- Rust does not have a built-in REPL like Python, but you can test snippets instantly in your browser at **[play.rust-lang.org](https://play.rust-lang.org/)**.

---

## 4. Your First Project (`hello_world`)

Run the starter project in this folder:
```powershell
cd hello_world
cargo run
```

Expected output:
```text
Hello, world!
```
