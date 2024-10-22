# Physical to Virtual (P2V)


## Prerequisites
- A XCP-ng Server with Xen Orchestra
- [Clonezilla](https://clonezilla.org/downloads.php)

## Steps

1. Select a new VM with a template that's similar to your physical OS (select name, description etc.)
2. Select the right disk size, CPU, memory that you need for this new VM
3. Select Clonezilla ISO and boot it


Now will be ready as Clonezilla destination.

On source (the physical machine), insert clonezilla CD and boot on it (usb key or CD). Then you will tell Clonezilla the destination, which will be ready on the previous step. Follow instruction, and Clonezilla will send disk blocks to the destination.

When it's done, remove the clonezilla ISO, reboot the destination VM and you should boot on your operating system. Install tools.