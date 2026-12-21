.. role:: raw-html(raw)
    :format: html

.. _upcoming_changes_q1_2027:

###########################
Upcoming changes in Q1 2027
###########################


| Beginning 2027 will bring exciting changes to CalcUA!
| ⚠️  *Please prepare yourself ahead of time!*

In short, this is what you can expect in 2027:

+--------------+------------------------------+--------------------------------------------------------+
| Start date   | Phase                        | User impact                                            |
+==============+==============================+========================================================+
| W2: Jan 11   |:ref:`decommissioning_leibniz`| Leibniz no longer available                            |
+--------------+------------------------------+--------------------------------------------------------+
| W2: Jan 11   | :ref:`relocation_breniac`    | Breniac unavailable until Jan 14                       |
+--------------+------------------------------+--------------------------------------------------------+
| W3: Jan 18   | :ref:`cluster_preparations`  | Downtime until Jan 20                                  |
+--------------+------------------------------+--------------------------------------------------------+
| W4: Jan 25   | :ref:`stibitz_installation`  | Possible downtimes                                     |
+--------------+------------------------------+--------------------------------------------------------+
| TBD          | :ref:`new_storage`           | Users need to follow the data migration procedure |br| |
|              |                              | > *will be communicated*                               | 
+--------------+------------------------------+--------------------------------------------------------+
| *Now*        | :ref:`upgrade_rocky10`       | Users need to test (and recompile) their software |br| |
|              |                              | > :ref:`test_reservation` on Vaughan                   |
+--------------+------------------------------+--------------------------------------------------------+
| End February | :ref:`ssh_certificates`      | Users need to switch to SSH certificates |br|          |
|              |                              | (as SSH keys will no longer work)                      |
+--------------+------------------------------+--------------------------------------------------------+
| End March    | All upgrades finished        | *Happy computing!*                                     |
+--------------+------------------------------+--------------------------------------------------------+

*Note: the dates in this table are subject to change, information will be updated
as more details become available.*

.. important::

    We recommend that all users carefully review the details of the upcoming changes,
    and identify (and execute)  any actions needed to avoid disruptions
    once these changes take effect. |br|
    If you rely on custom or automated set-ups or workflows, please test them
    as soon as possible, and reach out to hpc@uantwerpen.be if you run into any issues.

.. _decommissioning_leibniz:

Decommissioning of Leibniz
==========================

The :ref:`Leibniz<Leibniz hardware>` cluster was installed in the spring of 2017,
and it has been in operation ever since. Over the year, it has proved to be a
valuable research resource, supporting numerous researchers in their scientific work.
But now, after nearly ten year of service, it is time to *say goodbye to Leibniz*. 

Effective **11 January 2027** (week 2), Leibniz will be decommissioned and removed
to make space for the :ref:`installation of Stibitz<stibitz_installation>`. 

- The ``broadwell`` partition and its regular compute nodes will be removed.

- The ``broadwell_256`` partition will remain in operation.

- The two Pascal GPU nodes from the ``pascal_gpu`` partition will also remain
  in operation *for the time being*. Note however, that the hardware is
  no longer supported by the vendor, and that they are not supported
  by the newest ``CUDA`` software, so it will not have access to
  the GPU-enabled software modules from the ``2026.1`` toolchain.

The generic login name ``login.hpc.uantwerpen.be`` will change and point
to the login nodes of :ref:`Vaughan<Vaughan hardware>`
(thus making Vaughan the default UAntwerp cluster).

.. _relocation_breniac:

Relocation of Breniac
=====================

To make room for the :ref:`installation of Stibitz<stibitz_installation>`,
the :ref:`Breniac<Breniac hardware>` needs to be relocated.

Starting **11 January 2027** (week 2), the ``skylake`` partition will be unavailable
until the nodes have been relocated and brought back into operation.
We expect the disruption to last no longer than a few days.

.. _cluster_preparations:

Cluster room preparations
=========================

Following the removal of Leibniz and the relocation of Breniac,
some modifications to the electrical and cooling infrastructure
in the cluster room will be necessary.
These works will take a few days.

Starting **18 January 2027** (week 3), a downtime of all CalcUA systems
is scheduled. |br|
During this downtime:

- access to the CalcUA clusters will not be possible  
  (including our Open OnDemand web portal and Globus endpoint)
- access to other VSC Tier-2 sites will not be possible
- access to VSC Tier-1 is possible, but $VSC_HOME and $VSC_DATA
  will not be available

.. _stibitz_installation:

Installation of Stibitz
=======================

Once all preparatory work has been completed, new racks and computing hardware
will be moved into the cluster room, and the installation can begin.
Installation is scheduled to start on **25 January 2027** (week 4).
The process, including hardware installation, configuration and commissioning,
is expected to take several weeks.

Supplied and installed by NEC, we are pleased to introduce our
**new HPC cluster**: **Stibitz**!

The Stibitz cluster will consist of the following components:

- 24 CPU compute nodes 

  - 2x 72-core Intel Xeon 6 6960P (Granite Rapids) @ 2.7 GHz and 384 GB memory

- 1 high-end GPU node

  - 8x NIDIA DGX B200 (Blackwell) and 180 GB HBM3e per GPU
  - 2x 56-core Intel Xeon 8570 @ 2.1 GHz and 2 TB memory
  - 2x 1.9 TB M.2 NVMe and 8x 3.84 TB U.2 NVMe

- 3 login / portal nodes

  - 2x 72-core Intel Xeon 6 6960P @ 2.7 GHz and 786 GB memory
  - 2x 1.92 TB U.2 NVMe

