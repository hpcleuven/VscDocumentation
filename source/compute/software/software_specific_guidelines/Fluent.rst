Ansys Fluent
~~~~~~~~~~~~

.. important::

   Ansys Fluent is a proprietary commercial software. VSC sites **do not
   provide licenses** for it. Research groups or departments can bring their
   own license to use this software on our HPC clusters.

Ansys Fluent is a computational fluid dynamics (CFD) software package
used to simulate fluid flow, heat transfer, chemical reactions and other
related physical phenomena.

On VSC clusters, Ansys Fluent may be available through two different
software modules:

- ``FLUENT``: the Ansys Fluids package, primarily including Fluent and
  related fluid simulation tools.
- ``ANSYS``: the broader Ansys product suite, which may include Fluent,
  Mechanical, CFX and other components.

The available modules and their included components depend on the cluster
and software version.

Licensing
---------

Ansys Fluent is commercial software and requires a valid license.
License availability and access conditions depend on your institution.

If the license server is not already configured in your environment,
you may need to specify it using the ``ANSYSLMD_LICENSE_FILE`` environment
variable:

.. code-block:: bash

   export ANSYSLMD_LICENSE_FILE=port@hostname

Make sure that your license supports the number of solver processes
required for your simulation.

Make sure that your license server is running and that the required license
ports are accessible from the HPC cluster. If additional firewall ports
need to be opened, please contact your local HPC support team.

Software modules
----------------

Ansys Fluent bundles its main runtime dependencies, including its own
MPI implementations, and generally does not require additional compiler
or MPI modules.

You can check which versions are available on your cluster using:

.. code-block:: bash

   module avail FLUENT
   module avail ANSYS

Load the appropriate module before launching Fluent, for example:

.. code-block:: bash

   module load FLUENT/2025R1

Interactive use
---------------

Ansys Fluent can be used interactively to prepare simulations, configure
solver settings and visualize results.

We recommend using a Desktop session on an :ref:`Open OnDemand portal <ood>`
to run Fluent interactively. 

After loading the appropriate software module, launch Fluent using:

.. code-block:: bash

   fluent

Where available, you can use the dedicated
:ref:`Open OnDemand Fluent application <ood_fluent>`.

The Fluent Launcher allows you to select the solver dimension, precision,
number of solver processes and MPI implementation.

Make sure that the number of solver processes does not exceed the number
of CPU cores allocated to your interactive session.

.. important::

   For computationally intensive simulations, we recommend running Fluent
   in batch mode.

Running Fluent in batch mode
----------------------------

Batch mode allows simulations to run without a graphical user interface,
making it particularly suitable for computationally intensive jobs on
the HPC.

To run a Fluent simulation in batch mode, you typically need:

- A case file (``.cas`` or ``.cas.h5``) containing the simulation setup.
- A data file (``.dat`` or ``.dat.h5``) if restarting an existing simulation.
- A journal file (``.jou``) containing the commands that Fluent should
  execute.

Journal files can be created manually using Fluent's Text User Interface
(TUI) commands or recorded during an interactive Fluent session.

A journal file typically contains instructions to read the case file,
initialize or restart the solution, perform iterations or time steps,
save the results and exit Fluent.

Single-node jobs
^^^^^^^^^^^^^^^^

The following example Slurm job script runs a three-dimensional,
double-precision Fluent simulation using 16 CPU cores on a single
compute node.

.. code-block:: bash

   #!/bin/bash -l
   #SBATCH --job-name=fluent
   #SBATCH --time=24:00:00
   #SBATCH --nodes=1
   #SBATCH --ntasks=16
   #SBATCH --cpus-per-task=1

   module load FLUENT/2025R1

   fluent 3ddp -g -t"$SLURM_NTASKS" -i job.jou > fluent.log 2>&1

The following Fluent command line options are used:

- ``3ddp``: three-dimensional, double-precision solver.
- ``-g``: run without a graphical user interface.
- ``-t``: specify the number of solver processes.
- ``-i``: specify the journal file.

The standard output and error messages are redirected to the
``fluent.log`` file.

Multi-node jobs
^^^^^^^^^^^^^^^

Multi-node jobs should preferably be carried out on cluster partitions
equipped with a high-speed network interconnect, such as InfiniBand.

