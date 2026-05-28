# pbrt-v4 Smoke Test on s93

Paths used on the server:

- Source: `$HOME/projects/pbrt-v4`
- Build: `$HOME/projects/pbrt-v4-build`
- GPU build: `$HOME/projects/pbrt-v4-gpu-build`
- Runs: `$HOME/projects/pbrt-v4-runs`
- OptiX headers: `$HOME/projects/optix-dev-v9.0.0`

Environment observed:

- Host: `s93`
- OS: Ubuntu 24.04.3 LTS
- pbrt-v4 commit: `7154d82`
- CMake: 3.28.3
- GCC/G++: 13.3.0
- GPU: 2x NVIDIA RTX PRO 6000 Blackwell Max-Q Workstation Edition, driver 580.95.05, 97887 MiB each
- CUDA compiler: `/usr/local/cuda-13.0/bin/nvcc`
- OptiX headers: NVIDIA `optix-dev` v9.0.0, commit `fff65c2`

Configure command:

```sh
cmake -S pbrt-v4 -B pbrt-v4-build \
  -DCMAKE_BUILD_TYPE=Release \
  -DGLFW_BUILD_WAYLAND=OFF \
  -DGLFW_BUILD_X11=ON
```

Build command:

```sh
cmake --build pbrt-v4-build --target pbrt_exe -j16
```

Smoke render command:

```sh
cd "$HOME/projects/pbrt-v4-runs/smoke-test"
../../pbrt-v4-build/pbrt --quick --spp 1 --outfile minimal-sphere.png minimal-sphere.pbrt
```

GPU configure command:

```sh
export CUDA_PATH=/usr/local/cuda-13.0
export CUDA_HOME=/usr/local/cuda-13.0
export PATH=/usr/local/cuda-13.0/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda-13.0/lib64:${LD_LIBRARY_PATH:-}

cmake -S pbrt-v4 -B pbrt-v4-gpu-build \
  -DCMAKE_BUILD_TYPE=Release \
  -DGLFW_BUILD_WAYLAND=OFF \
  -DGLFW_BUILD_X11=ON \
  -DCMAKE_CUDA_COMPILER=/usr/local/cuda-13.0/bin/nvcc \
  -DCMAKE_CUDA_HOST_COMPILER=/usr/bin/g++ \
  -DPBRT_OPTIX_PATH="$HOME/projects/optix-dev-v9.0.0" \
  -DPBRT_GPU_SHADER_MODEL=sm_120
```

GPU build command:

```sh
cmake --build pbrt-v4-gpu-build --target pbrt_exe -j12
```

GPU smoke render command:

```sh
cd "$HOME/projects/pbrt-v4-runs/smoke-test"
../../pbrt-v4-gpu-build/pbrt --gpu --gpu-device 0 --quick --spp 1 \
  --outfile minimal-sphere-gpu.png minimal-sphere.pbrt
```

Notes:

- The original CPU build is still available at `$HOME/projects/pbrt-v4-build`.
- The GPU build uses CUDA 13.0 from `/usr/local/cuda-13.0`; no `sudo` was used.
- The login shell does not put CUDA on `PATH`, so export the CUDA variables above before rebuilding.
- The GPU build has a local compatibility patch saved at `$HOME/projects/pbrt-v4-runs/pbrt-v4-cuda13-optixir.patch`.
- The patch makes pbrt-v4 embed CUDA 13 OptiX IR safely and disables CUDA 13 CCCL float128/int128 support for device compilation.
- `GLFW_BUILD_WAYLAND=OFF` avoids the missing `wayland-scanner` dependency while keeping X11 support enabled.
- The smoke render completed successfully and produced `minimal-sphere.png`, a 32x32 PNG because `--quick` reduces the configured 128x128 film for faster testing.
- The GPU smoke render completed successfully and produced `minimal-sphere-gpu.png`; pixel statistics matched the CPU smoke image.
