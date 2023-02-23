# Weave Model

In the Weave model, the molecular data is represented as a graph structure, where **nodes** represent atoms and **edges** represent bonds between atoms. The Weave model operates by iteratively updating the node and edge representations through multiple layers of neural networks. The node representations capture the chemical properties of the atoms, while the edge representations capture the chemical properties of the bonds.

At each layer of the Weave model, the node and edge representations are updated by applying a series of operations, including convolutional operations, pooling operations, and non-linear activation functions. The updated representations are then used to predict various properties of the molecule, such as its biological activity or toxicity.

A Weave Model requires a SMILES dataset that has been featurized in the form of the Weave Model inputs.

These inputs are:

- **Nodes**:  This refers to a matrix that represents the node features of the molecular graph. Each row of the matrix represents a node (i.e., an atom), and the columns represent the features of that atom (e.g., its atomic number, its hybridization state, etc.). The size of the matrix is typically denoted as (N, F), where N is the number of nodes in the graph and F is the number of features per node.
- **Pairs**:  This is a matrix that represents the indices of the node pairs in the molecular graph. Each row of the matrix contains two indices that correspond to the nodes that are connected by an edge in the graph. The size of the matrix is typically denoted as (P, 2), where P is the number of edges in the graph.
- **Num_Atoms**: This variable stores the number of nodes in the molecular graph, i.e., the number of atoms in the molecule.
- **N_Features**: This variable stores the number of features per node in the molecular graph.
- **Pair_Edges**:  This is a matrix that represents the edge features of the molecular graph. Each row of the matrix corresponds to an edge in the graph, and the columns represent the features of that edge (e.g., the bond type, the distance between the nodes, etc.). The size of the matrix is typically denoted as (P, F'), where F' is the number of features per edge.

[![Weave Model#gh-light-mode-only](https://storage.googleapis.com/wzukusers/user-29045707/images/59e4399c755cdQfRJJ7S/weave_d400.png#gh-light-mode-only)](https://storage.googleapis.com/wzukusers/user-29045707/images/59e4399c755cdQfRJJ7S/weave_d400.png#gh-light-mode-only)
[![Weave Model#gh-dark-mode-only](https://i.imgur.com/4wvYsr5.jpg#gh-dark-mode-only)](https://i.imgur.com/4wvYsr5.jpg#gh-dark-mode-only)

## Weave Featurization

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

#### Featurize Mol: Atom Features

For each atom in the SMILEs (or rxn as defined), their index and their features will be extracted.

```python
#idx and nodes extraction
idx_nodes = [(a.GetIdx(),a.atom_features(a) for a in mol.GetAtoms() )]
```

##### One Hot Encoding of Element

```python
### One Hot Encoding of Element ###

#Get a One Hot Encoding of the Atom. One Hot Encoding is representing a string as a binary value.

list_of_allowable_attoms = ['C','N','O','S','F','Si','P','Cl','Br','Mg','Na','Ca','Fe','As','Al','I','I','B','V','K','Tl','Yb','Sb','Sn','Ag','Pd','Co','Se','Ti','Zn','H','Li','Ge','Cu','Au','Ni','Cd','In','Mn','Zr','Cr','Pt','Hg','Pb','Unknown']

#Check if the atom is in the allowable set and if not, set it as Unknown. Then, return a 1D array []

if a.GetSymbol() not list_of_allowable_set:
    a = list_of_allowable_set[-1]
return list(map(lambda s: a.GetSymbol() == s, list_of_allowable_set))

# If we are using the rxn variable, then 'C' will be the first then OUTPUT

[True, False, False, False, False... , False] #<-- Len is 45
[1, 0, 0, 0, 0... , 0] #<-- Representation
```

##### One Hot Encoding of Element Degree

```python
list_of_allowable_degrees =  [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

if a.GetDegree() not in list_allowable_degrees:
    raise ValueError("input {0} not in allowable set{1}:".format(
        a.GetDegree(), list_of_allowable_degrees))
return list(map(lambda s: a.GetDegree() == s , list_of_allowable_degrees))

# If we are using the rxn variable, then 'C' has a degree of 1  will be the second in the OUTPUT

[False, True, False, False, False... , False] #<-- Len is 11
[0, 1, 0 , 0, 0... , 0] #<-- Representation
```

##### One Hot Encoding of Implicit Valence

```python
list_of_allowable_imp_val = [0, 1, 2, 3, 4, 5, 6]

if a.GetImplicitValence() not list_of_allowable_set:
    a = list_of_allowable_set[-1]
return list(map(lambda s: a.GetImplicitValence() == s, list_of_allowable_set))

# If we are using the rxn variable, then 'C' has an implicit valence of 0

#Output
[True, False, False, False... , False] # <-- Len is 7
[1, 0, 0, 0... , 0] # <-- Representation

```

##### One Hot Encoding of Formal Charge & Num Radical Electrons

```python
[a.GetFormalCharge(), a.GetNumRadicalElectrons]

# If we are using the rxn varaible, then the atom 'C' has Formal Charge of -1, and 0 Radical Electrons

# The number of valence electrons an atom can have is determined by its position in the periodic table, but the formal charge of an atom in a molecule is determined by its bonding arrangement with other atoms in that molecule. The formal charge of an atom is calculated by subtracting the number of lone pair electrons and half of the shared electrons from the number of valence electrons an atom has.

#Therefore, the absolute value of the formal charge of an atom is limited by the number of valence electrons it has. For example, for an atom with n valence electrons, the lowest possible formal charge it can have is -n, and the highest possible formal charge it can have is n.

#In the case of a main group element, the maximum number of valence electrons an atom can have is 8, which occurs for elements in group 18. Therefore, the highest possible absolute value for the formal charge of an atom in a molecule would be 8. It's important to note that a formal charge of -8 would only be possible if the atom had 16 lone pair electrons and no shared electrons, which is a highly unlikely bonding arrangement.

#So why not [-8, -7, -6, -5, -4, -3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7 ,8]?

#Output
[-1, 0]
```

##### One Hot Encoding of Hybridization Type

```python
hybridization_set = [Chem.rdchem.HybridizationType.SP, Chem.rdchem.HybridizationType.SP2,Chem.rdchem.HybridizationType.SP3, Chem.rdchem.HybridizationType.SP3D,Chem.rdchem.HybridizationType.SP3D2]

if a.GetHybridization() not hybridization_set:
    a = hybridization_set[-1]
return list(map(lambda s: a.GetHybridization == s, hybridization_set))

# If we are using the rxn variable, then 'C' has a hybridization of 'SP'

#Output
[True, False, False, False, False, False]
[1, 0, 0, 0, 0 , 0]
```

##### One Hode Encoding of Hs

Not always required, but H's can also be one hot encoded if desired

```python
list_of_hs = [0, 1, 2, 3 ,4]

if a.GetTotalNumHs() not list_of_hs:
    a = list_of_hs[-1]
return list(map(lambda s: a.GetTotalNumHs() == s, list_of_hs))

# If we are using the rxn variable, then 'C' has 0 total num of Hs

# Output
[False, False, False, False, False]
[0 , 0, 0, 0, 0]
```

##### One Hot Encoding Chirality

Also not required, but can be one hot encoded if desired.

The R / S system is an important nomenclature system for denoting enantiomers. This approach labels each chiral center R or S according to a system by which its substituents are each assigned a priority, according to the Cahn–Ingold–Prelog priority rules (CIP), based on atomic number.

```python
list_of_chiral = ['R', 'S']

try:
    if a.GetProp('_CIPCode') not list_of_chiral:
        a = list_of_chiral[-1]
    return list(map(lambda s: a.a.GetProp('_CIPCode') == s, list_of_chiral)) + [atom.HasProp('_ChiralityPossible')]
except:
    [False, False] + [a.HasProp('_ChiralityPossible')]
```

##### Result

If 'chirality' was not inlcuded, then you should have an output like so with an array list for each atom being 75 len:

```python
[(0, array([ 1,  0,  0,  ...,  0,  0])), (1, array([0, 0, 1, 0, 0... 0, 0, 0]))] #<- Len of each array list is 75
```

However, if chiralty was included then the array list of each atom will be 79.

> **Note:** Extract the nodes only and np.vstack() them

#### Featurize: Bonds

A map of the bonds should first be created

```python

bond_feat_map = {}

for bond in mol.GetBonds():
    bond_feat_map[tuple(sorted([bond.GetBeginAtomIdx(), bond.GetEndAtomIdx()]))] = bond_features(bond)
# Here, the instantiated bond_feat_map will have keys set by the index of the atom that the focussed atom is bonded to.

# Using the rxn SMILES example, mol.GetBonds()[0] will be for the first (and only bond) and the Being and End Atom Idx that the bond is connected to is 0 (C) and (1) O
```

##### Bond Features

```python
# Will need to get the Bond Type and then an encoding of it

bt = bond.GetBondType()
bond_feats = [
    bt == Chem.rdchem.BondType.SINGLE, 
    bt == Chem.rdchem.BondType.DOUBLE,
    bt == Chem.rdchem.BondType.TRIPLE, 
    bt == Chem.rdchem.BondType.AROMATIC,
    bond.GetIsConjugated(),
    bond.IsInRing()
    ]

# If we are using the first bond from the rxn, then the bond tupe is 'TRIPLE', thus output

#Output

[False, False, True, False, False, False]
```

If `use_chirality` is considered, then it should also be considred

[Reference for the BondStereo Naming](https://www.rdkit.org/docs/cppapi/classRDKit_1_1Bond.html#ae91dd8e72b495a48f46775c874882165)

```python
list_of_bond_stereo = ['STEREONONE', 'STEREOANY', 'STEREOZ', 'STEREOE']

if bond.GetStereo()not list_of_chiral:
    bond = list_of_bond_stereo[-1]
return list(map(lambda s: bond.GetStereo() == s, list_of_bond_stereo))
```

```python
# Resulting bond_features_map

bond_features_map = {(0, 1): array([False, False, True, False, False, False])}
```

###### Canonical Adjacency List

In graph theory, an adjacency list is a data structure that represents the connections between nodes in a graph. In the context of molecules, a canonical adjacency list is a way of representing the bonds between atoms in a molecule using a list of pairs

```python
bond_adj_list = [[] for mol_id in range(len(nodes))]

# Output from rxn
bond_adj_list = [[], []]

for bond in bond_feature_map.keys():
    bond_adj_list[bond[0]].append(bond[1])
    bond_adj_list[bond[1]].append(bond[0])

bond_adj_list = [[1], [0]] 
```

##### Pair Features

Pair features could be pairs of atoms which aren't necessarily bonded to one another.

This section requires:

```python
mol: RDKit Mol

bond_feat_map: dict

bond_adj_list: List of atom indicies that atom 'i' shares a bond with. The list is symmetrical, so if 'j in bond_adj_list[i]' then 'i in bond_adj_list[j]'

bt_len: The number of different bond types to consider

graph_distance: True or False. If True, graph distance between molecules will be utilised. Else, use euclidean distance.

max_par_distance: Integer or None. It will determin the maximum graph distance at which paor features are computed. For example, if max_pair_distance = 2, then pair features are computed only for atoms at most graph distance 2 apart. If None, all pairs are considered.
```

> **Graph Distance:** Graph distance refers to the number of edges that must be traversed in a graph to go from one vertex (node) to another vertex. In other words, the graph distance between two vertices is the length of the shortest path that connects them.
>
> Think of a graph as a collection of dots (vertices) connected by lines (edges). The distance between two vertices is the number of edges you need to cross to get from one vertex to another. For example, if you have a graph with vertices A, B, and C, and edges connecting A to B, B to C, and A to C, then the distance between A and C is 1 because you can go directly from A to C along a single edge.
>
>If there were no direct edge between A and C, then you could go from A to B along one edge and then from B to C along another edge, giving a distance of 2.
>
>In a weighted graph, the edges have different weights or costs associated with them. For example, the edges could represent the distance between two cities, and the weights could be the actual distances between them. In this case, the distance between two vertices is the sum of the weights along the shortest path between them.
> ![Imgur](https://i.imgur.com/w4m7LNR.jpg)

```python
graph_distance = True

max_distance = 7 #Based on the Weave Model paper

N = mol.GetNumAtoms() #Will be 2 due to the rxn example
```

##### Max Pair Distance

```python
"""
  This helper method is used to find atoms which are within max_pair_distance
  graph_distance of one another. This is done by using the fact that the
  powers of an adjacency matrix encode path connectivity information. In
  particular, if `adj` is the adjacency matrix, then `adj**k` has a nonzero
  value at `(i, j)` if and only if there exists a path of graph distance `k`
  between `i` and `j`. To find all atoms within `max_pair_distance` of each
  other, we can compute the adjacency matrix powers `[adj, adj**2,
  ...,adj**max_pair_distance]` and find pairs which are nonzero in any of
  these matrices. Since adjacency matrices and their powers are positive
  numbers, this is simply the nonzero elements of `adj + adj**2 + ... +
  adj**max_pair_distance`.
"""

#In this instance, with N=2, the maximum_pair_distance will be 2.

adj = rdmolops.GetAdjacencyMatrix(mol)
# Output
adj = np.array([[0,1],
                [1,0]])

sum_adj = np.eye(N)
# Output
sum_adj = np.array([[1,0],
                    [0,1]]) 

for i in range(max_pair_distance):
    #Increment by 1 since we do not want 0-indexing
    power = 1 + i
    sum_adj += np.linalg.matrix_power(adj, power)

# At i = 0
sum_adj = np.array([[1,1],
                    [1,1]])

# At i = 1
sum_adj = np.array([[2,1],
                    [1,2]]) 

nonzero_locs = np.where(sum_adj != 0)
# Output
nonzero_locs = tuple(np.array([0, 0, 1, 1]),
                     np.array([0, 1, 0, 1]))
# As we can see, at (0,0) there is a non-zero value, at (0, 1) there is a non-zero value, at (1, 0) there is a non-zero value, at (1, 1) there is a non-zero value

num_pairs = len(nonzero_locs[0])
num_pairs = 4

# Create a matrix with the shape of (2, num_pairs)
pair_edges = np.reshape(np.array(list(zip(nonzero_locs))),(2, num_pairs))
# Output
pair_edges = np.array([[0, 0, 1, 1],
                      [0, 1, 0, 1]])
```

```python
num_pairs = pair_edges.shape[1]
N_edges = pair_edges.shape[1]

features = np.zeros((N_edges, bt_len + max_distance + 1))
features.shape == (4, 14) #bt_len is 6, max_distance is 7
```

##### Mapping of Bond Features

```python
mapping = {}

for n in range(N_edges):
    a1, a2, = pair_edges[:, n]
    mapping[int(a1), int(a2)] = n

# Continuing with our example mol, rxn:

# n = 0
a1 = 0
a2 = 0
mapping = {(0,0): 0}

# n = 1
a1 = 0
a2 = 1
mapping = {(0,0): 0, (0, 1): 1}

# n = 2
a1 = 1
a2 = 0
mapping = {(0,0): 0, (0, 1): 1, (1, 0): 2}

# n = 3
a1 = 1
a2 = 1
mapping = {(0,0): 0, (0, 1): 1, (1, 0): 2, (1, 1): 3}
```

Once we have the mapping, we then to fill in the features array we created before.

```python
num_atoms = mol.GetNumAtoms() # num_atoms = 2 due to the example
rings = mol.GetRingInfo().AtomRings() # empty list due to no rings

for a1 in range(num_atoms):
    for a2 in bond_adj_list[a1]:
        #First bt_len features are bond features
        if (a1, a2) in mapping:
            n = mapping[(a1, a2)]
        features[n:, :bt_len] = np.asarray(bond_feat_map[tuple(sorted((a1, a2)))], dtype=float)
## for the 1st iteration
## a1 = 0 
## a2 = 1, because bond_adj_list = [[1], [0]]
## n = 1, because mapping[(0, 1)] = 1
## bt_len = 6
## features[1, :6] -> np.array([0, 0, 0, 0, 0, 0, 0])
## np.asarray(bond_feat_map[tuple(sorted((a1, a2)))], dtype=float) -> np.array([0, 0, 1, 0, 0, 0])

    for ring in rings:
        if a1 in ring:
            if a2 in ring:
                if (a1, a2) in mapping:
                    n = mapping[(a1, a2)]
                # `bt_len`-th feature is if the pair of atoms are in the same ring
                if a2 == a1:
                    features[n, bt_len] = 0
                else:
                    features[n, bt_len] = 1
## Nothing will happen as there is no ring
```

During the loop of `for a1 in range(num_atoms):`

```python
# Compute the distances from provided atom

distance = np.zeros((num_atoms, max_distance))
radial = 0
# atoms 'radial' is bonds away from 'a1'
adj_list = set(bond_adj_list[a1])
all_list = set([a1])

while radial < max_distance:
    distance[list(adj_list), radial] = 1
    all_list.update(adj_list)
     # find atoms `radial`+1 bonds away
    next_adj = set()
    for adj in adj_list:
        next_adj.update(bond_adj_list[adj])
    adj_list = next_adj - all_list
    radial = radial + 1

# Referring to the rxn
distance = np.array([[0, 0, 0, 0, 0, 0, 0],
                     [1, 0, 0, 0, 0, 0, 0]])
```

Returning back to the loop, `for a1 in range(num_atoms):`

```python
if graph_distance:
    distance = #Previous code block
    for a2 in range(num_atoms):
        if (a1, a2) in mapping:
            n = mapping[a1, a2]
            features[n, bt_len + 1:] = distance[a2]

# Referring to the rxn example
distance = np.array([[0, 0, 0, 0, 0, 0, 0],
                     [1, 0, 0, 0, 0, 0, 0]])

#at a2 = 0 iteration
(a1, a2) = (0, 0)
n = 0
features [0, 6 + 1:] = np.array([0, 0, 0, 0, 0, 0, 0])
#at a2 = 1 iteration
(a1, a2) = (0, 1)
n = 1
features [1, 6 + 1:] = np.array([1, 0, 0, 0, 0, 0, 0])
```

After completing the features filling loop, the two main variables will be:

```python
features = np.array([[0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0.],
                     [0., 0., 1., 0., 0., 0., 0., 1., 0., 0., 0., 0., 0., 0.],
                     [0., 0., 1., 0., 0., 0., 0., 1., 0., 0., 0., 0., 0., 0.]
                     [0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0.]
                    ])
pair_edges = np.array([[0, 0, 1, 1],
                       [0, 1, 0, 1]])
```
