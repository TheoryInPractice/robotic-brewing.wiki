## How to reproduce paper experiments

### 1. Links

- Paper link: ([ArXiv](https://arxiv.org/abs/2407.00251))
- Graph instances ([OSF](https://osf.io/4c92e/?view_only=e3d38d9356c04d60b32c2f45ccc19853)): Available in the `data/wafr24` directory.
- IRIS repository + experiments instructions: [IRIS](https://github.com/UNC-Robotics/IRIS)

### 2. Building executables

- Install dependencies described in `README.md`:
  - C++ compiler supporting the C++14 standard and [OpenMP](https://www.openmp.org/) ([GCC](https://gcc.gnu.org/) recommended)
   - [GNU Make](https://www.gnu.org/software/make/)
  - [CMake](https://cmake.org/) Version 3.24 or later
  - [CLI11](https://github.com/CLIUtils/CLI11) (included in this repository)
  - [Gurobi Optimizer](https://www.gurobi.com/):
    - Version 11.0.1 on Mac/Linux
      - You may need to recompile `libgurobi_c++.a`. See [this post](https://support.gurobi.com/hc/en-us/articles/360039093112-How-do-I-resolve-undefined-reference-errors-while-linking-Gurobi-in-C).
    - Version 9.0.3 on Linux

- In the extracted directory, run `make`. 

- Make sure that the following executables are created:
  - `build/Release/ip-solver`
  - `build/Release/reduce-poi`
  - `build/Release/filter-poi`
  - `build/Release/merge-walks`

### 3. Creating Graphs

The solver (`ip-solver`) takes a graph instance as input. You may generate graph instances with IRIS or download the files from OSF. To replicate the original IRIS experiments, we randomly chose 4200 POIs from the generated graphs. Each instance consists of 3 files: `{graph_path}_conf`, `{graph_path}_vertex`, and `{graph_path}_edge`. We call `{graph_path}_vertex` the *vertex path*. Each dataset has corresponding POI information (particularly, for CRISP and DRONE the information includes 3D locations for each POI). We included POI information in this repository. We say `{poi_path}` for CRISP is `data/crisp_poi.txt`, and that for DRONE is `data/drone_poi.txt`.

#### 3.1 Generating graphs with IRIS

- Create n1000, n2000 graph instances using IRIS `build_graph`. 3 files will be generated with the _graph_path_ prefix with the suffixes __edge_, __vertex_, __conf_.
  - Update `include/global_common.h` to use CRISP and compile IRIS.
  - In `IRIS/build`, run `./app/build_graph 1 1000 {path_to_crisp1000}` to create the CRISP1000 instance.
  - In `IRIS/build`, run `./app/build_graph 1 2000 {path_to_crisp2000}` to create the CRISP2000 instance.
  - Update `include/global_common.h` to use DRONE and compile IRIS.
  - In `IRIS/build`, run `./app/build_graph 1 1000 {path_to_drone1000}` to create the DRONE1000 instance.
  - In `IRIS/build`, run `./app/build_graph 1 2000 {path_to_drone2000}` to create the DRONE2000 instance.

- Reduce the graph POIs to 4200, following the commands:
  - Reduce POI: `./build/Release/reduce-poi {graph_path} {poi_path} -k 4200 -a random --seed 1 > {path_to_reduced_pois_out}`
  - Filter POI: `./build/Release/filter-poi {vertex_path} {path_to_reduced_pois_out} > {path_to_filtered_vertex_out}`
  - Finally, replace the original `{graph_path}_vertex` with `path_to_filtered_vertex_out`.

  - Example to generate an n1000 drone graph with 4200 POIs:
    - First run `./build/Release/reduce-poi data/IRIS/drone_n1000_g1 data/poi/drone_poi.txt -k 4200 -a random --seed 1 > data/poi/drone_poi_k4200.txt`, which will generate a new POI list file `drone_poi_k4200.txt`.
    - Then, run `./build/Release/filter-poi data/IRIS/drone_n1000_g1_vertex data/poi/drone_poi_k4200.txt > data/IRIS/drone_n1000_g1_k4200_vertex`, which will generate a new vertex file for the reduced POIs.
    - Finally, replace the old `drone_n1000_g1_vertex` content with `drone_n1000_g1_k4200_vertex`.

#### 3.2 Download instances from OSF

- Alternately, download the graph files from [OSF](https://osf.io/4c92e/files/osfstorage?view_only=e3d38d9356c04d60b32c2f45ccc19853).
  - The files are in the `data/wafr24` directory: e.g. `crisp_n1000_g1_conf`, `crisp_n1000_g1_vertex`, `crisp_n1000_g1_edge`.

### 4. Reducing Colors

```
./build/Release/reduce-poi {graph_path} {poi_path} -k {k} -a {a} --seed {seed} --splits {n_splits} --part-alg {partition_algorithm} --part-timing {partition_timing} > {path/to/reduced_pois_out}
```

  - `graph_path`: Input graph file prefix.
  - `poi_path`: Input POI position file path.
  - `k`: Value of k: number of reduced POIs.
  - `a`: Reduction Algorithm from Greedy, Random, KCenter, Cluster.
  - `seed`: Random seed.
  - `n_splits`: Number of splits to sort the POIs.
  - `partition_algorithm`: Partitioning algoirithm; ordered or geometric.
  - `partition_timing`: Partitioning timing; before or after.

The output of reduce-poi is a list of k * n_splits POIs.  
If n_splits > 1, all pois will be contained in the output list, which should then be broken into individual files with k pois each for every partition.

 - Example: `./build/Release/reduce-poi data/wafr24/crisp_n1000_g1 data/poi/crisp_poi.txt -k 10 -a greedy --seed 12345 --splits 3 --part-alg before --part-timing after > data/poi/reduced_crisp_poi.txt`
   - This will finish and produce the `reduced_crisp_poi.txt` with a list of 30 pois. Because n_splits was set to 3, reduced_crisp_poi.txt should be parsed and divided into 3 files with each containing the 1-10, 11-20, 21-30 pois respectively.

### 5. Filtering Colors

```
./build/Release/filter-poi {vertex_path} {poi_path} > {path/to/filtered_vertex_out}
```
  - `vertex_path`: Input vertex file path.
  - `poi_path`: Input vertex poi list path.

The output of filter-poi is a new vertex list given the pois given.

 - Example: `./build/Release/filter-poi data/wafr24/crisp_n1000_g1_vertex data/poi/reduced_crisp_poi.txt > data/poi/crisp_n1000_g1_filtered_vertex `
   - This will finish and produce `crisp_n1000_g1_filtered_vertex` as the new filtered vertex file, that should replace the original crisp_n1000_g1_vertex.

### 6. Running IPA

```
./build/Release/ip-solver {graph_path} -a {solver} -k {k} --seed {seed} -j {threads} -l debug --dp-transitive-closure
```
  - `graph_path`: Input graph file prefix.
  - `solver`: Solver algorithm to use; `ilp2` (ILP) or `naivedp` (DP).
  - `k`: Value of k: number of colors to collect
  - `seed`: Random seed.
  - `threads`: Number of threads.
  - `dp-transitive-closure`: Set to remove colorless vertices in DPSolver.

Running ip-solver will output solutions with elapsed time, colors collected, solution weight, solution size, and solution walk.

### 7. Running Merge Walk

```
./build/Release/merge-walks {graph_path} {walk_path} -a {algorithm} --seed {seed} -j {threads}
```
  - `graph_path`: Input graph file prefix.
  - `walk_path`: Input walk file path.
  - `algorithm`: Algorithm to use; one of concat, heuristic or exact.
  - `seed`: Random seed.
  - `threads`: Number of threads.

Running merge-walks will output a single line walk given the algorithm choice.

- Example: Extract the walks from executing the ip-solver for three distinct splits. Combine these three walks to form the input walk and save this to a file. Next, execute `./build/Release/merge-walks data/wafr24/crisp_n1000_g1 data/wafr24/crisp_n1000_g1_split3_walks.txt -a exact --seed 12345 -j 2`. 
    - This process will complete and output a single merged walk.
