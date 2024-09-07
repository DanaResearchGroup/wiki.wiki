# Introduction to Multireference Methods in Quantum Chemistry

Multireference methods are essential in quantum chemistry for describing systems where a single reference wavefunction is inadequate.
Such systems often exhibit **static correlation**, where multiple electronic configurations are required to describe the electronic structure.
This situation arises in cases like:
- **Bond dissociation** or formation.
- **Transition states**.
- **Open-shell species**.
- **Molecules with near-degenerate orbitals**.

In contrast, **single-reference methods** like **Coupled Cluster (CC)** and **Møller-Plesset perturbation theory (MPn)** assume that the system can be accurately described by small corrections to a single reference wavefunction, typically a **Slater determinant** from **Hartree-Fock (HF)** theory.
These methods are highly effective when the reference determinant dominates the electronic wavefunction (for closed-shell ground states or weakly correlated systems).


## Single-Reference vs. Multireference Methods

### Single-Reference Methods
In **single-reference methods**, like **Coupled Cluster ([CC](https://en.wikipedia.org/wiki/Coupled_cluster))**, **Configuration Interaction ([CI](https://en.wikipedia.org/wiki/Configuration_interaction))** or **Møller-Plesset perturbation theory ([MPn](https://en.wikipedia.org/wiki/M%C3%B8ller%E2%80%93Plesset_perturbation_theory))**, a **reference wavefunction** is chosen, typically a single [Slater determinant](https://en.wikipedia.org/wiki/Slater_determinant).
This wavefunction describes most of the electronic configuration well, and electron correlation effects are treated as small corrections (excitations) around this single reference. For example:

- **CCSD(T)**: id a CC method that treats single (S) and double (D) excitations and adds estimated perturbative triples (T) excitations to correct for higher-order correlation effects.
- **CISD**: is a CI method that treats single (S) and double (D) excitations.

These methods work best for systems where the electronic wavefunction is dominated by a single configuration.
However, they may fail (give large errors in energy) when the system has near-degenerate orbitals, as they rely on perturbative corrections from a single reference.

**Note:** CI methods are not size extensive (computing two molecules seperately is not the same as computing them together) which CC methods are size extensive. Size extensivity is a critical feature of quantum chemistry methods, ensuring that energies scale correctly with system size.

## Multireference Methods
In **multireference methods**, the electronic wavefunction is built from several important configurations, determined by the **active space**.

### The Concept of a Reference
The "reference" in quantum chemistry refers to the starting wavefunction around which electron correlation is introduced.
In single-reference methods, this is a single Slater determinant (typically as used in Hartree-Fock).
In multireference methods, the reference is a combination of multiple Slater determinants, usually derived from the most important orbitals (from the **active space**) of the system. 

## Common Multireference Methods

Multireference methods address the limitations of single-reference approaches by explicitly accounting for multiple important electronic configurations (references). Some of the most widely used multireference methods include:

- [CASSCF](https://en.wikipedia.org/wiki/Multi-configurational_self-consistent_field) (Complete Active Space Self-Consistent Field): This is often the starting point for multireference calculations. CASSCF allows for the exact treatment of static correlation by optimizing the wavefunction within a predefined active space of orbitals. However, it does not account for dynamic electron correlation (short-range electron correlation), which is where post-CASSCF methods come in.

- [MRCI](https://en.wikipedia.org/wiki/Multireference_configuration_interaction) (Multi-Reference Configuration Interaction): MRCI is a powerful method for treating both static and dynamic correlation. In MRCI, the wavefunction is expanded beyond the active space to include excitations from a multi-configurational reference. It systematically improves upon CASSCF by including single and double excitations from the reference configurations. Note: MRCI should be run after a CASSCF computation (i.e., should be run with pre-computed CASSCF orbitals). MRCI is not size-extensive. The Davidson (Q) correction assists but does not compensate completely for the lack of size extensitivy.

- [CASPT2](https://en.wikipedia.org/wiki/Complete_active_space_perturbation_theory) (Complete Active Space Perturbation Theory 2nd Order): CASPT2 builds on the CASSCF reference as well, and it applies second-order perturbation theory to account for dynamic electron correlation. It’s useful for capturing both static and dynamic correlation but can become computationally expensive for larger systems. CASPT2 should be size-extensive.

## Identifying when a multireference treatment should be used

We should begin with a regular CC sp job (ARC automatically spawns a CCSD/cc-pVDZ sp job before a multireference computation).
From this CC job we get the T1 diagnostic coefficient (see [Lee1989CCT1](https://doi.org/10.1002/qua.560360824), [Lee1995CC](https://doi.org/10.1007/978-94-011-0193-6_2), and [Jayatilaka1993CC](https://doi.org/10.1063/1.464352)).
In Molpro it is the last report (there are two) that looks like this:

     Norm of t1 vector:      0.05490534      S-energy:    -0.00351044      T1 diagnostic:  0.00760106
                                                                           D1 diagnostic:  0.01171660
                                                                           D2 diagnostic:  0.14046839 (internal)

In this case (for `NH2`), the T1 value is 0.008 (rounded from 0.0076). Here's another example:

     Norm of t1 vector:      0.19790857      S-energy:    -0.00493099      T1 diagnostic:  0.03726176
                                                                           D1 diagnostic:  0.12802999
                                                                           D2 diagnostic:  0.15249892 (internal)

In this case (for `HO2`), the T1 value is 0.037.
It is customary to consider any species/TS with a T1 value higher than 0.018 as possibly requiring multireference treatment, and if the value is above 0.020, then most likely that a multireference treatment is necessary.
This is not written in stone, and some researchers use different threshold values.


## Determining the active space

The active space is the number of electrons that are considered for the exitation/perturbation and the number of orbitals in which these electrons can be excited/perturbed.
The notation of the active space (e.g., in publications) is `(xe, yo)`, specifying the number of electrons (`x`) and number of orbitals (`y`) that are "active".
For example: `(4e, 2o)` means that 4 electrons and 2 orbitals are considered active.
If the system is not too large, a rule of thumb for choosing the number of active electrons is the total number of electrons minus the core electrons (i.e., the S orbital electrons which are 2 electrons per C/O/N atoms).
In other words, we only choose the **valence orbitals**.
Understanding how to pick an appropriate active space is crucial for obtaining accurate results.

### The Active Space Concept

In a CASSCF calculation:

- **Active Orbitals**: These are the orbitals where electron correlation is important and needs to be treated explicitly. You allow electrons to move between these orbitals, which introduces the necessary flexibility for multi-reference wavefunctions.
- **Inactive (Closed) Orbitals**: These orbitals are fully occupied (doubly occupied) and are not part of the electron correlation treatment.
- **Virtual (Empty) Orbitals**: These are unoccupied orbitals and typically remain inactive, though electrons can be excited into them in dynamic correlation treatments like CASPT2.

### A Simple Example For a Nitrogen Atom:

A nitrogen atom in a triplet state (multiplicity=4) has 7 electrons in its ground state in the configuration: 1s² 2s² 2p³.
There are 2 core electrons in the 1s core orbital, which we will not turn active.
There are 2 lone pair electrons  in the 2s orbital. No need to turn these active as well.
There are 3 unpaired electrons (radicals) in the three 2p orbitals.
Therefore, the **2p orbitals** (px, py, pz) are the key orbitals for describing the triplet state and correlation.
Thus, a reasonable **active space** would include the three 2p orbitals (px, py, pz), which are the highest-energy occupied orbitals, and 3 electrons in these orbitals.
This leads to an active space of **(3e, 3o)**, meaning 3 electrons distributed over 3 orbitals (the three 2p orbitals).


### General Guidelines for Choosing an Active Space
- **Small molecules (like atoms or diatomics)**: Focus on the highest occupied valence orbitals (e.g., 2p orbitals for nitrogen, 2s/2p for carbon).
- **Bond breaking/reactions**: Include all orbitals that are involved in breaking/forming bonds.
- **Excited states**: Include orbitals involved in excitations (e.g., from HOMO to LUMO).

### ESS that support multireferecne computations

In our group we primarily use **Molpro** and **Orca** for multireferecne computations.

### How Molpro Understands the Active Space
In Molpro, you specify the active space in the **CASSCF section** using keywords like `occ`, `closed`, and `active`.
These correspond to the number of occupied orbitals, closed (doubly occupied) orbitals, and active orbitals, respectively.
See [docs here](https://www.molpro.net/manual/doku.php?id=the_mcscf_program_multi).

- **occ**: The occupied orbitals, referring to all orbitals that may be occupied in any configuration (does not care whether they are doubly occupied or less than that).
- **closed**: Doubly occupied orbitals in all configurations. This means that `occ` - `closed` = the number of **active** orbitals (the number of active orbitals are not directly specified, they are derived from `occ` and `closed`).
- **frozen** (use for CASSCF, not for MRCI): Similar to `closed`, but these orbitals are not further optimized (their MO coefficients will be kept fixed). Used in CASSCF, not in MRCI (since MRCI does not optimize orbitals anyway).
- **core** (use for MRCI, not CASSCF): Similar to `closed`, but excitations in MRCI are only considered from `closed`, not from `core`. In other words: `closed` orbitals are only doubly occupied in the reference space but may have different occupations in the external configurations, while `core` orbitals are doubly occupied in both, the reference space and external configurations.

Note: `occ` includes all `closed` orbitals. Thus we always have `core`/`frozen` <= `closed` <= `occ` <= total number of orbitals.


The figure below ([source](https://chemistry.stackexchange.com/questions/103083/molpro-simple-explanation-of-occ-core-frozen-and-closed-orbitals)) shows the MRCI case. The curved arrows to the left indicate considered (black) and neglected (red) external excitations into the virtual orbital space.
For CASSCF, replace `core` with `frozen`.
The picture shows only excitations into the virtual space. But in principle you could also have excitations from closed to active orbitals.

![1Onre](https://github.com/user-attachments/assets/77ad6863-4bc3-4e72-89f6-eb32fb0f045a)


For example, if you specify `occ=5`, `closed=2`, you'll get 3 active electrons for a nitrogen atom:
- You are saying that there are 5 occupied orbitals in total.
- Out of these, 2 orbitals (the 1s² and 2s² orbitals) are **doubly occupied** and not included in the active space.
- The remaining 3 orbitals (the 2p orbitals) are in the active space. We don't specify this explicitly, it is derived from the total number of electrons and the `occ`, `closed` definitions.

Here’s an example for a Molpro input file a nitrogen atom, showing only the CASSCF part (below are examples of complete input files):
```bash
{casscf;
 wf,spin=3,charge=0;
 occ,2,1,1,0,1,0,0,0;       ! 5 orbitals in total are relevant (1s, 2s, 2px, 2py, 2pz)
 closed,1,0,0,0,0,0,0,0;    ! 2 orbitals are closed (1s², 2s²)
 state,1;                   ! specify the ground state (not an excited state)
}
```

This active space will allow the 3 electrons to move between the 3 2p orbitals, providing a proper multireference description of the high-spin nitrogen atom.

The `occ` and `closed` specification is derived from the orbitals determined by Molpro from a CC computation.
For a nitrogen atom, Molpro specifies:

     Number of core orbitals:           1 (   1   0   0   0   0   0   0   0 )
     Number of closed-shell orbitals:   1 (   1   0   0   0   0   0   0   0 )
     Number of active  orbitals:        3 (   0   1   1   0   1   0   0   0 )
     Number of external orbitals:      41 (   9   7   7   3   7   3   3   2 )

in the D2h symmetry of N (also determined by Molpro, e.g., reported as `Point group  D2h `) there are 8 irreducible representations (irreps).
The occupied orbitals are the sum of the core, closed and active orbitals, so we get `occ,2,1,1,0,1,0,0,0;`.
The closed orbitals are simply derived from the above CC output: `closed,1,0,0,0,0,0,0,0;`.

A CASSCF calculation for N converged, but a CASPT2 computation didn't. A close look is needed. We can see that Molpro reports the following orbital occupancy from a CC computation:


      NATURAL ORBITALS 
      ================
    
      Orbital  Occupation    Energy    Cen Mu Typ  Coefficients
        1.1     2.00000   -15.62112     1  1  s    0.99933
        2.1     1.99369    -0.94587     1  2  s    0.98422
        3.1     0.00631     0.74196     1  2  s   -1.63732    1  3  s   -0.30676    1  4  s    1.92224
        1.2     1.00000    -0.17848     1  1  px   1.00899
        1.3     1.00000    -0.17848     1  1  py   1.00899
        1.5     1.00000    -0.17848     1  1  pz   1.00899

This means that orbital 1.1 (1s) is doubly occupied, orbital 2.1 (2s) is nearly doubly occupied, orbital 3.1 has a minor occupancy but needs to be considered, and orbitals 1.2, 1.3, and 1.5 (px, py, pz) are each occupied with a single electron. Overall, we should consider 6, not 5, occupied orbitals.
We should therefore add another occupied orbital.
We will add 1 orbital to the Ag​ irrep (the first symmetry) because it often contains core or valence orbitals (like the nitrogen 2s or 2p orbitals), and expanding the active space in this irrep provides more flexibility for electron correlation in a quartet state.

This would be the correct input file for a CASPT2 (RS2c) computation in Molpro for a nitrogen atom:

    ***,N
    memory,Total=8907,m;
    
    geometry={angstrom;
    N       0.00000000    0.00000000    0.00000000}
    
    gprint,orbitals;
    
    basis=aug-cc-pvtz
    
    int;
    
    {hf;
     maxit,999;
     wf,spin=3,charge=0;}
    
    {mp2;
     wf,spin=3,charge=0;}
    
    {casscf;
     maxit,999;
     wf,spin=3,charge=0;
     occ,3,1,1,0,1,0,0,0;
     closed,1,0,0,0,0,0,0,0;
     state,1;
    }

    {rs2c;
     maxit,999;
     wf,spin=3,charge=0;
    }
    
    ---;


