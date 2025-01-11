## How to reproduce paper experiment (algebraic)

### 1. Links

- Paper link: ([ArXiv](http://arxiv.org/abs/2409.08219))
- Graph instances ([OSF](https://osf.io/w4gs3/?view_only=7465595847874192a17d960aa693bc72)): in the `data/alenex25` directory

### 2. Building executable

- Install dependencies described in `README.md`:
  - C++ compiler supporting the C++14 standard and [OpenMP](https://www.openmp.org/) ([GCC](https://gcc.gnu.org/) recommended)
   - [GNU Make](https://www.gnu.org/software/make/)
  - [CMake](https://cmake.org/) Version 3.24 or later
  - [CLI11](https://github.com/CLIUtils/CLI11) (included in this repository)
  - [Gurobi Optimizer](https://www.gurobi.com/):
    - Version 11.0.1 on Mac/Linux
      - You may need to recompile `libgurobi_c++.a`. See [this post](https://support.gurobi.com/hc/en-us/articles/360039093112-How-do-I-resolve-undefined-reference-errors-while-linking-Gurobi-in-C).
    - Version 9.0.3 on Linux
- In the `Files` section on [OSF](https://osf.io/4c92e/), click on `acda-25` -> `OSF Storage (United States)`.
- Click on `Download as zip` and download files as `osfstorage-archive.zip` (~3.7 MB)
- Extract `osfstorage-archive.zip`. (~11.7 MB)
- In the extracted directory, run `make`. Make sure that `build/Release/ip-solver` is created.

### 3. Running solver

- Generated graph instances are stored in the `data/crisp` and `data/drone` directories.
  - Each instance consists of three files: `{graph_prefix}_vertex`, `{graph_prefix}_edge`, and `{graph_prefix}_conf`, where `{graph_prefix}` is `data/{dataset}/{dataset}_n{n_value}_g{rrg_seed}_rgreedy_K{k_value}`.
  - These files were created by `build_graph` from  [IRIS](https://github.com/UNC-Robotics/IRIS), and `reduce-poi`, `filter-poi` from [Robotic Brewing](https://github.com/TheoryInPractice/robotic-brewing).
    - Stage 1: `graph_build {rrg_seed} {n_value} {stage1_data_prefix}`
    - Stage 2: `reduce-poi {stage1_data_prefix} data/poi/{crisp or drone}_poi.txt -k {k_value} -a greedy --seed 1 > {stage2_data_vertex}`
    - Stage 3: `filger-poi {stage1_data_vertex} {stage2_data_vertex} > {stage3_data_vertex}`
    - `{graph_prefix}_edge` and `{graph_prefix}_conf` are not affected by stages 2 and 3.
- Run the following command: `build/Release/ip-solver -a algebraic -l debug -s 0 -j {num_threads} --seed {seed} --scale {scaling_factor} --algebraic-compact {circuit_type} --algebraic-search {search_strategy}  --algebraic-recovery {recovery_strategy} {graph_prefix}`
  - `{num_threads}`: number of threads
  - `{seed}`: seed 1, 2, 3
  - `{scaling_factor}`: scaling factor
  - `{circuit_type}`: circuit type (`naive`, `standard`, `semicompact`, `compact`)
  - `{search_strategy}`: search strategy (`basic`, `probabilistic`, `sequential`, `multioutput`)
  - `{recovery_strategy}`: recovery strategy (`mc` (Monte Carlo), `lv` (Las Vegas), `tp` (Two Phase), `none`)
  - `{graph_prefix}`: path to the input graph instance (e.g. `data/crisp/crisp_n100_g1_rgreedy_K10`)
- Run `build/Release/ip-solver --help` for more command-line options.
- Example: `build/Release/ip-solver -a algebraic -l debug -s 0 -j 8 --seed 1 --scale 50 --algebraic-compact semicompact --algebraic-search multioutput --algebraic-recovery tp data/crisp/crisp_n100_g1_rgreedy_K10`
  - This will finish within a minute and output a walk with weight `18.4525260000`.
