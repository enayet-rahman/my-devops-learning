# Virtualisation

## Key Concepts

- Virtualisation lets one computer run other operating systems inside it
- The host is the real computer, and the guest is the system inside the virtual machine (VM)
- A hypervisor is the software that runs VMs
- Windows can use VirtualBox or WSL2, and Mac can use UTM

## Commands

- `wsl -l -v` - lists Linux installs and their WSL version (run in PowerShell)
- `uname -r` - shows the Linux kernel version (run in Ubuntu)

## Examples

Setting up Ubuntu in VirtualBox:

1. Install VirtualBox
2. Download the Ubuntu ISO
3. Create a VM and choose its memory, CPU and disk size
4. Start the VM from the ISO and install Ubuntu

## What I Learned

WSL2 is lighter than a full VM, so I use it for this course.