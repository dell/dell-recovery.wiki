This is for milestones associated with multiple HDD support in dell-recovery.

This feature is currently targeted for Ubuntu 18.04.

## Single disk LVM
Get dell-recovery to automate a partitioning of one disk using LVM on 17.04 base (and uncover any preseeding challenges along the way).  This can be tracked as part of @kevinkellyspacey 's : https://github.com/dell/dell-recovery/issues/29
It's unclear if the current preseeding (init_automatically_partition) will be able to still use LVM.  If not, some changes may need to be submitted into Ubuntu 17.10.

## Recovery from single disk LVM
Make sure dell-recovery works properly on both a clean disk as well as with existing content on it. (run recovery from USB and HDD).

## Multiple disks (without U/I)
Add in support for multiple disks, initially just take all disks found on the system (ignore U/I).

## Multiple disks U/I work
Modify the U/I to allow selecting disks. My proposal would be a another radio button: 
* "Partition using all available disks".  
* Discuss at this point if it makes sense to allow selecting individual disks.  My gut feeling is no.  If someone wants to do this scenario they can choose something else/advanced.

## SSD Cache creation
Work with d-i team to create support for setting up a preseed that will create cache layers (and ensure they end up on SSDs)