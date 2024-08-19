## 🎉 Welcome to the MaterialPointSolver.jl documentation

![icegif-1456](https://github.com/user-attachments/assets/f444188c-48b5-40c3-a418-fdcb05e8e664)

> [!IMPORTANT]
> We implement a high-performanc Material Point Method (MPM) solver in Julia language. 

The Material Point Method (MPM) is a hybrid approach combining Lagrangian and Eulerian perspectives, making it ideal for solving large deformation problems. However, MPM is less efficient and has a shorter development history than the well-established Finite Element Method (FEM). While there are some existing MPM codes/programs/packages, MPM lacks the robust software ecosystem of FEM and these programs coded by static programming langauges are challenging for non-computer experts to use. 

We aim to leverage Julia's strengths to develop a `high-performance`, `backend-agnostic` MPM solver that is easy to install and use, suitable for prototyping by researchers, and seamlessly scalable to high-performance computing environments.

> [!TIP]
> This package is currently under development, please file an [issue](https://github.com/LandslideSIM/MaterialPointSolver.jl/issues) or start a [discussion](https://github.com/LandslideSIM/MaterialPointSolver.jl/discussions) if you have any problem.😊