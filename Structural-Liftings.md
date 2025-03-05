In the context of TDL, liftings facilitate the mapping of data from one topological representation to another. This mapping comprises two key aspects: structural lifting and feature lifting. 

* The structural lifting is responsible for the transformation of the underlying relationships or elements of the data. For instance, it might determine how nodes and edges in a graph are mapped into triangles and tetrahedra in a simplicial complex. This structural transformation can be further categorized into connectivity-based, where the mapping relies solely on the existing connections within the data, and feature-based, where the data's inherent properties or features guide the new structure. 
* The feature lifting, conversely, addresses the transfer of data attributes or features during mapping, ensuring that the properties associated with the data elements are consistently preserved in the new representation.

This wiki describes in detail the structural liftings implemented in TopoBenchmark --taxonomized by source and destination topological domains. Most of them are submissions of the ICML TDL Challenge 2024 ([paper](https://proceedings.mlr.press/v251/bernardez24a.html) | [repo](https://github.com/pyt-team/challenge-icml-2024)):

* **Graph to Simplicial Complex**
    * [DnD Lifting](DnD-Lifting-(Graph-to-Simplicial))
    * [Random Latent Clique Lifting](Random-Latent-Clique-Lifting-(Graph-to-Simplicial))
    * [Line Lifting](Line-Lifting-(Graph-to-Simplicial))
    * [Neighbourhood Complex Lifting](Neighbourhood-Complex-Lifting-(Graph-to-Simplicial))
* **Graph to Cell Complex**
    * [Discrete Configuration Complex](Discrete-Configuration-Complex-(Graph-to-Cell))
    * [Graph Induced Lifting](Graph-Induced-Lifting-(Graph-to-Simplicial))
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