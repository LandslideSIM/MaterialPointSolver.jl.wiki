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

## 02. Add package

Please enter julia `Pkg` mode by press <kbd>]</kbd> and then <kbd>enter</kbd> :

```julia
julia> ]
(@1.10) Pkg> add MaterialPointSolver
```

## 03. Update package

Please enter julia `Pkg` mode by press <kbd>]</kbd> and then <kbd>enter</kbd> :

```julia
(@v1.10) pkg> up
```

## 04. Remove pacakge

```julia
(@v1.10) pkg> rm MaterialPointSolver
```

## 05. Use more backends

If you want to use GPUs from Nvidia, AMD, Apple or Intel, please install the follows:

```julia
# just choose the one you want to use
(@1.10) Pkg> add CUDA    # Nvidia
(@1.10) Pkg> add AMDGPU  # AMD
(@1.10) Pkg> add Metal   # Apple
(@1.10) Pkg> add oneAPI  # Intel
```

Please go to their documentation pages if you have any questions during the installation.

Take CUDA.jl as an example, it will download CUDA Toolkit by itself (if you didn't choose the local CUDA toolkit). You can use this to check if CUDA.jl is ready on your system:

```julia
(@v1.10) pkg> test CUDA
```