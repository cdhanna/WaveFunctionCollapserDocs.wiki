The purpose of the Wave Function Collapse (WFC) algorithm is to procedurally solve problems that could have many solutions. The algorithm was popularized in this [Github Project by mxgmn](https://github.com/mxgmn/WaveFunctionCollapse). 

Contents
- [Quick Terms](#quick-terms)
- [Overview](#overview)

***

## Quick Terms

#### Slot
A Slot is a physical spot in the WFC. When the WFC starts, each Slot has many Module possibilities. When the WFC ends, each Slot has one possible Module. For example, in a 2D world generation demo, each cell in the 2D grid is a Slot.

#### Module
A Module is a potential outcome for a Slot. Modules are placed on Slots. For example, in a 2D world generation demo, a Module could be a tile of grass, a tile of water, a tile of sky, or any other world piece. A Module has a set of constraints about how it can be placed. When a constraint is invalidated for a Slot, the Module becomes invalid for the Slot.

#### Superposition
The superposition is the set of possible Modules per Slot. As the WFC algorithm runs, modules are removed as possibilities from each Slot, and the superposition shrinks. Eventually, the superposition completely collapses such that there is only one possible Module per Slot.

#### Slot Entropy
Entropy is a rough measure of how many Modules are possible per Slot. At the start of the WFC, the Entropy of each Slot is high, because all Modules are possible per Slot. As the algorithm runs, the Entropy lowers. The Entropy is similar to the amplitude of the superposition. The entropy of a slot is also related to the weights of the modules still available at that slot. Modules with higher weights produce lower entropies. 

#### Module Constraints
Each Module has a set of Constraints that control how the Module can be placed on Slots. A common example is an Adjacency Constraint. A Module, X, may have an Adjacency Constraint that says, "only Modules A, B, or C can exist above this Module". If a Slot doesn't have Modules A, B, or C in its superposition, then the Slot below that cannot contain Module X, because the Adjacency constraint isn't valid.



***

## Overview

The term, "Wave Function" is taken from the Physics literature. It describes a physical situation where many things _may_ be likely, but as someone starts to observe truths about the circumstance, the likelihoods around other physical areas collapse into facts. A common example of this is [Schrödinger's cat](https://en.wikipedia.org/wiki/Schr%C3%B6dinger%27s_cat). The example is silly, but goes like this... Imagine you have a docile cat stuck in a box with some poison. Until you open the box, you don't know if the cat is asleep, or if the cat ate the poison and has died. Both outcomes have some probability, and are both considerable. The "Wave Function" is the function that describes all the likelihoods of the various possibilities. The term, [superposition](https://en.wikipedia.org/wiki/Quantum_superposition) is the wave. When you open the box, you "collapse" the superposition, because you can observe the actual truth, and adjust the likelihoods to suit the reality. 

In many implementations of the WFC algorithm, the "wave function" is the set of all possible states, and as it collapses, more and more states become likely, until only state is possible. The WFC works in a discrete space. A 2D grid is a good place to start thinking about applying the WFC, but the algorithm can be applied to 3D grids, or any other discretized space. We'll use a 2D grid to work through examples in this document. Every cell in the 2D is called a _Slot_ in the WFC literature. 

Below is a 3x3 grid of slots, each with it's 2d coordinate.
![a 3x3 grid of slots](./slots.png)


