```
packages:
  boost:
    variants: [+mpi]
  cairo:
    variants: [+X]
  cgns:
    variants: [+mpi]
#  cmake:
#    version: [3.12.1]
#    modules:
#      cmake@3.12.1: cmake/3.12.1
#    buildable: False
  cuda:
    version: [10.1]
    modules:
      cuda@10.1: cuda/10.1
      cuda@9.2: cuda/9.2
    buildable: False
#  curl:
#    paths:
#      curl@7.29.0: /
#    buildable: False
  graphviz:
    variants: [+pangocairo]
  gtkplus:
    variants: [+X]
  hdf5:
    variants: [+mpi]
  hypre:
    variants: [+mpi~internal-superlu]
    providers:
      blas: [netlib-lapack]
  intel-mpi:
    version: [5.1.1]
    modules:
      intel-mpi@2018.3 arch=linux-centos7-x86_64: impi/5.1.1.109
      # intel-mpi@2018.3 arch=knl: impi/5.1.1.109-mic
    buildable: False
  llvm:
    variants: build_type=Release
  m4:
    version: [1.4.16]
    paths:
      m4@1.4.16: /
  matio:
    variants: [+hdf5]
  moab:
    variants: [+mpi^netlib-lapack]
  netlib-scalapack:
    providers:
      blas: [netlib-lapack]
  openmpi:
    version: [3.1.3]
    modules:
      openmpi @ 3.1.3 % gcc @ 8.2.0 arch=linux-rhel7-aarch64:  openmpi/3.1.3-gcc_8.2.0
      openmpi @ 3.1.3 % gcc @ 7.3.0 arch=linux-centos7-x86_64: openmpi/3.1.3-gcc_7.3.0
      openmpi @ 3.1.3 % gcc @ 7.3.0 arch=linux-rhel7-ppc64le:  openmpi/p9/3.1.3-gcc_7.3.0
#      openmpi @ 3.1.2 % xl @ 13.1.7:  openmpi/2.1.2-xlc_13.1.7-xlf_15.1.7-beta2
    buildable: false
#  openssl:
#    paths:
#      openssl: /usr/bin
#    buildable: false
  papi:
    version: [5.6.1]
    modules:
      papi@5.6.1: papi/5.6.1
    buildable: False
  pango:
    variants: [+X]
  paraview:
    version: [5.4.0-osmesa]
    modules:
      paraview@5.5.2-osmesa: paraview/5.5.2-osmesa
      paraview@5.5.1-osmesa: paraview/5.5.1-osmesa
      paraview@5.4.0-osmesa: paraview/5.4.0-osmesa
    variants: [+mpi, +osmesa, +python]
    buildable: False
  parmetis:
    variants: [build_type=Release]
  perl:
    paths:
      perl@5.16.3: /
    buildable: False
  petsc:
    variants: [+boost+hdf5+mpi]
#  python:
#    version: [3.5.1]
#    modules:
#      python@2.7.14: python/2.7.14
#      python@3.5.1: python/3.5.1
#    buildable: False
  py-gnuplot:
    providers:
      blas: [netlib-lapack]
  py-numpy:
    providers:
      blas: [netlib-lapack]
  qt:
    variants: [+phonon+dbus]
  superlu-dist:
    version: [5.2.2]
    providers:
      blas: [netlib-lapack]
  trilinos:
    # spack install trilinos host_arch=HSW cxxflags='-fpermissive'
    # host_arch=HSW or Power9
    # variants: [+cuda+amesos2+hdf5+hypre+intrepid2+isorropia+kokkos_enable_cuda_lambda+kokkos_enable_cuda_uvm+kokkos_enable_rdc+openmp+nox+phalanx+shards+shared+shylu+superlu-dist+teko+tempus~mumps~suite-sparse build_type=Release gpu_arch=Volta70]
    variants: [+amesos2+hdf5+hypre+nox+shared+superlu-dist~mumps~suite-sparse build_type=Release]
    providers:
      blas: [netlib-lapack]
  vtk:
    variants: [+qt+python]
  zlib:
    paths:
      zlib@1.2.3 arch=linux-redhat6-x86_64: /usr
      zlib@1.2.5 arch=linux-redhat7-x86_64: /usr
      # some packages might need a newer zlib on toss2 machines
      # zlib@1.2.8 arch=linux-redhat6-x86_64: /usr/projects/packages/user_contrib/spack.20170926/opt/spack/linux-rhel6-x86_64/gcc-4.4.7/zlib-1.2.8-as3samklkyi5ce2wuotz7uyttfksydj3
    buildable: False
````