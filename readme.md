# A Fast Algorithm for Moderating Critical Nodes

![Paper Implementation](https://img.shields.io/badge/paper-implementation-green)
![C++17](https://img.shields.io/badge/C%2B%2B-17-blue)
![Python](https://img.shields.io/badge/Python-3.9-yellow)

C++ implementation of the paper
[**A Fast Algorithm for Moderating Critical Nodes**](https://arxiv.org/abs/2309.06392) (arXiv:2309.06392).

Given an undirected, unweighted graph and a set of target nodes, the program finds the edges to remove so that the targets' **information centrality** is minimized. It is built on effective resistance, the Laplacian pseudo-inverse and [Eigen](https://eigen.tuxfamily.org/), and reports the sum of effective resistances, running time and the edges to remove.

Implemented algorithms: `OPTIMUM`, `EXACTSM`, `APPROXISC`, `FASTICM`.

---

## Requirements

- C++ compiler with C++17 support (e.g. `g++`)
- [Eigen](https://gitlab.com/libeigen/eigen) library
- Python 3.9 + Jupyter (optional, for result analysis)

## Installation

```bash
# 1. Get Eigen
cd include && git clone https://gitlab.com/libeigen/eigen.git && cd ..

# 2. Build (either one)
make main
g++ -std=c++17 -O3 -I include/eigen/ code/main.cpp code/graph_utils.cpp -o output/main

# 3. (Optional) Python dependencies
pip install -r python/requirements.txt
```

---

## Usage

```bash
./output/main <input_file> -t "<target_nodes>" [options]
```

Example:

```bash
./output/main data/karate.mtx -t "12, 15" -k 3
```

### Options

| Option                | Description                                                  | Default |
|-----------------------|--------------------------------------------------------------|---------|
| `-t "<nodes>"`        | Target nodes (comma-separated) whose centrality is reduced   | –       |
| `-d <dimension>`      | Graph dimension                                              | `1`     |
| `-k <num_edges>`      | Number of edges to remove per target node                    | `3`     |
| `--disable-optimum`   | Disable the OPTIMUM algorithm                                | –       |
| `--disable-exactsm`   | Disable the EXACTSM algorithm                                | –       |
| `--disable-approxisc` | Disable the APPROXISC algorithm                              | –       |
| `--disable-fasticm`   | Disable the FASTICM algorithm                                | –       |

### More examples

```bash
./output/main data/polbooks.mtx -t "12, 23, 1"                 # multiple targets
./output/main data/polbooks.mtx -t "12, 23" -d 2               # set dimension
./output/main data/polbooks.mtx -t "12, 23" -k 1               # 1 edge per node
./output/main data/polbooks.mtx -t "12, 23" --disable-optimum --disable-exactsm
```

### Output

Results are saved in `result/`. Sample terminal output:

```text
Target nodes: [12, 15]
OPTIMUM running time: 10.213 seconds
OPTIMUM edges to remove: [(12, 0), (15, 2), (6, 3)]
EXACTSM running time: 0.097 seconds
EXACTSM edges to remove: [(12, 0), (15, 2), (6, 3)]
```

---

## Verifying Results in Python

Open `python/Test_information_centrality.ipynb` to compare information centrality before and after edge removal, and set the dataset name:

```python
data_name = "karate"
```

```bash
jupyter notebook python/Test_information_centrality.ipynb
```

Sample output (average information centrality of target nodes):

| Algorithm | Before | After |
|-----------|--------|-------|
| FASTICM   | 1.48   | 1.23  |
| APPROXISC | 1.48   | 1.30  |
| EXACTSM   | 1.48   | 0.82  |
| OPTIMUM   | 1.48   | 0.82  |

---

## Notes

- Only **undirected, unweighted** graphs are supported.
- Make sure Eigen is available under `include/eigen/` before compiling.
