# Reaction Mechanism Simulator (RMS)

## Introduction

RMS is a Julia package designed for simulating and analyzing large chemical reaction mechanisms.

RMS has been used in many applications:

- Combustion:
  - Ignition quality tester
  - Rapid compression machine
  - Shock tube
  - Flow tube
- Pharmaceutical degradation
- Polymer film growth
- Gas phase catalysis
- Electrocatalytic reduction of Nitrogen to ammonia
- Solid electrolyte interfaces in batteries
- Liquid oxidation
- Pyrolysis of heavy oils

## Updating RMS

RMS is a package that has been developned on Julia. Therefore, when updates occur for RMS, it is necessary to update RMS through the Julia package manager. To do so, you will need to follow these steps:

1. Activate the RMG-Py environment
  
   ```bash
   conda activate rmg_env
   ```

2. Activate the Julia REPL

   ```bash
   julia
   ```

3. Update the RMS package

    ```julia
    using Pkg
    Pkg.update(PackageSpec(name="ReactionMechanismSimulator",rev="main"))



## Running RMS in a Jupyter Notebook

See: https://julialang.github.io/IJulia.jl/stable/manual/running/

In short, you need to activate the `rmg_env`, enter Julia, and call the notebook. You can use these commands:

    rmge
    julia
    using IJulia; notebook(detached=true)
