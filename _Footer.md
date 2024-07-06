# Explanation of common-setup-master-slave.sh

Here's a breakdown of what each section does:

Disabling Swap and Installing Dependencies

1.swapoff -a
2.dnf install -y iproute-tc

The script starts by disabling swap memory (swapoff -a) and installing the iproute-tc package using dnf (the package manager for RPM-based systems). This package provides advanced networking tools.