- 1 visualization node

  - 2x NVIDIA RTX Pro 4500 (Blackwell)
  - 2x 72-core Intel Xeon 6 6960P @ 2.7 GHz and 1.5 TB memory
  - 2x 1.92 TB U.2 NVMe

- 3 management nodes

- fast network topology

  - NDR200 (Infiniband) @ 200 Gb/s for node interconnect
  - Gigabit Ethernet @ 25 Gb/s for management and campus network

|Info| The new cluster is named in honour of George Stibitz (1904–1995),
an American mathematician and pioneer of digital computing.
His work on programmable computers and remote computation
helped shape the evolution of computing systems, paving the way
for today's interconnected high-performance computing environments,
where complex workloads are coordinated and executed
across many computing resources.

.. _new_storage:

New storage system
------------------

Alongside the arrival of Stibitz, we will also introduce a **new storage system**,
consisting of:

- LxFS-z storage appliance with 2 storage server nodes

  - Luste parallel file system
  - 30 TB for home and apps (12x 3.86 TB dual-ported NVMe)
  - 300 TB for data and 1.5 PB for scratch (3 storage expansions with 66x 22 TB SAS)

.. important::

   The new storage system will replace the existing storage system.
   Once it becomes available, we will communicate a migration procedure
   to help users transfer their data to the new storage environment.

.. _upgrade_rocky10:

Upgrade to Rocky Linux 10
=========================

The new cluster will run the latest available version of **Rocky Linux 10**.

To ensure consistency accross our HPC clusters, the existing clusters
will also be upgraded. The migration timeline is planned for execution
between January and the **end of March 2027**.

Changes include:

- latest available version: **Rocky Linux 10.3** (Red Quartz)
- new versions of kernel packages, drivers, and system installed user packages
- updates to **Slurm 26.11** and **PMIx 6** (TBD)
- **only toolchains 2025a and above** will be available

*Users will need to:*

- *start using modules from 2025a or above*
- *recompile their code and/or recreate their (virtual) environments*
- *check that their code still runs (including performance tests)*
- *update job scripts (if needed)*

We have rebuilt almost all software modules from 2025 and above.
Where possible, we have also included newer versions of software
that were previously available only in 2023a or earlier,
but for which no updated version was included in 2025a or above.

If you rely on a particular module that is missing but you would
like to continue using it, please `let us know <mailto:hpc@uantwerpen.be>`_.

.. important::

   Please note that, going forward, only requests for software
   that can be installed using toolchains 2025a or above
   will be considered. In addition, compatibility with
   Rocky Linux 10 is a strict requirement.

.. _test_reservation:

Free test reservation
---------------------

To help you prepare for the transition to Rocky Linux 10
(and the accompanying changes), and to make sure that you
can adapt and test your code, we encourage all users
to start testing the new environment.

For this purpose, we have created a **free reservation**
named ``rocky10`` which includes some Vaughan compute nodes
that have already been upgrade to Rocky Linux 10
(though currently still running Slurm 25.05).

Users can submit jobs to this reservation by using

.. code-block:: bash

   sbatch --reservation=rocky10

Note that this can also be used for interactive jobs with ``srun``
and/or ``salloc``.

.. note::

   There is not yet a dedicated Rocky Linux 10 login node.
   To test or compile code for Rocky Linux 10, you should
   start an interactive session on a compute node
   from the ``rocky10`` reservation.

VSC-wide changes
================

To comply with the upcoming `NIS2 cybersecurity regulations
<https://digital-strategy.ec.europa.eu/en/policies/nis2-directive>`_,
several changes to the VSC policies will be made which will have an impact
on the user experience.
We mention some of them here.

.. _ssh_certificates: 

Migration to SSH certificates
-----------------------------

Connections to VSC web-based services such as the `VSC account page`_
or the :ref:`Open OnDemand web portals<compute portal>` are always handled
with :ref:`multi-factor authentication (MFA)<mfa_login>`
following the security policies of your home institution.
On the other hand, accessing the :ref:`terminal interface <terminal interface>`
of VSC clusters via SSH usually involved :ref:`cryptographic private/public
key pairs<ssh keys>`.

This is about to change, as **MFA becomes mandatory** for access
to all VSC infrastructure, and **SSH certificates** will replace
the private/public SSH key pairs.

*Users that connect to the cluster using SSH keys will have to
switch to SSH certificates instead.*

Summarized, there are currently 2 ways to :ref:`obtain an SSH certificate
<mfa-with-ssh-agent>`:

- :ref:`Firewall-based certificate<firewall-based-certificate>`

  .. code-block:: bash

     ssh -A vsc21234@firewall.vscentrum.be

- :ref:`Smallstep certificate<smallstep-certificate>`
  (giving you the option for automation)

  .. code-block:: bash

     step ssh login --context VSC

For users that exclusively use the Open OnDemand web portal,
nothing changes.

.. important::

   |UA| We recommend that all users switch to SSH certificates from now on.
   The current login method using private/public SSH key pairs will be
   disabled on **1 March 2027**.


Home and data no longer shared
------------------------------

There will no longer be ``$VSC_HOME`` and ``$VSC_DATA`` directories
that users can access from *every* VSC cluster. 
Instead, the accessible storage on each cluster will be
what is local to that site only.
Users can still transfer data between VSC sites with :ref:`Globus<globus platform>`.

This policy is already in place on the Tier-1 cluster :ref:`sofia <sofia cluster>`,
and by the **end of March** you will no longer find ``/data/gent``,
``/user/brussel`` or similar on the CalcUA clusters.

|br|

------------

Last update: Monday 21 December 2026

