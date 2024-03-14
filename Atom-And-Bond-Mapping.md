
# Atom and Bond Mapping

A rule set for generating concatenated feature vector and mappings.

## Example

Let's say you have a molecule Butane:

Smiles: CCCC

<blockquote class="imgur-embed-pub" lang="en" data-id="bgFTRpN" data-context="false" ><a href="//imgur.com/bgFTRpN"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

Here there are 4 atoms (nodes) and 3 bonds (edges).

However, we must consider that bond traversing includes forwards and backwards, thus there are ***6*** bonds to be considered.

Annotating them in regards to the python package DeepChem, the annotation would be as follows for the nodes:

<blockquote class="imgur-embed-pub" lang="en" data-id="mMKwQ2G" data-context="false" ><a href="//imgur.com/mMKwQ2G"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

As you can see, a linear direction is assumed, and the first node is 0. The second node will be the max number of nodes, therefore 3 in this case (assuming counting starts at 0 [Python indexes at 0]). Then node after this will begin from 1, and then the subsequent node is 2.

So therefore the node mapping can be represented as a feature vector

```math
\begin{bmatrix} C0 \\ C3 \\ C1 \\ C2 \end{bmatrix}
```

Now, let the bonds between each atom be represented like so:

- C0 -> C3 = ('B[03]') 

- C3 -> C0 = ('B[30]')


As you can see, the forward and reverse of a bond are considered 2 different bonds. Hence, by considering the same for all atoms, the total number of bonds is 6

- B[03] => B0

- B[30] => B1

- B[31] => B2

- B[13] => B3

- B[12] => B4

- B[21] => B5

Hence, the respective bond features are vb0, vb1, vb2, vb3, vb4 and vb5.

(**Note**: vb0 = vb1, vb2 = vb3 and vb4 = vb5)

### Variables

#### v_ini_atoms_bonds

If we were to have a varaible `v_ini_atoms_bonds`, it would be the concatenation feature vector which contains the concatenation of initial atom and bond features


```
        B0
'C0' --------> 'C3', concat feature = v0 + vb0
```

Hence:

```v_ini_atoms_bonds
                        B0        B1        B2        B3        B4        B5
v_ini_atoms_bonds = [v0 + vb0, v1 + vb1, v2 + vb2, v3 + vb3, v4 + vb4, v5 + vb6, v(-1)]

(*Note*: v(-1) is a zero array of the same size as other concatenated features - We will use this as padding)
```

#### atom_to_incoming_bonds

This variable is the mapping from atom index to list of indices of incoming bonds. We will have an array that is [2,6], where there are two rows, [Source, Target] and six columns, as there are 6 bond directions.

```atom_to_incoming_bonds
[Source] = [0, 3 ,3 ,1 ,1, 2]
[Target] = [3, 0, 1, 3, 2, 1]
```

Now, to traverse this to the get the list of ***INCOMING*** bond indicies to an atom, we need to loop through the target array to find where the node is equal to the target value.

```traversal_loop
Create a list:  
    atom_to_bond = []

Iteration 1 ------------------------

Starting at node (atom) ---> 0

[Target] = [False, True, False, False, False, False]

Therefore, atom_to_bond[0] = [1] <--- That is the index where it is True in the target array

Iteration 2 -------------------------

Next, node (atom) ---> 1

[Target] = [False, False, True, False, False, True]

Therefore, atom_to_bond[1] = [2, 5] <--- As you can see, there are two indexes that share the atom node as a target

At this moment, atom_to_bond = [[1], [2, 5]]

Iteration 3 -------------------------

Next, node (atom) ---> 2

[Target] = [False, False, False, False, True, False]

Therefore, atom_to_bond[2] = [4]

At this moment, atom_to_bond = [[1], [2, 5], [4]]

Iteration 4 -------------------------

Next, node (atom) ---> 3

[Target] = [True, False, False, True, False, False]

Therefore, atom_to_bond[3] = [0, 3]

Finally, atom_to_bond = [[1], [2, 5], [4], [0, 3]]


```

```math
atom\_to\_bond = \begin{bmatrix} \begin{bmatrix} 1 \end{bmatrix} \\ \begin{bmatrix} 2, \ 5\end{bmatrix}  \\ 4 \\ \begin{bmatrix} 0, \ 3 \end{bmatrix} \end{bmatrix}
```

The next step is to fill out the single arrays, like [1] and [4], so that they are equal to the other arrays in regards to incoming bonds.

We know that the maximum number of bonds that can received is 2. So in order to fill in the missing connections, we will be appending -1 to fill remaining space at each atom indices.

```atom_to_bond_adjust

atom_to_bond = [[1], [2, 5], [4], [0, 3]]

Iteration 1--------------------------

At node (atom) ---> 0

atom_to_bonds[0] + [-1] * (max_num_bond_connections - len(atom_to_bonds[0]))
atom_to_bonds[0] = [1, -1]

Iteration 2--------------------------

At node (atom) ---> 1

atom_to_bonds[1] + [-1] * (max_num_bond_connections - len(atom_to_bonds[1]))
atom_to_bonds[1] = [2, 5]

Iteration 3--------------------------

At node (atom) ---> 2

atom_to_bonds[2] + [-1] * (max_num_bond_connections - len(atom_to_bonds[2]))
atom_to_bonds[1] = [4, -1]

Iteration 4--------------------------

At node (atom) ---> 3

atom_to_bonds[3] + [-1] * (max_num_bond_connections - len(atom_to_bonds[3]))
atom_to_bonds[1] = [0, 3]

-------------------------------------
Therefore:

atom_to_bond = [[1, -1], [2, 5], [4, -1], [0, 3]]
```

