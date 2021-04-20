
## Welcome
Wave Function Collapser is a Unity package for solving the Wave Function Collapse algorithm (WFC) with a code first solution. If you are looking for information on how the WFC algorithm works in general, check out these amazing videos by [Oskar Stalberg](https://youtu.be/0bcZb-SsnrA) and [Martin Donald](https://www.youtube.com/watch?v=2SuvO4Gi7uY). If you'd rather do some reading, checkout this [overview](./Wave-Function-Collapse). 

## Installing 
<todo>

## Quick start
If you want to verify things are working, you should check out the example scenes included in the package. <links>

## Core Code Concepts

The entry point to the WFC is the [Generation Space](../blob/main/CodeDocs/BrewedInk-WFC-GenerationSpace.md) class. It is responsible for maintaining all of the [slots](./Wave-Function-Collapse#slot) and [modules](./Wave-Function-Collapse#module) possibilities as the algorithm runs. When you create a [Generation Space](../blob/main/CodeDocs/BrewedInk-WFC-GenerationSpace.md), it starts out every slot with all module possibilities. There are methods on the class itself to run the WFC algorithm step by step, or to solve the entire space. 

Before you can create a [Generation Space](../blob/main/CodeDocs/BrewedInk-WFC-GenerationSpace.md), you need to have a set of [modules](./Wave-Function-Collapse#module) with [constraints](./Wave-Function-Collapse#module-constraints)


You can create a Generation Space with the utility method, [From2DGrid](../blob/main/CodeDocs/BrewedInk-WFC-GenerationSpace-From2DGrid(int_int_BrewedInk-WFC-ModuleSet_System-Nullable-int-_Action-List-BrewedInk-WFC-Slot-_List-BrewedInk-WFC-SlotEdge--).md)
```csharp
var space = GenerationSpace.From2DGrid(
 3,       // the width of the grid
 3,       // the height of the grid
 modules, // the modules that every slot will start with
 seed:24  // an optional random seed that controls how random collapses happen
);
```

Or you can create a [Generation Space](../blob/main/CodeDocs/BrewedInk-WFC-GenerationSpace.md) by hand using the [constructor](../blob/main/CodeDocs/BrewedInk-WFC-GenerationSpace-GenerationSpace(List-BrewedInk-WFC-Slot-_List-BrewedInk-WFC-SlotEdge-_BrewedInk-WFC-ModuleSet_System-Nullable-int-).md).
```csharp
var space = new GenerationSpace(
 slots,   // all of the slots in the generation space. Similar to nodes in a directed graph.
 edges,   // all of the edges that connect slots. Similar to edges in a directed graph.
 modules, // the modules that every slot will start with
 seed:24  // an optional random seed that controls how random collapses happen
);
```

(thing about generators and coroutines)
