
STAR-CCM+
=========

.. important::

<<<<<<< HEAD:source/compute/software/software_specific_guidelines/STAR-CCM+.rst
   STAR-CCM+ is proprietary commercial software developed by Siemens.
   VSC sites **do not provide licenses** for it. Research groups or
   departments can bring their own license to use this software on our HPC clusters.
=======
   The VSC sites do not provide licenses for STAR-CCM+. Research groups or departments can
   bring their own license to use this software on our HPC clusters.
>>>>>>> d5855be75afb08ebf7e8ebdbcfb593fa41a57a8c:source/compute/software/software_specific_guidelines/STAR-CCM.rst


STAR-CCM+ bundles all its dependencies and does not need any additional
software module beyond its own ``STAR-CCM+/xxxx`` module to work.

Multi-node jobs should be carried out on cluster partitions with a high-speed
InfiniBand interconnect. Network communication is automatically handled by the
OpenMPI backend bundled in STAR-CCM+, which works well on our HPC clusters with
default settings.

The following is an example job script to run STAR-CCM+ simulations in parallel
and in *batch* mode, which is a non-interactive mode of operation specially
suited for jobs on the HPC. All you need for this job is a *.sim* file. 
A *.sim* file is a native STAR-CCM+ file containing the simulation setup. 
It can be created using STAR-CCM+ in an Open OnDemand Desktop session on the HPC.
Alternatively, you can also prepare it on your own compute and then
:doc:`uploaded to the cluster <../../../data/transfer>`. 
STAR-CCM+ in batch mode has multiple options, the option ``-batch run,mesh`` runs
the simulation and generates a new *.sim* file with the resulting mesh of the
system.

.. code-block::
   :caption: Example job script to run STAR-CCM+ in parallel batch mode
   :linenos:

   #!/bin/bash
   #SBATCH --job-name=STARCCM-batch
   #SBATCH --output=%x-%j.out
   #SBATCH --time=12:00:00
   #SBATCH --nodes=4
   #SBATCH --ntasks-per-node=2

   module load STAR-CCM+/20.04.008

   MACHINEFILE="$(mktemp)"
   scontrol show hostnames "$SLURM_JOB_NODELIST" > $MACHINEFILE

   SIMFILEPATH="$SLURM_SUBMIT_DIR/my_project_mesh.sim"

   starccm+ -np $SLURM_NTASKS -machinefile $MACHINEFILE -batch run,mesh -load $SIMFILEPATH > $SLURM_JOB_NAME-$SLURM_JOB_ID.log


