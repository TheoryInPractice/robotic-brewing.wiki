## How to reproduce paper experiments

### Links

- Paper Arxiv: TBD
- Graph Instances ([OSF](https://osf.io/4c92e/))
- IRIS repository + experiments instructions: [IRIS](https://github.com/UNC-Robotics/IRIS)

### Building executable

- Install dependencies described in `README.md`:
  - C++ compiler supporting the C++14 standard and [OpenMP](https://www.openmp.org/) ([GCC](https://gcc.gnu.org/) recommended)
   - [GNU Make](https://www.gnu.org/software/make/)
  - [CMake](https://cmake.org/) Version 3.24 or later
  - [CLI11](https://github.com/CLIUtils/CLI11) (included in this repository)
  - [Gurobi Optimizer](https://www.gurobi.com/):

- In the extracted directory, run `make`. 

- Make sure that the following executables are created:
  - `build/Release/ip-solver`
  - `build/Release/reduce-poi`
  - `build/Release/filter-poi`
  - `build/Release/merge-walks`

### Creating Graphs

- Create n1000, n2000 graph instances using IRIS `build_graph`. 3 files will be generated with the graph_path prefix with the suffixes _edge, _vertex, _conf.

- Reduce the graph POIs to 4200, following the commands:
  - Reduce POI: `./build/Release/reduce-poi graph_path poi_path -k 4200 -a random --seed 1 < reduced_pois`
  - Filter POI: `./build/Release/filter-poi vertex_path reduced_poi_path < filtered_vertex`
  - Finally, replace the original graph_path_vertex with the fitered_vertex list.

  or 

  - Download the graph files from [OSF](https://osf.io/4c92e/files/osfstorage?view_only=e3d38d9356c04d60b32c2f45ccc19853).

### Reducing Colors

- `./build/Release/reduce-poi {graph_path} {poi_path} -k {k} -a {a} --seed {seed} --splits {n_splits} --part-alg {partition_algorithm} --part-timing {partition_timing} > {reduced_pois}`

  - `graph_path`: Input graph file prefix.
  - `poi_path`: Input POI position file path.
  - `k`: Value of k: number of reduced POIs.
  - `a`: Reduction Algorithm from Greedy, Random, KCenter, Cluster.
  - `seed`: Random seed.
  - `n_splits`: Number of splits to sort the POIs.
  - `partition_algorithm`: Partitioning algoirithm; ordered or geometric.
  - `partition_timing`: Partitioning timing; before or after.

The output of Reduce Pois is a list of k * n_splits POIs.

### Filtering Colors

- `./build/Release/filter-poi {vertex_path} {poi_path} > {filtered_pois}`
  - `vertex_path`: Input vertex file path.
  - `poi_path`: Input vertex poi list path.

The output of Filter Pois is a new vertex list given the pois given.

### Running IPA

- `./build/Release/ip-solver {graph_path} -a {solver} -k {k} --seed {seed} -j {threads}`
  - `graph_path`: Input graph file prefix.
  - `solver`: Solver algorithm to use; ilp2 or naivedp.
  - `k`: Value of k: number of colors to collect
  - `seed`: Random seed.
  - `threads`: Number of threads.

### Running solver

- Generated graph instances are stored in the `data/alenex25` directory.
  - Each instance consists of three files: `{graph_prefix}_vertex`, `{graph_prefix}_edge`, and `{graph_prefix}_conf`.
  - These files were created by `build_graph` from  [IRIS](https://github.com/UNC-Robotics/IRIS), and `reduce-poi`, `filter-poi` from [Robotic Brewing](https://github.com/TheoryInPractice/robotic-brewing).
    - Stage 1: `graph_build 1 {50 or 100} {stage1_data_prefix}`
    - Stage 2: `reduce-poi {stage1_data_prefix} data/poi/{crisp or drone}_poi.txt -k {10 or 12} -a greedy --seed 1 > {stage2_data_vertex}`
    - Stage 3: `filger-poi {stage1_data_vertex} {stage2_data_vertex} > {stage3_data_vertex}`
    - `{graph_prefix}_edge` and `{graph_prefix}_conf` are not affected by stages 2 and 3.
- Run the following command: `build/Release/ip-solver -a algebraic -l debug -s 0 -j {num_threads} --seed {seed} --scale {scaling_factor} --algebraic-compact {circuit_type} --algebraic-search {search_strategy}  --algebraic-recovery {recovery_strategy} {graph_prefix}`
  - `{num_threads}`: number of threads
  - `{seed}`: seed 1, 2, 3
  - `{scaling_factor}`: scaling factor
  - `{circuit_type}`: circuit type (`naive`, `standard`, `semicompact`, `compact`)
  - `{search_strategy}`: search strategy (0: Standard Binary Search, 1: Probabilistic Binary Search, 3: Unified Search)
  - `{recovery_strategy}`: recovery strategy (`mc` (Monte Carlo), `lv` (Las Vegas))
  - `{graph_prefix}`: path to the input graph instance (e.g. `data/alenex25/crisp_n50_k10`)
- Example: `build/Release/ip-solver -a algebraic -l debug -s 0 -j 8 --seed 1 --scale 50 --algebraic-compact semicompact --algebraic-search 3  --algebraic-recovery lv data/alenex25/crisp_n50_k10`
  - This will finish within a few minutes and output a walk with weight `15.6540890000`.
