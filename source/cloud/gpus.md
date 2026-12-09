# Instances with GPUs

VSC Tier-1 Cloud users can deploy VMs with different types of NVIDIA
GPUs. A full GPU card is connected directly to the VM using PCI
passthrough. This means that the VM has direct access to its GPU devices
and they are not shared between VMs.

See [Instance types and flavors](flavors.md) for more information about
the available GPU flavors (`GPUv*`).

NVIDIA GPUs require the NVIDIA driver to work. This page describes how
to install and maintain NVIDIA drivers on the supported Linux
distributions available in VSC Tier-1 Cloud.

The instructions assume that the VM has Internet access and that Secure
Boot is disabled.

The recommended installation method uses NVIDIA's open GPU kernel
modules. These support NVIDIA Turing and newer GPU architectures,
including the Tesla T4, Ampere A2 and Ada Lovelace L40s GPUs.

The instructions target compute-only (headless) VMs and avoid installing
unnecessary graphical desktop components.

## Debian-based distributions (Ubuntu and Debian)

These instructions apply to:

-   Ubuntu 22.04, 24.04 and 26.04 LTS
-   Debian 12 (Bookworm) and Debian 13 (Trixie)

Upgrade your OS packages first:

``` bash
sudo apt update
sudo apt upgrade
```
Reboot if necessary (for instance if the kernel was upgraded).

### 1. Add the NVIDIA repository

Install the NVIDIA CUDA repository keyring corresponding to your
distribution.

**Ubuntu 22.04:**

``` bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
```

**Ubuntu 24.04:**

``` bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
```

**Ubuntu 26.04:**

``` bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2604/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
```

**Debian 12:**

``` bash
wget https://developer.download.nvidia.com/compute/cuda/repos/debian12/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
```

**Debian 13:**

``` bash
wget https://developer.download.nvidia.com/compute/cuda/repos/debian13/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
```

Update the package lists first:

``` bash
sudo apt update
```

### 2. Install the required kernel headers

``` bash
sudo apt install linux-headers-$(uname -r)
```

### 3. Install the NVIDIA driver

Install the NVIDIA driver and the open kernel module DKMS package, for Debian:

``` bash
sudo apt install nvidia-driver-cuda nvidia-kernel-open-dkms
```

for Ubuntu:

``` bash
sudo apt install libnvidia-compute nvidia-dkms-open
```


### 4. Reboot the VM

``` bash
sudo reboot
```

Check that the GPU is detected and the driver is working:

``` bash
sudo nvidia-smi
```
The output should show the GPU model, driver version, CUDA compatibility
version and current GPU utilisation.

If `nvidia-smi` cannot communicate with the NVIDIA driver, check the
kernel module installation and system logs:

``` bash
sudo journalctl -k -b | grep -i nvidia
```

## Red Hat-based distributions (RHEL, AlmaLinux and Rocky Linux)

These instructions apply to:

-   Red Hat Enterprise Linux 8, 9 and 10
-   AlmaLinux 8, 9 and 10
-   Rocky Linux 8, 9 and 10

Upgrade your OS packages first:

``` bash
sudo dnf update
```
Reboot if necessary (for instance if the kernel was upgraded).

### 1. Install the required kernel development packages

For version 8:

``` bash
sudo dnf install kernel-devel-$(uname -r) kernel-headers
```

For versions 9 and 10:

``` bash
sudo dnf install kernel-devel-matched kernel-headers
```

### 2. Add the NVIDIA repository

Add the NVIDIA CUDA repository corresponding to your distribution
version.

**RHEL / AlmaLinux / Rocky Linux 8:**

``` bash
sudo dnf config-manager --add-repo \
  https://developer.download.nvidia.com/compute/cuda/repos/rhel8/x86_64/cuda-rhel8.repo
```

**RHEL / AlmaLinux / Rocky Linux 9:**

``` bash
sudo dnf config-manager --add-repo \
  https://developer.download.nvidia.com/compute/cuda/repos/rhel9/x86_64/cuda-rhel9.repo
```

**RHEL / AlmaLinux / Rocky Linux 10:**

``` bash
sudo dnf config-manager --add-repo \
  https://developer.download.nvidia.com/compute/cuda/repos/rhel10/x86_64/cuda-rhel10.repo
```

Refresh the repository metadata:

``` bash
sudo dnf clean expire-cache
```

### 3. Enable the NVIDIA open driver module stream

On RHEL, AlmaLinux and Rocky Linux 8 and 9:

``` bash
sudo dnf module enable nvidia-driver:open-dkms
```

This step is not required on version 10.

### 4. Install the NVIDIA driver

For compute-only VMs:

``` bash
sudo dnf install nvidia-driver-cuda kmod-nvidia-open-dkms
```

### 5. Reboot the VM

``` bash
sudo reboot
```

## Verify the NVIDIA driver installation

After rebooting, check that the NVIDIA kernel module is loaded:

``` bash
lsmod | grep nvidia
```

Check that the GPU is detected and the driver is working:

``` bash
nvidia-smi
```

The output should show the GPU model, driver version, CUDA compatibility
version and current GPU utilisation.

If `nvidia-smi` cannot communicate with the NVIDIA driver, check the
kernel module installation and system logs:

``` bash
sudo journalctl -k -b | grep -i nvidia
```

## Updating NVIDIA drivers

Keep the NVIDIA driver updated using the distribution's package manager.

For Debian-based distributions:

``` bash
sudo apt update
sudo apt upgrade
```

For Red Hat-based distributions:

``` bash
sudo dnf update
```

A reboot is normally required after a driver or kernel update to load
the updated kernel module.

## CUDA Toolkit

Installing the NVIDIA driver provides the necessary GPU driver and CUDA
runtime components for GPU workloads. It does not necessarily install
the full CUDA Toolkit.

If you need to compile CUDA applications or develop software using CUDA,
install the CUDA Toolkit separately:

[NVIDIA CUDA Installation Guide for
Linux](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/)

For additional information about NVIDIA driver installation and
supported operating systems, see the [NVIDIA Driver Installation
Guide](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/latest/).