For multi-node execution, Fluent needs information about the compute
nodes allocated to the job. This can be provided through a host file
generated from the job allocation.

The following example Slurm job script runs Fluent across two compute
nodes, using 32 CPU cores per node.

.. code-block:: bash

   #!/bin/bash -l
   #SBATCH --job-name=fluent
   #SBATCH --time=24:00:00
   #SBATCH --nodes=2
   #SBATCH --ntasks-per-node=32
   #SBATCH --cpus-per-task=1

   module load FLUENT/2025R1

   HOSTFILE=$(mktemp)
   trap 'rm -f "$HOSTFILE"' EXIT

   scontrol show hostnames "$SLURM_JOB_NODELIST" | 
       awk -v n="$SLURM_NTASKS_PER_NODE" '{print $0 ":" n}' > "$HOSTFILE"

   fluent 3ddp -g -t"$SLURM_NTASKS" -cnf="$HOSTFILE" 
       -i job.jou > fluent.log 2>&1

The ``-cnf`` option specifies the host file containing the allocated
compute nodes and the number of solver processes per node.

Adjust the software module, computational resources, partition and
account according to the cluster you are using and the requirements
of your simulation.

On clusters using Torque, the allocated nodes are listed in the file
specified by ``$PBS_NODEFILE``. The job resource directives and Fluent
launch command should be adapted accordingly.

Depending on the cluster and Fluent version, additional MPI and network
settings may be required, as described below.

MPI and network settings
------------------------

Ansys Fluent includes its own MPI implementations for parallel
execution. Intel MPI is the default MPI implementation in many Fluent releases.

Depending on the cluster configuration and software version, Fluent
may encounter MPI startup or communication problems.

Intel MPI
^^^^^^^^^

On some VSC clusters, environment variables inherited from the HPC
software environment may interfere with Fluent's bundled Intel MPI
implementation.

If you encounter MPI startup problems, the following settings may help:

.. code-block:: bash

   export I_MPI_HYDRA_BOOTSTRAP=ssh
   unset I_MPI_HYDRA_BOOTSTRAP_EXEC_EXTRA_ARGS

These settings instruct Intel MPI to use SSH for launching processes
and remove potentially incompatible bootstrap arguments.

For single-node jobs, you can also restrict Intel MPI communication
to shared memory:

.. code-block:: bash

   export I_MPI_FABRICS=shm

This avoids the initialization of network communication libraries.

For multi-node jobs, network communication must remain enabled.
The appropriate communication settings depend on the cluster hardware
and the MPI version bundled with Fluent. For example, multi-node jobs using
a partition equipped with InfiniBand can explicitly select this interconnect
using the ``-pinfiniband`` option, where supported by the Fluent version.


Open MPI
^^^^^^^^

You can also use Fluent's bundled Open MPI implementation, where supported.

When using the graphical Fluent Launcher, select
**Parallel Settings > MPI Types > openmpi**.

When running Fluent from the command line, specify the
``-mpi=openmpi`` option. For example:

.. code-block:: bash

   fluent 3ddp -g -mpi=openmpi -t"$SLURM_NTASKS" 
       -i job.jou > fluent.log 2>&1

For multi-node jobs, also provide the host file using the ``-cnf``
option, as shown in the previous example.

Cluster-specific settings
^^^^^^^^^^^^^^^^^^^^^^^^^

.. tab-set::
   :sync-group: vsc-sites

   .. tab-item:: UGent
      :sync: ug

      If you encounter MPI startup problems on Tier-1 Hortense when using Intel MPI,
      the following additional settings may be required:

      .. code-block:: bash

         unset SLURM_EXPORT_ENV
         export I_MPI_COLL_EXTERNAL=0


The required MPI and network settings may differ between clusters and
Fluent versions. If you encounter MPI startup or communication problems,
consult the cluster-specific documentation or contact your local HPC
support team.

Avoid loading additional MPI or communication library modules unless
required for your specific configuration, as these may interfere with
the libraries bundled with Fluent.

Further information
-------------------

For more information about Fluent, journal files, solver settings and
parallel execution, users with an Ansys account and the appropriate access permissions
can consult the official `Ansys documentation <https://ansyshelp.ansys.com/>`__.

If you encounter problems running Fluent on the HPC, please contact
your local HPC support team.
