# Setup notes – P1.S1.T1 (DATA-3)

Date: 2026-11-25T13:44:00Z
Machine: Windows 11, 32GB, Intel Core Ultra 9 H, 2 TB SSD
Installation time → ALL DONE: 10 Mins

## What went smoothly
- Installing each components and providing all necessary details
- Loading the data
## What broke or was slow
- symptom (the PermissionDenied on System32\Tasks), cause (an admin PowerShell opens in System32, and .\landing is relative) -> fix (cd C:\dev\harborline-lab first)
## What I'd change for the next hire
- Set the DockerDisk Probably before installing -> It's recommended to seperate system files from real data as you can remove it by mistake (try to kep the data away from C as possible)
Fix: Move DockerData to D instead of C
## Attachments
- setup.log kept locally, not committed
