**Easy353 is a reference-guided gene assembler designed to recover phylogenetic marker genes directly from the raw sequencing reads, bypassing the steps of genome assembly, annotation, and orthologous inference.** 

The Easy353 workflow consists of three main steps: 

1. Reference sequence generation. The reference sequences are orthologous genes of the target gene locus. In other word, if you want to recover a marker gene such as rbcL, you should generate a set of rbcL sequences from the species closely related to the target species. Here, the rbcL gene is the target gene locus, and the rbcL sequences from other species serve as the reference sequences. 
2. Sequencing read filtering. Use the partial fragment consistency (identical *k*-mer) between reference sequences and sequencing reads to classify the target-related reads. Raw sequencing reads are then divided into different parts, with reads related to the same gene locus stored in the same file. 
3. Target-related read assembling. Assemble the target-related reads to recover the gene locus under the guidance of reference. 

In Easy353, we have implemented an optimized filtering method and an enhanced assembly algorithm. The read filtering methos is based on the *k*-mers, while the assembly alogorithm utilizes the de Bruijn Graph (DBG). In both the filtering and assembly processed, the referenece sequences play a crucial role.

#### The filtering method

![image-20230428161243099](https://cdn.jsdelivr.net/gh/plant720/TyporaPic/img/202304281612132.png)Easy353 filters out the reads related to target gene locus from raw sequencing reads. In this step, all reference sequences are divided into *k*-mers and stored in a hash table. The key of each hash table entry represents a *k*-mer, and the value includes the target gene locus which the *k*-mer belongs to, as well as the occurrence of the *k*-mer. Then, each sequencing read is split into *k*-mers and matched against the hash table to identify identical *k*-mers; if at least one identical *k*-mer is detected, the corresponding read is deemed relevant for matching the target gene locus.  Finally, all the reads related to the same gene locus are stored in the same file.

It is worth noting that this filtering method has a high memory usage due to the use of *k*-mers and the hash table. To mitigate this issue, we use binary format to store the items of the hash table. Specifically, we convert both the keys and the values of the hash table entries into binary numbers, which reduces the memory requirements of the algorithm.

#### The assembly algorithm

![image-20230505152810399](https://cdn.jsdelivr.net/gh/plant720/TyporaPic/img/202305051528491.png)

Easy353 utilizes reference-guided assembler to recover gene loci from target-related reads. During this process, reads and reference sequences that are associated with the same gene locus are processed together.

To begin, we introduce the concept of de Bruijn graph. The graph consists of nodes or vertices and directed edges or arcs that connect these nodes. In sequence assembly, each node represents a *k*-mer, which is a string of *k* consecutive bases in one read. There is a directed edge between two nodes if there is an overlap of *k*-1 bases, which continuously emerges in one read.

De Bruijn graphs can be categorized into two types, Hamiltonian and Eulerian, based on the method of expressing nodes and edges. In the Hamiltonian approach, the *k*-mers are the nodes, while they are the edges in the Eulerian approach. Typically, the computational complexity of finding Hamiltonian paths is $O(m\*2^n)$, where *m* is the total number of nodes and *n* is the number of branching nodes. In contrast, sequences are assembled by finding Eulerian paths that traverse all edges in the Eulerian graph approach, with each edge visited only once, without simplification in polynomial time $O(2\*n)$. To identify the Eulerian de Bruijn graph, we represent each (*k*-1)-mer as a node and the *k*-mers as directed edges connecting these nodes<sup><a href="ref1">[1]</a></sup>.

![image-20230505160316706](https://cdn.jsdelivr.net/gh/plant720/TyporaPic/img/202305051603749.png)

> Construction of Hamiltonian and Eulerian de Bruijn graphs using example data from 6 bp length genome region. In this example, the length of genome sequence is 6 bp, the length of *k*-mer is 4 bp.

The process of constructing the de Bruijn graph in Easy353 is as follows:

1. *K*-mer generation: The sequencing reads are partitioned into a collection of *k*-mers by extracting all possible contiguous substrings of length *k* from each read. An *r*-length read can yield *r*-*k*+1 overlapping *k*-mers.
2. Node and edge creation: A *k*-mer is divided into a prefix *A* of length *k*-1 and a suffix *B* of length *k*-1, with an overlap of *k*-2 bases. Thus, a single *k*-mer can generate two nodes, *A* and *B*, and a directed edge is established between them if an overlap of *k*-2 bases is present.
3. Graph simplification (optional): To simplify the graph structure and alleviate computational complexity, various transformations may be applied, such as the removal of low-coverage nodes and edges, tips, and bubbles.

Initially, target-related reads are used to build the de Bruijn graph as described above. Reference sequences related to the same gene loci are divided into *k*-mers and stored in a reference hash table, where the key is a *k*-mer, and the value is its count. After constructing the de Bruijn graph and reference hash table, the *k*-mers shared by reads and reference sequences are used as seeds, which are candidate nodes for starting assembly. Among all the seeds, Easy353 selects the one with the most occurrences as the initial node. Starting from this node, the path with the most connected nodes in the de Bruijn graph is selected as the assembly result.

<span name="ref1">[1] </span>Liao X, Li M, Zou Y, Wu F-X, Yi P, Wang J. 2019. Current challenges and solutions of de novo assembly. *Quant. Biol.* 7:90–109.