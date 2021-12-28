# Compare times between language python VS java
### The data were sampled on a computer with the following characteristics:
- RAM Memory: 16.0 GB 
- Processor: AMD Ryzen 5 4500U with Radeon Graphics 2.38 GHz
- System: Windows 10 Home,20H2
- System type: 64-bit

 ***The graph is shown in the following order:***


| 1000 isConnected  | 1000 shortest path | 1000 center  | 1000 TSP | 10000 isConnected  | 10000 shortest path | 10000 center  | 10000 TSP | 100000 isConnected  | 100000 shortest path | 100000 center  | 100000 TSP |
| ---------------   | ------------       | ------------ | -------- |  ---------------   | ------------       | ------------ | -------- | ---------------   | ------------       | ------------ | -------- |







![Screenshot 2021-12-28 003018](https://user-images.githubusercontent.com/80645472/147511259-b4a1165b-0591-4db9-974f-5ad5c80bfc86.jpg)

This graph made with ***Plotly*** and can show more function, codes for those table graph are in the compare file.

![Screenshot 2021-12-27 235640](https://user-images.githubusercontent.com/80645472/147509919-8bd08d55-f2ec-4c3a-923b-61b97bd1a704.jpg)

To get the graph scaled the out of bound times were replaced by 50+ seconds

# Python table time algorithms:

| Number of Nodes  | Is connected | Shortest Path  | Center  |   Tsp    |
| ---------------  | ------------ | -------------  | ------- |  ------  |
|   1,000 Nodes    |   0.09 sec   |   0.07 sec     |         | 0.08 sec |
|   10,000 Nodes   |   0.87 sec   |   0.57 sec     |         |  0.67 sec|
|  100,000 Nodes   |   18.11 sec  |   12.62 sec    |         | 21.66 sec|



# Java table time algorithms:

| Number of Nodes  | Is connected | Shortest Path  | Shortest Path Destenation | Center  |  Tsp  |
| ---------------  | ------------ | -------------  | ------------------------- | ------- |-----  |
|   1,000 Nodes    |    761 ms    |      58 ms     |        56 ms              |  3 sec  |70 ms  |
|   10,000 Nodes   |    18 sec    |     133 ms     |       302 sec             |  Long   | 396 ms|
|  100,000 Nodes   |  Tooo Long   |      6 sec     |       22 sec              |Tooo Long| 31 sec|
| 1,000,000 Nodes  |   *I have a laptop not a spaceship*|





