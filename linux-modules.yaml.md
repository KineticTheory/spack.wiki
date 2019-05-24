```
modules:
  enable::
    - tcl
  tcl:
    hash_length: 0
    naming_scheme: '${PACKAGE}/${VERSION}-${COMPILERNAME}-${COMPILERVER}'
    blacklist:
      - autoconf
      - automake
      - bzip2
      - curl
      - diffutils
      - expat
      - glm
      - libarchive
      - libbsd
      - libiconv
      - libsigsegv
      - libtool
      - libuv
      - libxml2
      - lz4
      - lzo
      - m4
      - ncurses
      - nettle
      - openssl
      - perl
      - pkgconf
      - rhash
      - xz
      - zlib
    eospac:
      environment:
        set:
          SESPATHU: /usr/projects/eos
          SESAMEPATH: /usr/projects/eos
#      filter:
#        environment_blacklist: ['PATH']
    all:
      environment:
        set:
          SPACK_MODULE_PACKAGE: "${PACKAGE}"
          SPACK_MODULE_VERSION: "${VERSION}"
          SPACK_MODULE_PREFIX: "${PREFIX}"
          SPACK_MODULE_SPEC: "${SPEC}"
          SPACK_MODULE_HASH: "${HASH}"
          SPACK_MODULE_ARCHITECTURE: "${ARCHITECTURE}"
          SPACK_MODULE_COMPILERNAME: "${COMPILERNAME}"
          SPACK_MODULE_COMPILERVER: "${COMPILERVER}"
#          SPACK_MODULE_COMPILERFLAGS: "${COMPILERFLAGS}"
      filter:
        environment_blacklist: [MANPATH, ACLOCAL_PATH, LIBRARY_PATH, LD_LIBRARY_PATH, CPATH, PKG_CONFIG_PATH]
      suffixes:
        '^cuda@10.1': cuda-10.1
        '^cuda@10.0': cuda-10.0
        '^cuda@9.2': cuda-9.2
        '^cuda@9.1': cuda-9.1
        '^openmpi@3.1.3': openmpi-3.1.3
        '^openmpi@3.1.2': openmpi-3.1.2
        '^openmpi@2.1.2': openmpi-3.1.2
        '^netlib-lapack@3.8.0': lapack-3.8.0
  prefix_inspections:
    bin:
      - PATH
    man:
      - MANPATH
    share/man:
      - MANPATH
    share/aclocal:
      - ACLOCAL_PATH
    lib:
      - LIBRARY_PATH
    lib64:
      - LIBRARY_PATH
    include:
      - CPATH
    lib/pkgconfig:
      - PKG_CONFIG_PATH
    lib64/pkgconfig:
      - PKG_CONFIG_PATH
    '':
      - CMAKE_PREFIX_PATH
```