```math
atom\_to\_bond = \begin{bmatrix} 
    \begin{bmatrix} 1,\ -1 \end{bmatrix} \\ 
    \begin{bmatrix} 2,\ 5\end{bmatrix}  \\ 
    \begin{bmatrix} 4,\ -1 \end{bmatrix} \\ 
    \begin{bmatrix} 0,\ 3 \end{bmatrix} 
\end{bmatrix}
```

#### mapping

Now we need to map atom_to_bond to the source array we defined earlier.

```source
[Source] = [0, 3, 3, 1, 1, 2]
```

```mapping
[Source][0] = [0] ---> [1, -1]

[Source][1] = [3] ---> [0, 3]

[Source][2] = [3] ---> [0, 3]

[Source][3] = [1] ---> [2, 5]

[Source][4] = [1] ---> [2, 5]

[Source][5] = [2] ---> [4, -1]
```

```math
mapping = \begin{bmatrix} 
    \begin{bmatrix} 1,\ -1\end{bmatrix}\\ 
    \begin{bmatrix} 0,\ 3\end{bmatrix}\\ 
    \begin{bmatrix} 0,\ 3\end{bmatrix}\\ 
    \begin{bmatrix} 2,\ 5\end{bmatrix}\\
    \begin{bmatrix} 2,\ 5\end{bmatrix}\\
    \begin{bmatrix} 4,\ -1\end{bmatrix}\\    
\end{bmatrix}
```

#### reverse mapping

To get the required mapping, reverse bond indices are replaced with -1 and extra space in the array elements is filled with -1, to get a uniform array. We can assume that every second bond is the reverse bond.

The mapping is also padded with -1 at the end so that the length of mapping is equal to the length of v_ini_atoms_bonds.

```reverse_bonds
Number of total bonds = 6
Every second bond is the reverse bond.

reverse_bonds = []

Therefore:

Iteration 1--------------------------

At bond = 0

0 % 2 := 0
    reverse_bonds[0] = 0 + 1

Iteration 2--------------------------

At bond = 1

1 % 2 != 0
    reverse_bonds[1] = 1 - 1

Iteration 3--------------------------

At bond = 2

2 % 2 := 0
    reverse_bonds[2] = 2 + 1

Iteration 4--------------------------

At bond = 3

3 % 2 != 0
    reverse_bonds[3] = 3 - 1

Iteration 5--------------------------

At bond = 4

4 % 2 := 0
    reverse_bonds[4] = 4 + 1

Iteration 6--------------------------

At bond = 5

5 % 2 != 0
    reverse_bonds[5] = 5 - 1

-------------------------------------

Therefore the array looks like so:

reverse_bonds = [1, 0, 3, 2, 5, 4]

```

```math
reverse\_bonds = \begin{bmatrix} 
    1 \\
    0 \\
    3 \\
    2 \\
    5 \\
    4 
\end{bmatrix}
```

Now to map the reverse of the bonds into the mapping variable

```mapping

reverse_bonds = [1, 0, 3, 2, 5, 4]

mapping = [[1, -1], [0, 3], [0, 3], [2, 5], [2, 5], [4, -1]]

Need to enumerate through reverse_bonds

Iteration 1--------------------------

At index = 0, reverse_bonds[0] = 1

mapping[0] = [1, -1]

We now need to search for where it is equal reverse_bonds[0] = 1 in mapping[0] = [1, -1]

As can be seen, it is equal to 1 in index of mapping[0][0], therefore, mapping[0][0] = -1 

mapping[0] = [-1, -1]

Iteration 2--------------------------

At index = 1, reverse_bonds[1] = 0

mapping[1] = [0, 3]

Found at mapping[1][0], therefore, mapping[1][0] = -1

mapping[1] = [-1, 3]

Iteration 3--------------------------

At index = 2, reverse_bonds[2] = 3

mapping[2] = [0, 3]

Found at mapping[2][0], therefore, mapping[2][0] = -1

mapping[2] = [-1, 3]

Iteration 4--------------------------

At index = 3, reverse_bonds[3] = 2

mapping[3] = [2, 5]

Found at mapping[3][0], therefore, mapping[3][0] = -1

mapping[3] = [-1, 5]

Iteration 5--------------------------

At index = 4, reverse_bonds[4] = 5

mapping[4] = [2, 5]

Found at mapping[4][0], therefore, mapping[4][0] = -1

mapping[4] = [-1, 5]

Iteration 6--------------------------

At index = 5, reverse_bonds[5] = 4

mapping[5] = [4, -1]

Found at mapping[5][0], therefore, mapping[5][0] = -1

mapping[5] = [-1, -1]

-------------------------------------

mapping = [[-1, -1], [-1, 3], [0, -1], [-1, 5], [2, -1], [-1, -1]]

Adding [-1, -1] padding:

mapping = [[-1, -1], [-1, 3], [0, -1], [-1, 5], [2, -1], [-1, -1], [-1, -1]]
```

```math
mapping = \begin{bmatrix} 
    \begin{bmatrix} -1,\ -1\end{bmatrix}\\ 
    \begin{bmatrix} -1,\ 3\end{bmatrix}\\ 
    \begin{bmatrix} 0,\ -1\end{bmatrix}\\ 
    \begin{bmatrix} -1,\ 5\end{bmatrix}\\
    \begin{bmatrix} 2,\ -1\end{bmatrix}\\
    \begin{bmatrix} -1,\ -1\end{bmatrix}\\
    \begin{bmatrix} -1,\ -1\end{bmatrix}\\        
\end{bmatrix}
```
