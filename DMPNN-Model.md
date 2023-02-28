# DMPNN Model

DMPNN stands for Deep Message Passing Neural Network, and it is a type of neural network model used for modeling molecules in the field of computational chemistry and drug discovery.

DMPNN models are based on the idea of message passing, where information is propagated between nodes (representing atoms or molecules) in a graph. The nodes in the graph represent atoms, and the edges between them represent chemical bonds. The DMPNN model uses a series of message passing steps to update the features (or embeddings) of each atom based on its local chemical environment.

The updated atom features are then used to make predictions about the properties of the molecule, such as its activity against a target protein or its solubility. DMPNN models have shown to be effective in predicting the properties of molecules and have been used in a variety of drug discovery applications, including virtual screening and lead optimization.

![DMPNN Model from Article](https://miro.medium.com/max/728/1*IZFd3FKXyhAjsMuUtcz5DQ.png)

The input of the model comes from the featurisation of a SMILES. These features are:

- **Node_Features**: Node feature matrix with shape [num_nodes, num_node_features]
- **Edge_Index**: Graph connectivity in COO format with shape [2, num_edges]
- **Edge_Features**: Edge feature matrix with shape [num_edges, num_edge_features]
- **Global_Features**: Array of global molecular features

## Difference between DMPNN and Weave Model

One of the main differences between DMPNN and Weave is their approach to message passing. DMPNN uses a message passing scheme that updates the features of each atom based on its local chemical environment. In contrast, Weave uses a more complex message passing scheme that involves iterative graph refinement and feature augmentation. This approach allows Weave to capture more complex structural and topological information in the molecular graph.

Another difference between DMPNN and Weave is the way they handle the input molecular graphs. DMPNN uses a fixed-size graph representation, where the size of the input graph is fixed and does not depend on the size of the molecule. Weave, on the other hand, uses a dynamic graph representation that can handle variable-size graphs. This is important because molecules can have different sizes and complexities, and a dynamic graph representation can better capture this variation.

## DMPNN Featuriser

The [DMPNN Article](https://arxiv.org/pdf/1904.01561.pdf) describes the featurisation extracted values as follows:

![DMPNN Feats](https://miro.medium.com/max/444/1*O5h30AZ5KePR3fP2pLHpWA.png)

An example of one hot encoding of a molecule (a simplified version)

![dmpnn](https://miro.medium.com/max/543/1*D0zoo3SgwLrSdgh9EAvYIw.png)

### Example

Our SMILES for this example is  - `[C-]#[O+]`

![Carbon Monoxide](https://pubchem.ncbi.nlm.nih.gov/image/imgsrv.fcgi?cid=281&t=l)

#### MolFromSmiles

First the SMILES will need to be converted into RDKit.Mol

```python
from rdkit import Chem
from rdkit.Chem import rdmolfiles
from rdkit.Chem import rdmolops
from rdkit.Chem.rdchem import Mol

rxn = '[C-]#[O+]'

#User can determine if the original atom order is required.
if 'use_original_atom_order':
    mol = Chem.MolFromSmiles(rxn)
else:
    mol = Chem.MolFromSmiles(rxn)
    # SMILES is unique, so set a canonical order of atoms
    new_order = rdmolfiles.CanonicalRankAtoms(mol)
    mol = rdmolops.RenumberAtoms(mol, new_order)
```

#### Atom Features

There are several features to be extracted from the atoms in a molecule:

- Atomic Number
- Atom No. of Bonds
- Atom Formal Charge
- Atom Chirality
- Number of Hydrogens attached to the Atom
- Hybridisation of the Atom
- Determining if the Atom is in Aromatic Ring
- Mass of Atom

##### One-Hot Atomic Number

```python
# Atomic Number

# Using the rxn example, we will take the first atom, 'C'

atomic_num = mol.GetAtoms()[0].GetAtomicNum() # 6
allowable_set = [item for item in range(0,100)] # Only taking into account 100 atom numbers

# Creating a one-hot list that is empty (all are 0) that has the same len as the allowable set

one_hot = [0.0 for _ in range(allowable_set)]

# We have to subtract 1 from the atomic_num because in python, counting begins at 0 and there is no atomic number that is equal to 0
one_hot[allowable_set.index(atomic_num - 1)] = 1.0

# Output

[0.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0,... 0.0] #Len 100
```

##### One-Hot Atom No. of Bonds

```python
# Atom Degree - Number of bonds the atom is taking part in

atom_deg = mol.GetAtoms()[0].GetTotalDegree()
allowable_set = [item for item in range(0,6)]

# Create a one-hot list that is empty, that has the same len as the allowable set

one_hot = [0.0 for _ in range(allowable_set)]

one_hot[allowable_set.index(atom_deg)] = 1.0

# Output - 'C' only has one bond???
[0.0, 1.0, 0.0, 0.0, 0.0, 0.0]
```

##### One-Hot Atom Formal Charge

```python
# Atom Formal Charge

atom_charge = mol.GetAtoms()[0].GetFormalCharge()
allowable_set = [-2, -1, 0, 1, 2]

#Create one-hot list that is empty
one_hot = [0.0 for _ in range(allowable_set)]

one_hot[allowable_set.index(atom_charge)] = 1.0

# Output - 'C' in this instance has a -1 charge
[0.0, 1.0, 0.0, 0.0, 0.0]
```

##### One-Hot Atom Chirality Tag

```python
atom_chiral = mol.GetAtoms()[0].GetChiralTag()

#Unspecified, tetrahedral CW/CCW or Other
allowable_set = [0, 1, 2, 3]

one_hot = [0.0 for _ in range(allowable_set)]

one_hot[allowable_set.index(atom_chiral)] = 1.0
```

###### One-Hot Atom Total Num H's

```python
atom_hs = mol.GetAtoms()[0].GetTotalNumHs()

allowable_set = [0, 1, 2, 3, 4]

one_hot = [0.0 for _ in range(allowable_set)]

one_hot[allowable_set.index(atom_hs)] = 1.0

# Output - 'C' has 0
[1.0, 0.0, 0.0, 0.0, 0.0]
```

###### One-Hot Atom Hybridisation

```python
atom_hyb = mol.GetAtoms()[0].GetHybridization()

allowable_set = ['SP', 'SP2', 'SP3', 'SP3D', 'SP3D2']

one_hot = [0.0 for _ in range(allowable_set)]

one_hot[allowable_set.index(atom_hyb)] = 1.0

# Output - 'C' has 'SP'
[1.0, 0.0, 0.0, 0.0, 0.0]
```

###### One-Hot Atom Aromatic

```python
atom_aro = mol.GetAtoms()[0].GetIsAromatic()

# Since Aromatic is 'Yes' or 'No'

# Output - 'C' is No
float(atom_aro)
```

###### Atom Mass

```python
atom_mass = mol.GetAtoms()[0].GetMass()

# Output - 'C' is 12.01, and the article divides by 100
atom_mass = atom_mass * 0.01
atom_mass = [0.12011]
```

#### Bond Features

##### Bond Sequence

```python
# We will set the bonds as a read only sequence

bonds: Chem.rdchem._ROBondSeq = mol.GetBonds()
```

###### Bond Feature Dimensions

```python
bond_fdim: int = 14
```

###### Number of Bonds

```python
number_of_bonds: int = len(bonds) * 2

# Value is doubled due to reversal of the bonds

# Output - '[C-]#[O+]' There is a single bond and it is double
number_of_bonds = 2
```

###### Feature Bonds Set Up

```python
f_bonds: np.ndarray = np.empty((number_of_bonds, bond_fdim))

# Output - '[C-]#[O+]'
f_bonds.shape = (2, 14) #Return a new array of given shape and type, without initializing entries. np.empty() does not set the array values to zero, and may therefore be marginally faster. On the other hand, it requires the user to manually set all the values in the array, and should be used with caution. 
```

###### Constructing Bond Feature Function

We will need to create function that will get the bond type, and also the chirality of the bond. This is in line with what the article searches for.

[Reference for the BondStereo Naming](https://www.rdkit.org/docs/cppapi/classRDKit_1_1Bond.html#ae91dd8e72b495a48f46775c874882165)

```python

def b_Feats(bond, use_chirality=False, use_extended_chirality=True):
    bt = bond.GetBondType()
    bond_feats = [
        bt == Chem.rdchem.BondType.SINGLE, bt == Chem.rdchem.BondType.DOUBLE,
        bt == Chem.rdchem.BondType.TRIPLE, bt == Chem.rdchem.BondType.AROMATIC,
        bond.GetIsConjugated(),
        bond.IsInRing()
        ]
        
    list_of_bond_stereo = ['STEREONONE', 'STEREOANY', 'STEREOZ', 'STEREOE']

    if bond.GetStereo()not list_of_chiral:
        bond = list_of_bond_stereo[-1]
    bond_stereo = list(map(lambda s: str(bond.GetStereo()) == s, list_of_bond_stereo))
    bond_stereo = [int(feature) for feature in bond_stereo]

    bond_Feats = bond_feats + bond_stereo
```

One this has been completed, we then need to bring it together by using the f_bonds variable we created before

```python

def bond_features(bond: RDKitBond) -> Sequence[Union[bool, int, float]]:
    b_features = [0] + b_feats (bond, use_extended_chirality=True)

    return b_features

for index in range (0, number_of_bonds, 2):
    bond_id : int = index // 2
    bond_feature: np.ndarray = np.asarray(bond_features(bonds[bond_id]),
                                          dtype=float)
    f_bonds[index] = bond_feature #bond
    f_bonds[index + 1] = bond_feature #reverse bond
```

#### Bond (Edge) Index

```python
bonds = mol.GetBonds()
src = []
dest = []
for bond in bonds:
    # add edge list considering a directed graph
    start, end = bond.GetBeginAtomIdx(), bond.GetEndAtomIdx()
    src += [start, end]
    dest += [end, start]

bond_index = np.asarray([src, dest], dtype=int)
```

#### Feature Generators

Currently, the python package called `DeepChem` provides several feature generators. These are:

- `morgan` - also known as extended-connectivity fingerprints (ECFP), are a type of molecular fingerprinting method that encode molecular features into a bitstring. The method was introduced by Roger and coworkers in 2010 as an extension to the previously developed connectivity fingerprints (CFP).
- `morgan_count` - Similar to the aforementioned feature generator but the 'count-based' parameter is set as True. Thus, a value assigned to each bit in the fingerprint corresponds to the number of times the corresponding substructure is present in the molecule. In other words, if a given circular substructure is present n times in the molecule, the corresponding bit in the fingerprint will have a value of n. If the substructure is not present, the bit will have a value of 0.
- `RDKit Descriptors` - RDKit descriptors can be broadly classified into three categories: topological, geometric, and electronic. Topological descriptors are derived from the molecular graph, whereas geometric descriptors are based on the three-dimensional structure of the molecule. Electronic descriptors are derived from the electronic properties of the molecule, such as electrostatic potential and dipole moment
- `RDKit Descriptors Normalized` - RDKit descriptors can be normalized to a standard range or scale to ensure that they have similar numerical magnitudes and do not bias the results of a machine learning model. Normalization is a process of scaling the values of a descriptor to a specific range, typically between 0 and 1 or -1 and 1, based on the minimum and maximum values observed for that descriptor in a training database
