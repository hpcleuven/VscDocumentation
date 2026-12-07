.. _using-eessi:

Using EESSI
===========

The `European Environment for Scientific Software Installations
<https://www.eessi.io>`_ (EESSI, pronounced as "easy") provides an additional
stack of scientific software, alongside central software installations which
are provided locally.  Compared to the local installations, EESSI offers
several advantages to VSC users:

* Since EESSI is a collaboration between many partners within the HPC community, a
  wide range of scientific software is readily available and can be streamed
  on-demand. This means users no longer need to wait for a support team to
  install the software locally, provided the required modules are `available in
  EESSI <https://www.eessi.io/docs/available_software>`_.
* EESSI distributes software using `CernVM-FS <https://cernvm.cern.ch/fs/>`_,
  which provides efficient access to software through caching.
* Because EESSI works on a large range of systems, including laptops, HPC
  clusters and cloud infrastructure, workflows using EESSI software are
  portable.

For more details, have a look at the
`introductory EESSI documentation <https://www.eessi.io/docs/overview>`_. The
remainder of this section will focus on the practical aspects of using EESSI
on the VSC clusters.

.. note::

   To check whether EESSI is available on a cluster, run ``ls /cvmfs/software.eessi.io``.
   If this lists files and directories, EESSI is supported. If it returns
   ``No such file or directory``, EESSI is not available on that cluster.

.. _eessi-setup:

EESSI setup
-----------

Although EESSI is typically installed on all nodes of participating VSC
clusters, the software modules provided by EESSI are not available by default,
and some commands need to be run to set up EESSI in your session.

.. warning::

   Modules from EESSI should not be loaded together with locally installed
   software modules, as mixing the two software stacks may lead to incompatible
   dependencies and unexpected behavior.

.. tab-set::
   :sync-group: vsc-sites

   .. tab-item:: KU Leuven/UHasselt
      :sync: kuluh

      The recommended commands to set up EESSI first make the locally installed
      modules unavailable:

      .. code-block:: shell

         # Force unload any cluster module
         module --force purge
         # Make EESSI available as a module
         unset MODULEPATH
         module use /cvmfs/software.eessi.io/init/modules/
         # Load an EESSI module
         module load EESSI/2025.06

   .. tab-item:: UAntwerpen
      :sync: ua

      The recommended commands to set up EESSI first make the locally installed
      modules unavailable:

      .. code-block:: shell

         # Force unload any cluster module
         module --force purge
         # Make EESSI available as a module
         unset MODULEPATH
         module use /cvmfs/software.eessi.io/init/modules/
         # Load an EESSI module
         module load EESSI/2025.06

   .. tab-item:: UGent
      :sync: ug

      The recommended commands to set up EESSI first make the locally installed
      modules unavailable:

      .. code-block:: shell

         # Force unload any cluster module
         module --force purge
         # Make EESSI available as a module
         unset MODULEPATH
         module use /cvmfs/software.eessi.io/init/modules/
         # Load an EESSI module
         module load EESSI/2025.06

   .. tab-item:: VUB
      :sync: vub

      Loading an EESSI module automatically switches the module environment
      from the central software stack to the EESSI software stack, hiding the
      locally installed modules:

      .. code-block:: shell

         # Load an EESSI module
         module load EESSI/2025.06

   .. tab-item:: Tier-1 sofia
      :sync: sofia

      Loading an EESSI module automatically switches the module environment
      from the central software stack to the EESSI software stack, hiding the
      locally installed modules:

      .. code-block:: shell

         # Load an EESSI module
         module load EESSI/2025.06

These setup commands need to be executed in each session or job script where
you want to use EESSI. The version ``EESSI/2025.06`` used here is only an
example: you can search for other EESSI versions by running
``module avail EESSI``.

.. _eessi-using-modules:

Using EESSI modules
-------------------

After loading an EESSI module, you can use the
``module`` commands as described in the section on
:ref:`module system basics <module_system_basics>`, but now those commands will interact
with the EESSI software stack instead of locally installed modules. For example:

.. code-block:: shell

   module avail GROMACS
   -- /cvmfs/software.eessi.io/versions/2025.06/software/linux/x86_64/intel/skylake_avx512/modules/all --
      GROMACS/2025.2-foss-2025a

The path starting with ``/cvmfs/software.eessi.io`` above the listed
module indicates that the module is provided by EESSI (as opposed to
locally installed modules under ``/apps/${VSC_INSTITUTE}``).
Note that EESSI automatically selects the most appropriate software
stack for the CPU architecture of the node on which the setup
commands are executed.

.. _eessi-switch-back:

Switching back to local modules
-------------------------------

.. tab-set::
   :sync-group: vsc-sites

   .. tab-item:: KU Leuven/UHasselt
      :sync: kuluh

      If for any reason you want to switch back to locally installed modules, you
      can execute the following commands:

      .. code-block:: shell

         # Unload EESSI
         module purge
         # Restore your original modulepath
         unset MODULEPATH
         module use /apps/leuven/etc/modules:/apps/leuven/common/modules/all:/usr/share/lmod/lmod/modulefiles/Core
         # Restore the cluster module, the version depends on the node you are working on
         module load cluster/wice/batch

      or simply start a new session on the cluster.

   .. tab-item:: UAntwerpen
      :sync: ua

      If for any reason you want to switch back to locally installed modules,
      simply start a new session on the cluster.

   .. tab-item:: UGent
      :sync: ug

      If for any reason you want to switch back to locally installed modules, you
      can execute the following commands:

      .. code-block:: shell

         # Unload EESSI
         module purge
         # Restore your original modulepath
         unset MODULEPATH
         module use /etc/modulefiles/vsc
         # Restore the cluster module, the version depends on the node you are working on
         module load cluster/doduo

      or simply start a new session on the cluster.

   .. tab-item:: VUB
      :sync: vub

      To switch back to locally installed modules,
      simply run ``module purge``.

   .. tab-item:: Tier-1 sofia
      :sync: sofia

      To switch back to locally installed modules,
      simply run ``module purge``.

.. _eessi-additional-links:

Additional links
----------------

- `Overview of systems where EESSI is available <https://www.eessi.io/docs/systems/>`_
- `Adding software to EESSI <https://www.eessi.io/docs/adding_software/overview/>`_
- `Building software on top of EESSI <https://www.eessi.io/docs/using_eessi/building_on_eessi/>`_
- `Using EESSI in CI environments like GitHub Actions <https://www.eessi.io/docs/using_eessi/eessi_in_ci/>`_
- `Recording of "Introduction to EESSI" talk (FOSDEM 2026, recorded 1 Feb 2026) <https://www.youtube.com/watch?v=1AZZqhvQIgo>`_
- `EESSI trainings & events <https://www.eessi.io/docs/training-events/>`_
- `EESSI "Happy Hour" weekly community online meetings <https://www.eessi.io/docs/training-events/happy-hours-sessions/>`_
