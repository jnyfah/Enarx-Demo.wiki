[[images/diabetes.jpeg]]

Diabetes is a chronic condition in which the body develops a resistance to insulin, a hormone which converts food into glucose. This demo intends to  create a model using decision tree algorithm on the [PIMA Indian Diabetes dataset](https://www.kaggle.com/uciml/pima-indians-diabetes-database) to predict if a particular observation is at a risk of developing diabetes, given the independent factors.

The decision tree Algorithm belongs to the family of supervised machine learning algorithms, it can be used for both a classification problems as well as for regression problems. It is a tree-structured classifier, where internal nodes represent the features of a dataset, branches represent the decision rules and each leaf node represents the outcome. You can read more on decision algorithm trees [here](https://towardsdatascience.com/a-guide-to-decision-trees-for-machine-learning-and-data-science-fe2607241956)

A decision tree for regression algorithm was created and dataset split to training and testing set, see full code [here]()

In this demo, the workload (model and dataset) will be delpoyed to the TEE using Enarx, and the model will trained using the dataet in the TEE with ensures confidentiality and integrity.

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