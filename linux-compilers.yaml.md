```
compilers:
- compiler:
    environment: {}
    extra_rpaths: []
    flags: {}
    modules:
      - gcc/8.2.0
    operating_system: rhel7
    paths:
      cc:  gcc
      cxx: g++
      f77: gfortran
      fc:  gfortran
    spec: gcc@8.2.0
    target: aarch64
- compiler:
    environment: {}
    extra_rpaths: []
    flags: {}
    modules: []
    operating_system: centos7
    paths:
      cc: /usr/bin/gcc
      cxx: /usr/bin/g++
      f77: /usr/bin/gfortran
      fc: /usr/bin/gfortran
    spec: gcc@4.8.5
    target: x86_64
- compiler:
    environment: {}
    extra_rpaths: []
    flags: {}
    modules:
      - gcc/7.3.0
    operating_system: centos7
    paths:
      cc: gcc
      cxx: g++
      f77: gfortran
      fc: gfortran
    spec: gcc@7.3.0
    target: x86_64
- compiler:
    environment: {}
    extra_rpaths: []
    flags: {}
    modules: []
    operating_system: rhel7
    paths:
      cc: /usr/bin/gcc
      cxx: /usr/bin/g++
      f77: /usr/bin/gfortran
      fc: /usr/bin/gfortran
    spec: gcc@4.8.5
    target: ppc64le
- compiler:
    environment: {}
    extra_rpaths: []
    flags: {}
    modules:
      - gcc/7.3.0
    operating_system: rhel7
    paths:
      cc: gcc
      cxx: g++
      f77: gfortran
      fc: gfortran
    spec: gcc@7.3.0
    target: ppc64le
- compiler:
    environment: {}
    extra_rpaths: []
    flags:
      fflags: -qzerosize
    modules: []
    operating_system: rhel7
    paths:
      cc: /projects/opt/ppc64le/ibm/xlc-16.1.1-rc3/xlC/16.1.1/bin/xlc
      cxx: /projects/opt/ppc64le/ibm/xlc-16.1.1-rc3/xlC/16.1.1/bin/xlC
      f77: /projects/opt/ppc64le/ibm/xlf-16.1.1-rc3/xlf/16.1.1/bin/xlf
      fc: /projects/opt/ppc64le/ibm/xlf-16.1.1-rc3/xlf/16.1.1/bin/xlf95
    spec: xl@16.1
    target: ppc64le
- compiler:
    environment: {}
    extra_rpaths: []
    flags:
      fflags: -qzerosize
    modules:
      - ibm/xlc-16.1.1.2-xlf-16.1.1.2
    operating_system: rhel7
    paths:
      cc: xlc
      cxx: xlc++
      f77: xlf_r
      fc: xlf90_r
    spec: xl@16.1.1.2
    target: ppc64le
- compiler:
    environment: {}
    extra_rpaths: []
    flags: {}
    modules: []
    operating_system: rhel7
    paths:
      cc: /usr/bin/gcc
      cxx: /usr/bin/g++
      f77: /usr/bin/gfortran
      fc: /usr/bin/gfortran
    spec: gcc@4.8.5
    target: aarch64
- compiler:
    environment: {}
    extra_rpaths: []
    flags:
      -stdlib=libc++: null
    modules:
    - llvm/6.0.0
    operating_system: rhel7
    paths:
      cc: /scratch/vendors/spack.20180425/opt/spack/linux-rhel7-x86_64/gcc-4.8.5/llvm-6.0.0-qtihyueuqp7m7meo6lq26yne5f7qoech/bin/clang
      cxx: /scratch/vendors/spack.20180425/opt/spack/linux-rhel7-x86_64/gcc-4.8.5/llvm-6.0.0-qtihyueuqp7m7meo6lq26yne5f7qoech/bin/clang++
      f77: /bin/gfortran
      fc: /bin/gfortran
    spec: clang@6.0.0
    target: x86_64
```