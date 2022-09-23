# Introduction
The Doubly-Connected Edge List (DCEL) is a basic data structure to represent a planar subdivision. DCEL supports to represent obstacles in the plane for the nearest neighbor search.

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