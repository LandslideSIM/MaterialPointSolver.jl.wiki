## 01. Julia ENV

> [!CAUTION]
> Before we install this pacakge, please make sure you can access julia env, please check [here](https://julialang.org/downloads/) for more details of the julia installation.
> ```bash
> PS C:\Users\zenan> julia
>                _
>    _       _ _(_)_     |  Documentation: https://docs.julialang.org
>   (_)     | (_) (_)    |
>    _ _   _| |_  __ _   |  Type "?" for help, "]?" for Pkg help.
>   | | | | | | |/ _` |  |
>   | | |_| | | | (_| |  |  Version 1.10.4 (2024-06-04)
>  _/ |\__'_|_|_|\__'_|  |  Official https://julialang.org/ release
> |__/                   |
>
> Julia Version 1.10.4
> Commit 48d4fd48430 (2024-06-04 10:41 UTC)
> Build Info:
>   Official https://julialang.org/ release
> Platform Info:
>   OS: Linux (aarch64-linux-gnu)
>   CPU: 72 × unknown
>   WORD_SIZE: 64
>   LIBM: libopenlibm
>   LLVM: libLLVM-15.0.7 (ORCJIT, generic)
> Threads: 72 default, 0 interactive, 36 GC (on 72 virtual cores)
> Environment:
>   JULIA_NUM_THREADS = 72
>   JULIA_SSL_CA_ROOTS_PATH = /users/zhuo/.julia/config/ca-certificates.crt
> ```
> Once you can see above, it means you can access julia successfully.

## 02. Add/Remove package

Please enter julia `Pkg` mode by press <kbd>]</kbd> and then <kbd>enter</kbd> :

```julia
julia> ]
(@1.10) Pkg> add MaterialPointSolver
```

Use this to remove the package:
```julia
(@v1.10) pkg> rm MaterialPointSolver
```

## 03. Update package

Please enter julia `Pkg` mode by press <kbd>]</kbd> and then <kbd>enter</kbd> :

```julia
(@v1.10) pkg> up
```

## 04. More backends

If you want to use GPUs from Nvidia, AMD, Apple or Intel, please install the follows:

```julia
# just choose the one you want to use
(@1.10) Pkg> add CUDA    # Nvidia
(@1.10) Pkg> add AMDGPU  # AMD
(@1.10) Pkg> add Metal   # Apple
(@1.10) Pkg> add oneAPI  # Intel
```

Please go to their documentation pages if you have any questions during the installation.

Taking CUDA.jl as an example, it will download CUDA Toolkit by itself (if you didn't choose the local CUDA toolkit). You can use this to check if CUDA.jl is ready on your system:

```julia
(@v1.10) pkg> test CUDA
┌ Info: System information:
│ CUDA runtime 12.5, artifact installation
│ CUDA driver 12.6
│ NVIDIA driver 550.54.15, originally for CUDA 12.4
│ 
│ CUDA libraries: 
│ - CUBLAS: 12.5.3
│ - CURAND: 10.3.6
│ - CUFFT: 11.2.3
│ - CUSOLVER: 11.6.3
│ - CUSPARSE: 12.5.1
│ - CUPTI: 2024.2.1 (API 23.0.0)
│ - NVML: 12.0.0+550.54.15
│ 
│ Julia packages: 
│ - CUDA: 5.4.3
│ - CUDA_Driver_jll: 0.9.2+0
│ - CUDA_Runtime_jll: 0.14.1+0
│ 
│ Toolchain:
│ - Julia: 1.10.4
│ - LLVM: 15.0.7
│ 
│ 1 device:
└   0: NVIDIA GH200 480GB (sm_90, 94.498 GiB / 95.577 GiB available)

...
```