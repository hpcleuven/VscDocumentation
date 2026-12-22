.. _compiling_software:

Compiling software
==================

Some software distributed as source code must be **compiled** before it can run on a computer. 
Compilation translates human-readable source code into machine code that the system can execute.

Many scientific applications written in low-level languages such as C, C++, or Fortran require compilation. 
Other languages such as Rust or Go also compile programs into binaries, but often provide built-in tools that automate much of the process.

Common examples:

+-----------+----------------------------+----------------------+
| Language  | Compiler examples          | Package manager/tool |
+===========+============================+======================+
| Fortran   | gfortran, ifort/ifx, flang | fpm                  |
+-----------+----------------------------+----------------------+
| C         | gcc, icc/icx, clang        | conan                |
+-----------+----------------------------+----------------------+
| C++       | g++, icpc/icpx, clang++    | conan                |
+-----------+----------------------------+----------------------+
| Rust      | rustc                      | cargo                |
+-----------+----------------------------+----------------------+
| Go        | go build                   | built-in             |
+-----------+----------------------------+----------------------+

.. contents:: In this section:
   :local:
   :depth: 1
   :backlinks: none

Before you start
----------------

Compiling software on an HPC cluster differs from compiling on a
personal machine. The guidelines below can help you avoid common problems.

Compile on compute nodes
^^^^^^^^^^^^^^^^^^^^^^^^

Compilation can be computationally intensive, especially for large projects. 
Compilation should be performed on **compute nodes** instead of login nodes.

Different compilation and optimization strategies can be used depending on
the performance and portability requirements of your code:

- Architecture-specific optimization (best performance):

  Compile on a compute node in the partition where you intend to run your
  jobs, using a compilation option such as ``-march=native``. This allows
  the compiler to take advantage of the CPU features available on that node.
  The resulting binaries may not run on nodes with different CPU
  microarchitectures. We recommend organizing your software installations
  by CPU architecture and operating system using the environment variables
  ``$VSC_ARCH_LOCAL`` and ``$VSC_OS_LOCAL``.

- Compatibility across architectures (best portability):

  If your software needs to run on nodes with different CPU microarchitectures,
  select a compilation target supported by all intended execution nodes.
  For x86-64 processors, compilation options such as ``-march=x86-64-v2``,
  ``-march=x86-64-v3`` and ``-march=x86-64-v4`` target different levels
  of CPU features (see the 
  `GCC documentation <https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html>`__
  for more information). Consult the hardware documentation of the target
  clusters before selecting a compilation target. Note that greater
  compatibility may come at the expense of performance.
  The available compilation options may vary depending on the compiler and its
  version. Consult the corresponding compiler documentation for more information.

Read the documentation
^^^^^^^^^^^^^^^^^^^^^^

Most projects include documentation describing how to build the software. 
This documentation usually lists required dependencies, build steps, and optional features.

Reading it first often prevents unnecessary troubleshooting.

Use a build environment module
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

On VSC clusters, build environment modules are available and can be very useful when compiling software.
These modules provide a ready-to-use development environment with a consistent compiler toolchain (for example ``foss`` or ``intel``).

It is recommended to load a build environment module before compiling software:

.. code-block:: bash

   module load buildenv/<toolchain>

Loading a build environment typically:

* Loads the compiler and common libraries (MPI, math libraries, etc.)
* Defines optimized compiler flags such as ``$CFLAGS`` and ``$FFLAGS``
* Sets environment variables such as ``$CPATH`` and ``$LIBRARY_PATH`` so build systems can find headers and libraries
* Ensures a controlled and reproducible build setup

Additional build tools can also be loaded if needed, for example ``CMake``, ``Ninja``, ``Meson``, or ``pkgconf``.

Adding binaries to your `$PATH`
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Once the software is compiled and the executable is available, you may want to run it from any directory without specifying its full path.
This can be done by adding the directory containing the binary to your ``$PATH``.

For example:

.. code-block:: bash

   export PATH=/path/to/software/bin:$PATH

You can verify which executable is being used with ``which <command>``.
When running your compiled software, you may also need to load the same
compiler, MPI and dependency modules used during compilation. Adding the
executable to your PATH alone may not be sufficient if the software depends on
shared libraries provided by these modules.

Build systems
-------------

Many projects use **build systems** to automate compilation,
manage dependencies and link libraries. This avoids having to compile
and link individual source files manually.

Building software typically involves three steps:

- **Configuration**: detect the available compilers and libraries, select
  build options and specify the installation directory.

- **Compilation**: compile and link the source code into executables
  and libraries.

- **Installation**: copy the resulting executables, libraries and other
  required files to the installation directory.

