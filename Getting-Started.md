[[images/enarx_simple_to_use_home.png]]
## Environment setup

To compile this demo, you must install the following.

#### Rust

Go to [rust-lang.org](https://www.rust-lang.org/tools/install) and follow the instructions using rustup.

#### WebAssembly System Interface (WASI)

install Wastime

```bash
curl https://wasmtime.dev/install.sh -sSf | bash
```

#### Install Enarx
 
 Visit [Enarx Project home page](https://enarx.dev/docs/Installation/Enarx) and follow the instructons

#### Code

```bash
 git clone https://github.com/jnyfah/Enarx-Demo
 cd Enarx-Demo
 cargo build
 cargo run data/diabetes.csv
```
#### Compile to wasm
install a WASI-enabled Rust toolchai
```
rustup target add wasm32-wasi
cargo build --release --target=wasm32-wasi
```
We should now have the WebAssembly module created in target/wasm32-wasi/debug

#### Executing in wasmtime runtime
```
wasmtime --dir=. target/wasm32-wasi/release/Enarx-Demo.wasm data/diabetes.csv
```