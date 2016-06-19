### Bug fix

#### Missing ID
In projects/poolalloc/lib/DSA/CallTargets.cpp
CallTargetMarker doesn't have ID, add on line 48:
char CallTargetMarker::ID = 1;

##### Get rid of the DataStructureCallGraph.h
* In projects/llvm-deps/include/InterProcAnalysisPass.h
Add a new public member **Module Mod** because CallGraph need a Module type to initialize.
Comment out _getAnalysisUsage(AnalysisUsage &Info)_ (DataStructureCallGraph -> CallGraph and CallGraph isn't a pass)
Line 264, 296 Change **getAnalysis<DataStructureCallGraph>()** to **CallGraph(*Mod)**

* In projects/llvm-deps/include/CallSensitiveAnalysisPass.h
Line 100, 206, 277 Change **const CallGraph & cg = this->template getAnalysis<DataStructureCallGraph>()** to **const CallGraph & cg = CallGraph(*(this->Mod))**

#### Missing File in poolalloc
move **DSNodeEquivs.h** from projects/poolalloc/include/assitDS/ to projects/poolalloc/include/dsa/
move **DSNodeEquivs.cpp** from projects/poolalloc/lib/AssistDS/ to projects/poolalloc/lib/DSA/
Because llvm-dep depends on DSNodeEquivs but the assitDS is not compiled so I moved DSNodeEquivs to DSA.

#### DEBUG_TYPE undefined
* In projects/llvm-deps/lib/Deps/Infoflow.cpp
Add macro

```
#ifndef DEBUG_TYPE
#define DEBUG_TYPE "deps"
```

* In projects/llvm-deps/lib/Deps/SignatureLibrary.cpp
Add macro

```
#ifndef DEBUG_TYPE
#define DEBUG_TYPE "deps"
```

#### Unreachable root in CallGraph.h
Since in this version LLVM the root is a completely private member of CallGraph, I have to create a new method names **getRoot** on Line 160

```
  /// WARNING! TEMP CHANGE!
  // ADD THE getRoot TO MAKE THE CODE COMPATIBLE
  // getRoot - Return the root of the call graph, which is either main, or if
  // main cannot be found, the external node.
  //
  CallGraphNode *getRoot()             { return Root; }
  const CallGraphNode *getRoot() const { return Root; }
};
```