Not all build systems require separate configuration and installation
steps.

Below are some commonly used build systems and build tools that you may
encounter when compiling scientific software.

Recognizing build systems
^^^^^^^^^^^^^^^^^^^^^^^^^

The files present in a project directory can often indicate which commands should be used to build the software.
The table below shows some common examples, but real projects may vary.

+-------------------------------+---------------------------+------------------------------+------------------------------+------------------+
| Files in the source directory | Configure step            | Build step                   | Install step                 | Module(s) to load|
+===============================+===========================+==============================+==============================+==================+
| configure / Makefile          | ``./configure``           | ``make``                     | ``make install``             | make             |
|                               | *(needs configure script)*|                              |                              |                  |
+-------------------------------+---------------------------+------------------------------+------------------------------+------------------+
| build.ninja                   | *(None)*                  | ``ninja``                    | ``ninja install``            | Ninja            |
+-------------------------------+---------------------------+------------------------------+------------------------------+------------------+
| CMakeLists.txt                | ``cmake`` /               | ``make`` /                   | ``make install`` /           | CMake +          |
|                               | ``cmake -G Ninja``        | ``ninja``                    | ``ninja install``            | make/Ninja       |
+-------------------------------+---------------------------+------------------------------+------------------------------+------------------+
| SConstruct                    |                       ``scons``                          | ``scons install``            | SCons *          |
+-------------------------------+---------------------------+------------------------------+------------------------------+------------------+
| meson.build                   | ``meson setup builddir``  | ``meson compile -C builddir``| ``meson install -C builddir``| Meson            |
+-------------------------------+---------------------------+------------------------------+------------------------------+------------------+
| Cargo.toml                    |                           | ``cargo build --release``    | ``cargo install``            | Rust             |
+-------------------------------+---------------------------+------------------------------+------------------------------+------------------+
| go.mod                        |                      ``go build``                        | ``go install``               | Go               |
+-------------------------------+---------------------------+------------------------------+------------------------------+------------------+
| setup.py /                    |                           | ``pip install``              |                              | Python           |
| requirements.txt /            |                           |                              |                              |                  |
| pyproject.toml                |                           |                              |                              |                  |
+-------------------------------+---------------------------+------------------------------+------------------------------+------------------+

\*Not available on all VSC clusters


Make
^^^^

`GNU Make <https://www.gnu.org/software/make/>`__ is a widely used build
tool that automates the compilation process based on a set of instructions
defined in a Makefile.

Projects using Make typically contain a ``Makefile`` in the project
directory. To compile the software, it is often enough to run ``make``.
Some projects also provide a ``make install`` command.

CMake
^^^^^

`CMake <https://cmake.org/>`__ is a build system generator that generates
build files for other build tools, such as Make or Ninja.

Projects using CMake typically contain a ``CMakeLists.txt`` file in the
project directory.

A common workflow is to create a separate build directory, configure the
project with ``cmake``, and then compile it:

.. code-block:: bash

   mkdir builddir
   cd builddir
   cmake ..
   make

Ninja
^^^^^

`Ninja <https://ninja-build.org/>`__ is a lightweight build tool designed
for fast and efficient builds. Unlike Make, Ninja is primarily intended
to use build files generated by other tools, such as CMake or Meson.

Ninja uses a file called ``build.ninja`` containing the instructions
required to build the software.

To build a CMake project using Ninja instead of Make, run the following
commands from the project directory:

.. code-block:: bash

   mkdir builddir
   cd builddir
   cmake -G Ninja ..
   ninja


Meson
^^^^^

`Meson <https://mesonbuild.com/>`__ is a build system designed to simplify
software configuration and provide fast builds. It typically uses Ninja
as its underlying build tool.

Projects using Meson typically contain a ``meson.build`` file in the
project directory.

A typical build workflow is:

.. code-block:: bash

   meson setup builddir
   cd builddir
   meson compile

Parallel compilation
^^^^^^^^^^^^^^^^^^^^

Many build tools support parallel compilation, which can significantly
reduce build times.

Make, Ninja, Cargo and Meson support the ``-j`` option to specify the
maximum number of parallel build jobs. Unlike Make, Ninja and Cargo perform
parallel builds by default.

When compiling software on the HPC, make sure that the number of
parallel build jobs does not exceed the number of CPUs allocated to
your job.

Example: building with CMake and Ninja
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Example installation workflow:

.. code-block:: bash

   git clone https://github.com/tblite/tblite.git
   cd tblite
   git switch --detach v0.5.0

Load required modules:

.. code-block:: bash

   module load buildenv/default-foss-2024a
   module load Ninja/1.12.1-GCCcore-13.3.0
   module load CMake/3.31.8-GCCcore-13.3.0

