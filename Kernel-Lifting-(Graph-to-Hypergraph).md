## Description
This is a novel lifting that utilizes [kernels](https://en.wikipedia.org/wiki/Kernel_method) over graphs to infer the hyperedges. The kernels in the proposed method are in the following form:
$$K(v_i, v_j) = C(K_v(v_i, v_j), K_x(x_i, x_j)),$$
where $K_v$ is a kernel over the nodes of the graph, $K_x$ is a kernel over the features of the graph (see [kernel cookbook](https://www.cs.toronto.edu/~duvenaud/cookbook/)), and $C$ is a combining function (for instance, [Hadamard product](https://en.wikipedia.org/wiki/Hadamard_product_(matrices)) or sum). The resulting kernel defines a similarity measure over the graph, and we use this similarity to construct the hyperedges (it filters out the closest vertices by a threshold). Currently, we've implemented [heat](https://en.wikipedia.org/wiki/Heat_kernel) and [Matérn graph kernels](https://en.wikipedia.org/wiki/Mat%C3%A9rn_covariance_function), but the method can also be used with custom kernels
$$K = \exp(-Lt),  \quad \quad K=\left(2 \nu / \kappa^2 I+L\right)^{-\nu},$$ 
where $L$ is the graph Laplacian, I is the identity matrix, and $\nu, \kappa$ and $t$ are hyperparameters. In the following figures, we show visualizations of continuous and graph kernels:
![image](https://github.com/user-attachments/assets/078ddcf9-b8ed-4422-b51b-b6d6e5ba51a9)

![image](https://github.com/user-attachments/assets/99b5da64-48b8-45d3-8edd-af1f64a5f4e2)



Kernel lifting is applicable to weighted undirected graphs and can use features, graph, or features and graph topology combined for lifting.

## Examples:
1. In order to apply kernel lifting only to features, use $K_v = I$ (`graph_kernel`) and $C(K_1, K_2) = K_1 \odot K_2$, and $K_x$ (`feat_kernel`) a [continuous kernel](https://www.cs.toronto.edu/~duvenaud/cookbook/).
```python
lifting = HypergraphKernelLifting(
    graph_kernel="identity", fraction=0.1, feat_kernel=lambda X: rbf_kernel(X, X), C="prod")
```
2. In order to apply kernel lifting using only graph topology, similarly to previous, use  $K_x = I$ and $C(K_1, K_2) = K_1 \odot K_2$, and $K_v$ a [graph kernel](https://mva-kernel-methods.github.io/course-2023-2024/static_files/materials/slides.pdf#page=530).
```python
lifting = HypergraphKernelLifting(
    graph_kernel="heat", t=2, fraction=0.1, feat_kernel="identity", C="prod")
```
3. To mix vertex and graph kernel, setup separately $K_x$ and $K_v$, and setup a combination function $C(K_1, K_2) = K_1 \odot K_2$ or $C(K_1, K_2) = K_1 + K_2$.
```python
lifting = HypergraphKernelLifting(
    graph_kernel="heat", t=2, fraction=0.1, feat_kernel=lambda X: rbf_kernel(X, X), C="sum")
```
## References
[1] Kondor, R. I., & Lafferty, J. (2002, July). Diffusion kernels on graphs and other discrete structures. [URL](https://www.ml.cmu.edu/research/dap-papers/kondor-diffusion-kernels.pdf) 
[2] Borovitskiy, V., Azangulov, I., Terenin, A., Mostowsky, P., Deisenroth, M., & Durrande, N. (2021, March). Matérn Gaussian processes on graphs.  [URL](https://www.ml.cmu.edu/research/dap-papers/kondor-diffusion-kernels.pdf)
[3] Nikitin, A. V., John, S. T., Solin, A., & Kaski, S. (2022, May). Non-separable spatio-temporal graph kernels via SPDEs. [URL](https://arxiv.org/abs/2111.08524)
[4] Schölkopf, B., & Smola, A. J. (2002). Learning with kernels: support vector machines, regularization, optimization, and beyond. MIT press. [URL](https://pure.mpg.de/rest/items/item_3271060/component/file_3271061/content)

From https://github.com/pyt-team/challenge-icml-2024/pull/30