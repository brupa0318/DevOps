Problem: Emergency mode after reboot. repo.mount failed.
Cause: Duplicate /repo mount entries in /etc/fstab due to my mistake when I learned how to set up repository access.
Diagnosis: 
Checked /etc/fstab for wrong entries or duplicate ones. You can see below that /repo is in the file two times, once with rhel.iso and once again with rhel10.iso

Solution: Remove the invalid entry from /etc/fstab, reload systemd with system aemon-reload, verify mounts with mount -a, then reboot.