
# AWS EFS Integration with Multiple Operating Systems

## 1. Objective

Create an Amazon Elastic File System (EFS) and mount it on three EC2 instances running different Linux operating systems.

## 2. AWS Services Used

- Amazon EFS
- Amazon EC2
- Amazon VPC
- Security Groups
- NFS (Network File System)

## 3. Operating Systems

- Ubuntu
- Red Hat Enterprise Linux
- Amazon Linux 2

## 4. Architecture

Three EC2 instances connect to the same Amazon EFS file system through NFS.

## 5. Implementation

1. Created an Amazon EFS file system.
2. Launched three EC2 instances with different operating systems.
3. Configured EFS mount targets in the required Availability Zones.
4. Configured security group access for NFS traffic on TCP port 2049.
5. Installed the required NFS client packages.
6. Created mount directories on all three instances.
7. Mounted the same EFS file system on all instances.
8. Verified shared file access across the instances.

## 6. Key Learnings

- Understood Amazon EFS and its use cases.
- Learned how to mount shared storage on multiple EC2 instances.
- Understood NFS and TCP port 2049.
- Practised Linux package installation and file-system mounting.
- Verified shared storage access across different operating systems.

## 7. Troubleshooting

- Checked security group rules for NFS traffic.
- Verified EFS mount targets and network connectivity.
- Checked mount commands and NFS client installation.

## 8. Outcome

Successfully mounted the same Amazon EFS file system on Ubuntu, Red Hat, and Amazon Linux 2 EC2 instances and verified shared file access.
