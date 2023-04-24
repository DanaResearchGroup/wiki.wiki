# Reaction Mechanism Simulator (RMS)

## Introduction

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