Configure the build:

.. code-block:: bash

   cmake -B _build -G Ninja \
     -DCMAKE_INSTALL_PREFIX=$VSC_SCRATCH/my_software/$VSC_OS_LOCAL/$VSC_ARCH_LOCAL/tblite

Compile and install:

.. code-block:: bash

   ninja -C _build -j "$SLURM_CPUS_PER_TASK"
   ninja -C _build -j "$SLURM_CPUS_PER_TASK" install

Add the binaries to your PATH:

.. code-block:: bash

   export PATH=$VSC_SCRATCH/my_software/$VSC_OS_LOCAL/$VSC_ARCH_LOCAL/tblite/bin:$PATH

Language-specific compilation: Rust and Go
------------------------------------------

Compiling Rust software
^^^^^^^^^^^^^^^^^^^^^^^

Rust projects are typically built using **Cargo**, the Rust build system and package manager.

The following describes a typical workflow.

Load a Rust module:

.. code-block:: bash

   module load Rust/<version>

Obtain the source code (for example from a Git repository) using ``git clone <repository-url>``. 
If needed, switch to the version you want to build using ``git switch --detach <version-tag>`` inside the cloned directory.

Rust projects normally contain a file named ``Cargo.toml``.  
This file contains metadata and dependencies for the project.

If a ``Cargo.lock`` file is not present in the project, it is recommended to generate one to ensure reproducible builds:

.. code-block:: bash

   cargo generate-lockfile

Build the project using ``cargo build --release --locked``. 
The compiled binary is typically located in ``target/release/`` and can be executed directly with ``./target/release/<program>``.

Additional considerations
~~~~~~~~~~~~~~~~~~~~~~~~~

- CPU architecture

By default Rust builds for a **baseline architecture** such as x86-64.  
You can enable CPU-specific optimizations:

.. code-block:: bash

   export RUSTFLAGS="-C target-cpu=native"
   cargo build --release

Note that binaries optimized for a specific CPU may not run on older or different CPUs.

- Home directory usage

Cargo stores downloaded dependencies and cached data in ``$HOME/.cargo`` by default.
Since the home directory on HPC systems is typically small, it is recommended
to redirect it:

.. code-block:: bash

   export CARGO_HOME=$VSC_DATA/cargo

or create a symbolic link:

.. code-block:: bash

   ln -s $VSC_DATA/.cargo $HOME/.cargo


Compiling Go software
^^^^^^^^^^^^^^^^^^^^^

Go has a built-in build system and dependency management.

The following describes a typical build workflow.

Load a Go module:

.. code-block:: bash

   module load Go/1.23.6

Obtain the source code (for example from a Git repository) using ``git clone <repository-url>``. 
If needed, switch to the version you want to build using ``git switch --detach <version-tag>`` inside the cloned directory.

Go projects contain a ``go.mod`` file describing dependencies.

Prepare dependencies:

.. code-block:: bash

   go mod tidy

Compile the software:

.. code-block:: bash

   go build -o ./bin/<program> ./

Additional considerations
~~~~~~~~~~~~~~~~~~~~~~~~~

- CPU architecture

Go builds typically target a baseline architecture (for example ``amd64``), producing binaries that run on most systems rather than being optimized for a specific CPU.

- Home directory usage

Go stores build data in ``$HOME`` by default.  
To avoid filling your home directory:

.. code-block:: bash

   export GOPATH=$VSC_DATA/go
   export GOCACHE=$VSC_DATA/go-build


Manual compilation
------------------

Compiling software manually (without build tools) is uncommon and usually only done by developers.

Manual compilation typically involves compiling source files into object
files and linking them together to create an executable.

For example, using GCC to compile a C program:

.. code-block:: bash

   gcc -O2 -c functions.c
   gcc -O2 -c program.c
   gcc program.o functions.o -o program

The ``-c`` option compiles each source file into an object file without
linking. The ``-O2`` option enables compiler optimizations. The final
command links the object files into an executable called ``program``,
which can then be run using ``./program``.

Real scientific software is significantly more complex and rarely built this
way. For projects with multiple source files and external dependencies,
using a build system is generally recommended.


When to contact support
-----------------------

Building software from source can be challenging because:

* dependencies may be missing
* the correct compiler toolchain may not be obvious
* the build system may require cluster-specific configuration

If you are unable to build a package yourself, please contact the HPC support team.  
The correct contact address depends on the cluster you are using; see
`the VSC contact page <https://docs.vscentrum.be/contact_vsc.html>`_ for the appropriate support email.

When contacting support, please include:

* a link to the source code
* the version you want to build
* the error messages from the build process
