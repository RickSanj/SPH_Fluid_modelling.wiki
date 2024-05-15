# Main idea (SPH)📌

Calculations of most forces at play in SPH framework are done by sticking to the general formulae provided below.

To find the value of the scalar field at any point, the following formula is used:

```math

F(\mathbf{r}) = \sum_j F_j V_j W(\mathbf{r_i} - \mathbf{r_j}, h)

```

where the subscript  $j$ iterates over all particles, $r_j$ is the current position of particle $j$, $V_j$ is the volume of the particle and $h$ is the support radius of the Kernel Function, see below.

The gradient of the scalar field is given by:
```math
\nabla F(\mathbf{r}) = \sum_j F_j V_j \nabla W(\mathbf{r_i} - \mathbf{r_j}, h)

```

And the Laplacian is:
```math
\nabla^2 F(\mathbf{r}) = \sum_j F_j V_j \nabla^2 W(\mathbf{r_i} - \mathbf{r_j}, h)```
```
The main idea of this project is to simulate fluid behaviour in the 2-dimensional space using \acrshort{sph} method. This method works by dividing the fluid into a set of discrete moving elements, referred to as particles. Each particle has such parameters: mass, position, velocity, density, viscosity and pressure. Firstly we have to set the mass of our particles, which will remain unchanged till the end of the simulation. Then we calculate and update their parameters based on the conditions at the moment using smoothing kernels.

# Kernels🌱

As previously discussed, the SPH method represents a fluid as a collection of particles with certain parameters. To compute these parameters we use smoothing kernels.

A kernel smoother is a statistical method used to estimate a continuous function based on observed data. It works by calculating a weighted average of neighbouring points, where the weights are determined by a mathematical function -- the kernel (also called smoothing kernel, kernel function). Points that are closer to the point of interest have higher weights in the calculation. Figure~\ref{fig:sph-kernel} is a schematic illustration of the smoothing kernel function. The resulting estimated function is smooth, and the degree of smoothness can be adjusted by a single parameter.

As was mentioned earlier the algorithm requires three different kernels: 
* The Polynomial Kernel
* The Spiky Kernel
* The Viscosity Kernel

Each kernel has a specific mathematical formulation that makes it suitable for calculating a particular type of force or interaction between particles in the SPH simulation.

Let's go briefly by every kernel:

**Polynomial Kernel**

The polynomial kernel smoothly distributes quantities over space making it perfect to calculate density and surface tension force. This formula is the default kernel formula suggested by:
```math
W_{\text{poly}}(\vec{r}, h) = A
\begin{cases}
    (h^2 - \|\vec{r}\|^2)^3 & 0 \leq \|\vec{r}\| \leq h \\
    0 & \|\vec{r}\| > h
\end{cases}
```
```math
A = \frac{315}{64\pi h^9} \quad \text{for 3D}
```
```math
A = \frac{4}{\pi h^8} \quad \text{for 2D}
```
**The Spiky Kernel**

We will use the spiky kernel to calculate the pressure force. It is needed to keep particles from bunching up too much.

```math
W_{\text{spiky}}(\vec{r}, h) = A
\begin{cases}
    (h - \|\vec{r}\|)^3 & 0 \leq \|\vec{r}\| \leq h \\
    0 & \|\vec{r}\| > h
\end{cases}
```
```math
A = \frac{15}{\pi h^6} \quad \text{for 3D}
```
```math
A = \frac{10}{\pi h^5} \quad \text{for 2D}
```
**The Viscosity Kernel**

```math
W_{\text{visc}}(\vec{h}, r) = A
\begin{cases}
    -\frac{\|\vec{r}\|^3}{2h^3} + \frac{\|\vec{r}\|^2}{h^2} + \frac{h}{2\|\vec{r}\|} - 1 & 0 \leq \|\vec{r}\| \leq h \\
    0 & \|\vec{r}\| > h
\end{cases}
```
```math
A = \frac{15}{2\pi h^3} \quad \text{for 3D}
```
```math
A = \frac{10}{3\pi h^2} \quad \text{for 2D}
```

