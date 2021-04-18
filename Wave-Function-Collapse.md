The purpose of the Wave Function Collapse (WFC) algorithm is to procedurally solve problems that could have many solutions. The algorithm was popularized in this [Github Project by mxgmn](https://github.com/mxgmn/WaveFunctionCollapse). 

The term, "Wave Function" is taken from the Physics literature. It describes a physical situation where many things _may_ be likely, but as someone starts to observe truths about the circumstance, the likelihoods around other physical areas collapse into facts. A common example of this is [Schrödinger's cat](https://en.wikipedia.org/wiki/Schr%C3%B6dinger%27s_cat). The example is silly, but goes like this... Imagine you have a docile cat stuck in a box with some poison. Until you open the box, you don't know if the cat is asleep, or if the cat ate the poison and has died. Both outcomes have some probability, and are both considerable. The "Wave Function" is the function that describes all the likelihoods of the various possibilities. The term, [superposition](https://en.wikipedia.org/wiki/Quantum_superposition) is the wave. When you open the box, you "collapse" the superposition, because you can observe the actual truth, and adjust the likelihoods to suit the reality. 

In many implementations of the WFC algorithm, the "wave function" is the set of all possible states, and as it collapses, more and more states become likely, until only state is possible. The WFC works in a discrete space. A 2D grid is a good place to start thinking about applying the WFC, but the algorithm can be applied to 3D grids, or any other discretized space. We'll use a 2D grid to work through examples in this document. Every cell in the 2D is called a _Slot_ in the WFC literature. 

Below is a 3x3 grid of slots, each with it's 2d coordinate.
![a 3x3 grid of slots](./slots.png)


