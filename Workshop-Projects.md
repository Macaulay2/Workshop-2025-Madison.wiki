Here is a list of proposed projects for this workshop.

### [title]
**Group leader(s):** 

**Abstract:** 

---

### Koszul duality in Macaulay2
**Group leader(s):** Michael Brown

**Abstract:** The BGG package in Macaulay2 provides an implementation of the Koszul duality functors between a polynomial and exterior algebra. The goal of this project is to expand this functionality to more general Koszul dual pairs, e.g. a complete intersection and its Koszul dual homogeneous Clifford algebra.

---

### A1-Brouwer groups
**Group leader(s):** Sabrina Pauli, Gabe Ong

**Abstract:** The A1-Brouwer degree refines the classical topological Brouwer degree, taking values in the Grothendieck-Witt ring of non-degenerate symmetric bilinear forms over a field. This refinement not only preserves the classical Brouwer degree as the rank of the bilinear form, but also encodes additional arithmetic information specific to the field. A1-Brouwer degrees have gained prominence in the rapidly growing field of A1-enumerative geometry, which seeks to establish a framework for enumerative geometry over fields that are not necessarily algebraically closed. Recent work by Brazelton, McKean, and Pauli [BMP] provided explicit algebraic formulae for computing A1-degrees, which were subsequently incorporated into a Macaulay2 package by Borisov et al. [BBE+]. This project aims to extend the functionality of this package by implementing traces for non-rational points, unstable local A1-degrees, and additional tools for computation in A1-homotopy theory, including but not limited to motivic residual intersection formulae, motivic Euler characteristics, and tropical methods for A1-enumerative geometry, depending on participant interest.

- [BMP] " Bézoutians and the A1-degree" Algebra and Number Theory, Vol. 17, No. 11
- [BBE+] "A1-Brouwer Degrees in Macaulay2", J. Software Alg. Geom., Vol. 14, No. 1

---

### Symmetric and Skew-Symmetric Matrix Schubert Varieties
**Group leader(s):** Patricia Klein

**Abstract:** Matrix Schubert varieties, introduced by Fulton in 1992, are affine varieties that `live over' Schubert varieties in the complete flag variety, which are central objects of study in modern Schubert calculus.  There are pleasing and efficient combinatorial formulas for algebro-geometric invariants of matrix Schubert varieties, such as codimension (Fulton, 1992) and Castelnuovo--Mumford regularity (Pechenik--Speyer--Weigandt, 2024).  Moreover, a whole swath of results on matrix Schubert varieties is predicated on knowledge of a combinatorially-described Gröbner basis for their defining ideals (Knutson--Miller, 2005).  These results and more were implemented in the recently developed Macaulay2 package MatrixSchubert, which is now in widespread use.

Much less is known about symmetric and skew-symmetric matrix Schubert varieties, which also carry intersection-theoretic information.  Indeed, skew-symmetric matrix Schubert varieties were defined only in 2022 by Marberg and Pawlowski, who gave analogues of Knutson and Miller's main results.  One thing currently hampering progress in this area is some inconvenience in understanding examples and testing conjectures.  The Marberg--Pawlawski conditions that describe the relevant Gröbner bases are (necessarily) less intuitive than the Knutson--Miller conditions, which makes digesting even small examples difficult, and there is plenty of room for error when the computation is done by hand.  Even less is known for symmetric matrix Schubert varieties.  In this new package, we will implement functions for describing symmetric and skew-symmetric matrix Schubert varieties, for giving Gröbner bases where known, for computing codimension (in an efficient way that rests on on Marberg and Pawlowski's Gröbner basis result), and for checking pattern avoidance inside of the poset of fixed-point-free involutions (which is the natural indexing set of the skew-symmetric matrix Schubert varieties).

---

### Computing Galois/Monodromy Groups
**Group leader(s):** Tim Duff

**Abstract:** The Galois/monodromy group of a parametric polynomial system (or, more abstractly, a branched cover of complex algebraic varieties) reveals important structural information that can aid in solving the system more efficiently. Numerical heuristics for computing this permutation group are currently available in packages such as “MonodromySolver”. The goal of this project would be to significantly expand the functionality, useability, and performance of these methods. Specific mini-projects include: developing native Macaulay2 code for computing with permutation groups (eg. Stabilizer chains, Schreyer-Sims algorithm), improving existing documentation, and implementation of certified tracking methods (eg. using interval arithmetic) that can rigorously certify heuristically-obtained results.

---

### $C_p$-Mackey functors
**Group leader(s):** Thomas Brazelton and Ben Spitz

**Abstract:** In equivariant algebraic topology, Mackey functors play the role of abelian groups. Computations with Mackey functors have been central in resolving various problems in algebraic topology, including the Kervaire invariant one problem. In non-equivariant topology, computations are aided by the use of software, e.g. for spectral sequence computations. In equivariant algebraic topology, no such software exists, and current computations are all done by hand.

The goal of this project is to encode the theory of Mackey functors over a cyclic group of prime (power) order, and subsequently to develop methods to compute free resolutions, Ext, Tor, and box products for such Mackey functors. The proposed software would dramatically improve the computational capabilities of mathematicians working in equivariant homotopy theory, representation theory, and equivariant algebra more broadly.

---

### TBD
**Group leader(s):** Michael Burr

**Abstract:** 

---

### [title]
**Group leader(s):** 

**Abstract:** 

---

### [title]
**Group leader(s):** 

**Abstract:** 

---
