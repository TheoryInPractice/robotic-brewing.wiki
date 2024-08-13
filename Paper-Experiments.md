## How to reproduce paper experiments

### 1. Links

- Paper Arxiv: TBD
- Graph Instances ([OSF](https://osf.io/4c92e/))
- IRIS repository + experiments instructions: [IRIS](https://github.com/UNC-Robotics/IRIS)

### 2. Building executable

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

### 3. Creating Graphs

- Create n1000, n2000 graph instances using IRIS `build_graph`. 3 files will be generated with the graph_path prefix with the suffixes _edge, _vertex, _conf.

- Reduce the graph POIs to 4200, following the commands:
  - Reduce POI: `./build/Release/reduce-poi graph_path poi_path -k 4200 -a random --seed 1 < reduced_pois`
  - Filter POI: `./build/Release/filter-poi vertex_path reduced_poi_path < filtered_vertex`
  - Finally, replace the original graph_path_vertex with the fitered_vertex list.

  or 

  - Download the graph files from [OSF](https://osf.io/4c92e/files/osfstorage?view_only=e3d38d9356c04d60b32c2f45ccc19853).

### 4. Reducing Colors

```
./build/Release/reduce-poi {graph_path} {poi_path} -k {k} -a {a} --seed {seed} --splits {n_splits} --part-alg {partition_algorithm} --part-timing {partition_timing} > {reduced_pois}
```

  - `graph_path`: Input graph file prefix.
  - `poi_path`: Input POI position file path.
  - `k`: Value of k: number of reduced POIs.
  - `a`: Reduction Algorithm from Greedy, Random, KCenter, Cluster.
  - `seed`: Random seed.
  - `n_splits`: Number of splits to sort the POIs.
  - `partition_algorithm`: Partitioning algoirithm; ordered or geometric.
  - `partition_timing`: Partitioning timing; before or after.

The output of Reduce Pois is a list of k * n_splits POIs.
If n_splits > 1, the output should be divided into individual files to store each partition poi list.

### 5. Filtering Colors

```
./build/Release/filter-poi {vertex_path} {poi_path} > {filtered_pois}
```
  - `vertex_path`: Input vertex file path.
  - `poi_path`: Input vertex poi list path.

The output of Filter Pois is a new vertex list given the pois given.

### 6. Running IPA

```
./build/Release/ip-solver {graph_path} -a {solver} -k {k} --seed {seed} -j {threads} --dp-transitive-closure --dp-epsilon {dp_epsilon} --dp-rho {dp-rho} --dp-scaling {dp-scaling}
```
  - `graph_path`: Input graph file prefix.
  - `solver`: Solver algorithm to use; ilp2 or naivedp.
  - `k`: Value of k: number of colors to collect
  - `seed`: Random seed.
  - `threads`: Number of threads.
  - `dp-transitive-closure`: Set to remove colorless vertices in DPSolver.
  - `dp-epsilon`: Epsilon for DPSolver.
  - `dp-rho`: Rho for DPSolver.
  - `dp-scaling`: Scaling for DPSolver.
