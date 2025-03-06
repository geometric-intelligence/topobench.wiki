In the context of TDL, liftings facilitate the mapping of data from one topological representation to another. This mapping comprises two key aspects: structural lifting and feature lifting. 

* The structural lifting is responsible for the transformation of the underlying relationships or elements of the data. For instance, it might determine how nodes and edges in a graph are mapped into triangles and tetrahedra in a simplicial complex. This structural transformation can be further categorized into connectivity-based, where the mapping relies solely on the existing connections within the data, and feature-based, where the data's inherent properties or features guide the new structure. 
* The feature lifting, conversely, addresses the transfer of data attributes or features during mapping, ensuring that the properties associated with the data elements are consistently preserved in the new representation.

This wiki describes in detail the structural liftings implemented in TopoBench --taxonomized by source and destination topological domains. Most of them are submissions of the ICML TDL Challenge 2024 ([paper](https://proceedings.mlr.press/v251/bernardez24a.html) | [repo](https://github.com/pyt-team/challenge-icml-2024)):

# Graph to Simplicial Complex
| Name | Type | Description |
| --- | --- | --- |
|   DnD Lifting  |     |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/DnD-Lifting-(Graph-to-Simplicial))   |
|  Random Latent Clique Lifting   |     |   [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Random-Latent-Clique-Lifting-(Graph-to-Simplicial))  |
|  Line Lifting   |     |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Line-Lifting-(Graph-to-Simplicial))   |
|  Neighbourhood Complex Lifting   |     |   [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Neighbourhood-Complex-Lifting-(Graph-to-Simplicial))  |
|  Graph Induced Lifting   |     |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Graph-Induced-Lifting-(Graph-to-Simplicial))   |
| Clique Lifting | Connectivity-based | [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Clique-Lifting-(Graph-to-Simplicial)) |
| K-hop Lifting | Connectivity-based | [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/KHop-Lifting-(Graph-to-Simplicial)) |

# Graph to Cell Complex
| Name | Type | Description |
| --- | --- | --- |
|  Discrete Configuration Complex  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Discrete-Configuration-Complex-(Graph-to-Cell))  |
|  Cycle Lifting  | Connectivity-based  |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Cycle-Lifting-(Graph-to-Cell))  |


# Graph to Hypergraph
| Name | Type | Description |
| --- | --- | --- |
|  Expander Hypergraph Lifting  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Expander-Hypergraph-Lifting-(Graph-to-Hypergraph))  |
|  Kernel Lifting  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Kernel-Lifting-(Graph-to-Hypergraph))  |
|  Mapper Lifting  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Mapper-Lifting-(Graph-to-Hypergraph))  |
|  Forman‐Ricci Curvature Coarse Geometry Lifting  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Forman%E2%80%90Ricci-Curvature-Coarse-Geometry-Lifting-(Graph-to-Hypergraph))  |
|  KNN Lifting  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/)  |
|  K-hop Lifting  |  Connectivity-based |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/KHop-Lifting-(Graph-to-Hypergraph))  |


# Graph to Combinatorial Complex
| Name | Type | Description |
| --- | --- | --- |
|  Matroid lifting  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Matroid-lifting-(Graph-to-Combinatorial))  |
| Molecule Ring & Close Atoms Lifting   |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Molecule-Ring-&-Close-Atoms-Lifting-(Graph-to-Combinatorial))  |
|  Simplicial Paths Lifting  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Simplicial-Paths-Lifting-(Graph-to-Combinatorial))  |


# Pointcloud to Simplicial
| Name | Type | Description |
| --- | --- | --- |
|  Delaunay Lifting  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Delaunay-Lifting-(Pointcloud-to-Simplicial))  |
|  Random Flag Complex  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Random-Flag-Complex-(Pointcloud-to-Simplicial))  |

# Pointcloud to Hypergraph
| Name | Type | Description |
| --- | --- | --- |
|  Mixture of Gaussians MST lifting  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Mixture-of-Gaussians---MST-lifting-(Pointcloud-to-Hypergraph))  |
|  PointNet Lifting  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/PointNet--Lifting-(Pointcloud-to-Hypergraph))  |
|  Voronoi Lifting  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Voronoi-Lifting-(Pointcloud-to-Hypergraph))  |

# Hypergraph to Simplicial
| Name | Type | Description |
| --- | --- | --- |
|  Hypergraph Heat Kernel Lifting  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Hypergraph-Heat-Kernel-Lift-(Hypergraph-to-Simplicial))  |

# Hypergraph to Combinatorial
| Name | Type | Description |
| --- | --- | --- |
|  Universal Strict Lifting  |   |  [Wiki page](https://github.com/geometric-intelligence/TopoBench/wiki/Universal-Strict-Lifting-(Hypergraph-to-Combinatorial))  |

* **Graph to Simplicial Complex**
    * [DnD Lifting](DnD-Lifting-(Graph-to-Simplicial))
    * [Random Latent Clique Lifting](Random-Latent-Clique-Lifting-(Graph-to-Simplicial))
    * [Line Lifting](Line-Lifting-(Graph-to-Simplicial))
    * [Neighbourhood Complex Lifting](Neighbourhood-Complex-Lifting-(Graph-to-Simplicial))
    * [Graph Induced Lifting](Graph-Induced-Lifting-(Graph-to-Simplicial))
* **Graph to Cell Complex**
    * [Discrete Configuration Complex](Discrete-Configuration-Complex-(Graph-to-Cell))
* **Graph to Hypergraph**
    * [Expander Hypergraph Lifting](Expander-Hypergraph-Lifting-(Graph-to-Hypergraph))
    * [Kernel Lifting](Kernel-Lifting-(Graph-to-Hypergraph))
    * [Mapper Lifting](Mapper-Lifting-(Graph-to-Hypergraph))
    * [Forman‐Ricci Curvature Coarse Geometry Lifting](Forman%E2%80%90Ricci-Curvature-Coarse-Geometry-Lifting-(Graph-to-Hypergraph))
    * [KNN Lifting]()
* **Graph to Combinatorial**
    * [Matroid lifting](Matroid-lifting-(Graph-to-Combinatorial))
    * [Molecule Ring & Close Atoms Lifting](Molecule-Ring-&-Close-Atoms-Lifting-(Graph-to-Combinatorial))
    * [Simplicial Paths Lifting](Simplicial-Paths-Lifting-(Graph-to-Combinatorial))
* **Pointcloud to Simplicial**
    * [Delaunay Lifting](Delaunay-Lifting-(Pointcloud-to-Simplicial))
    * [Random Flag Complex](Random-Flag-Complex-(Pointcloud-to-Simplicial))
* **Pointcloud to Hypergraph**
    * [Mixture of Gaussians MST lifting](Mixture-of-Gaussians---MST-lifting-(Pointcloud-to-Hypergraph))
    * [PointNet Lifting](PointNet--Lifting-(Pointcloud-to-Hypergraph))
    * [Voronoi Lifting](Voronoi-Lifting-(Pointcloud-to-Hypergraph))
* **Hypergraph to Simplicial**
    * [Hypergraph Heat Kernel Lifting](Hypergraph-Heat-Kernel-Lift-(Hypergraph-to-Simplicial))
* **Hypergraph to Combinatorial**
    * [Universal Strict Lifting](Universal-Strict-Lifting-(Hypergraph-to-Combinatorial))