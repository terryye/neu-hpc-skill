# Storage and data details

## Scratch purge and rescue
`/scratch/<user>` is purged monthly and never backed up. Move keepers off before the purge, from a compute node:

```bash
srun --pty /bin/bash
mv /scratch/<user>/file_to_keep.out /projects/<project>/
# large directory: compress first
tar -czvf out.tar.gz /scratch/<user>/directory
mv out.tar.gz /projects/<project>/files_to_keep
```

Policy: https://rc.northeastern.edu/policies-scratch-space-policy/

## /projects quota
Quota is in TB and inodes. Compress finished or rarely used directories, delete intermediates, or request more space (storage policy: https://rc.northeastern.edu/research-projects-storage-space-policy/). Query from a short node (`srun -p short --constraint=ib --pty bash`):

```bash
project-storage --project <name>
project-storage --project <name> --date YYYY-MM-DD            # files not accessed since date
project-storage-components --project <name> --date YYYY-MM-DD # whole dirs older than date
```

## Home quota
Fixed, cannot be increased. `check-quota /home/<user>` (short node). Clean: `conda clean --all`, `apptainer cache clean all`, move `~/.local` aside, `du -shc .[^.]* ~/*`. OOD sessions that shut down at launch are usually a full home or conda/module lines in `.bashrc`.

## Project membership commands
```bash
project <p> view members|delegates|guests|groupemail|ttl
project <p> add members|delegates|guests u1,u2
project <p> remove members|delegates u1,u2
project <p> update groupemail <custodian_email>
groups <user>
getfacl /projects/<p>
```
Run from a short-partition node.

## Transfers
GUI options: OOD file explorer, MobaXterm or FileZilla via SFTP to `xfer.discovery.neu.edu` port 22. `sshfs <user>@xfer.discovery.neu.edu:/scratch/<user>/dir ~/mount_point` mounts remote files. Use `--constraint=ib` for fastest intra-cluster transfers. Globus: login with institutional credentials, collection "Discovery Cluster", install Globus Connect Personal locally; endpoints cannot be edited, only recreated; `/projects/foo` is `/work/foo` in Globus.
