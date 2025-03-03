# Introduction
Exact Nearest Neighbor Search (ExactNN) is an exact dynamic nearest neighbor search software in the plane. The implementation of the software is based on [the paper](https://epubs.siam.org/doi/abs/10.1137/S0097539795289604) written by Hershberger and Suri. The software first construct the shortest path map for given input sites and obstacles. After the construction, it supports nearest neighbor query for given points in the plane. Time complexity of the operations and space complexity of the data structure is given on the following table.

<center>

||Complexity|
|------|---|
|Preprocessing time|$O(n\log n)$|
|Query time|$O(\log n)$|
|Update time of Point/Polygon|$O(n\log n)$|
|Space|$O(n\log n)$|

</center>

# Example
```cpp
#include "CS.h"
#include <vector>
#include <random>

int main() {
	std::vector<Point*> vec;

	std::random_device rd;
	std::mt19937 gen(rd());

	std::uniform_int_distribution<int> r(1, 999);
	
	Point* s = new Point(0.1, 0.1);
	Point* t = new Point(999.9, 999.9);
	for (int i = 0; i < 100; i++) {
		double x = r(gen) + 0.5;
		double y = r(gen) + 0.5;
		vec.push_back(new Point(x, y));
	}

	auto CS = conforming_subdivision(s, t, vec); 
	DCEL D = CS.build_subdivision(); // constructs vertex conforming subdivision
	DCEL D_ls = build_ls_subdivision(D); // constructs edge conforming subdivision

	return 0;
}
```
# Implementation
[https://github.com/postechDNN/postechDNN/tree/ExactNN_v2/dnn/NearestNeighbor/ENN_v2](https://github.com/postechDNN/postechDNN/tree/ExactNN_v2/dnn/NearestNeighbor/ENN_v2)