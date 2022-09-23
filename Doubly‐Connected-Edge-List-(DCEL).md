# Introduction
The Doubly-Connected Edge List (DCEL) is a basic data structure representing a planar subdivision. DCEL supports represent obstacles in the plane for the nearest neighbor search.

<img src="https://user-images.githubusercontent.com/41495913/191874531-46d97fc1-0363-4fa6-994f-c516d7122334.png" alt="Source:Leonardo Fischer and Luciana Nedel, Semi-automatic Navigation on 3D Triangle Meshes Using BVP Based Path-Planning" width="700"/>

# Example
```cpp
#include "DCEL.h"
#include "DCEL_IO.h"

int main() {
    DCEL dcel1 = text_to_DCEL("input1.txt");
    DCEL dcel2 = text_to_DCEL("input2.txt");

    return 0;
}
```

# Implementation
[https://github.com/postechDNN/postechDNN/tree/master/dnn/DataStructures/DCEL](https://github.com/postechDNN/postechDNN/tree/master/dnn/DataStructures/DCEL)