[[images/enarx_simple_to_use_home.png]]
## Environment setup

To get started, you must install the following.

#### Rust

Go to [rust-lang.org](https://www.rust-lang.org/tools/install) and follow the instructions using rustup.

#### WebAssembly System Interface (WASI)

install Wastime

```bash
curl https://wasmtime.dev/install.sh -sSf | bash
```
#### Install the WebAssembly Rust toolchain:

```
 rustup target install wasm32-wasi
```
#### Install Enarx
 
 Visit [Enarx Project home page](https://enarx.dev/docs/Installation/Enarx) and follow the instructons

#### Code

```
 git clone https://github.com/jnyfah/Enarx-Demo
 cd Enarx-Demo
 ```

 To get started, lets start with a very simple demo that caculates fibonacci sequence, According to the trusty Wikipedia, the Fibonacci sequence is characterized by the fact that every number after the first two is the sum of the two preceding ones.

 [[images/nth_fibonacci_number.gif]]

```
 cd fibonacci
 cargo run
```
#### Compile to wasm

```
cargo build --release --target=wasm32-wasi
```
We should now have the WebAssembly module created in target/wasm32-wasi/release

#### Executing in wasmtime runtime
```
wasmtime  target/wasm32-wasi/release/fibonacci.wasm 
```

#### Run the WebAssembly program in an Enarx keep
```
enarx run target/wasm32-wasi/release/fibonacci.wasm 
```

If you want to suppress the debug output, `add 2>/dev/null`.

Congratulations :partying_face:, you made it !!