### Instructions for installation in OLCF Titan cluster
The instructions below refer to release v0.4
```
#!bin/bash

# Requirements for GPU compilation:
# - CUDA
# - OpenCL kernels
# - OpenCL support for CUDA

module load cudatoolkit/7.5.18-1.0502.10743.2.1
#
# Create subdirectory build/include/
#
# Edit file "fast_protein_cluster.cpp" and in lines 67 and 68 replace
# string "/usr/local/cuda/include" with
# string "/ccs/proj/bip141/sw/titan/fast_protein_cluster/v0.4/build/include"  # Notice "v0.4"
#
# Edit file "Makefile" and:
# - Lines 51 and 52 should be:
#    OPENCLINCLUDE=/opt/nvidia/cudatoolkit7.5/7.5.18-1.0502.10743.2.1/include
#    OPENCLINCLUDELOCAL=/ccs/proj/bip141/sw/titan/fast_protein_cluster/v0.4/build/include  # Notice "v0.4"
# - Line 56 should be:
#    OPENCLLIB=/opt/nvidia/cudatoolkit7.5/7.5.18-1.0502.10743.2.1/lib64
# - Lines 74 and 75 should be:
#    /bin/cp tmscore.cl $(OPENCLINCLUDELOCAL)/tmscore.cl
#    /bin/cp rmsd.cl $(OPENCLINCLUDELOCAL)/rmsd.cl
#
make clean
make SSE3=1 GPU=1 NVIDIA=1
```




