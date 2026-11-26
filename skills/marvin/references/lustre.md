# Lustre on Marvin

Source: https://wiki.hpc.uni-bonn.de/marvin/lustre-best-practices (read
2026-11-25). The site links NASA HECC's Lustre best practices and the Helsinki
Lustre user guide for more.

## Why small files matter here

`/lustre/scratch` uses Data-on-MDT: files below a size threshold are stored on
the SSD metadata targets (MDTs) instead of the disk-based object targets
(OSTs). There are four MDTs of 6 TB each for the whole cluster. The default
striping on `/lustre/scratch` sends all small files there, so bulk small-file
output from a few users can fill the metadata storage for everyone.

The site's yardstick: thousands of files using about a dozen GB is fine;
millions of files or hundreds of GB on the MDTs means the usage pattern must
change.

## Check usage cheaply

```bash
lfs quota -h -u $USER /lustre/        # summary: space and file count, scratch + mlnvme
lfs quota -h -v -u $USER /lustre/     # per target
lfs quota -h -g <account> /lustre/    # the whole group (no limit set; awareness only)
```

Reading the `-v` table: first row is the total; the `MDT0000`-`MDT0003` rows
are your share of the metadata targets; the `OST0000`-`OST0027` rows are
`scratch`; the last ten OST rows (`OST0064`-`OST006d`, 27 TB each) are
`mlnvme`. `quotactl ost... failed` messages are normal.

Never use `du -s` or `find | wc -l` on a workspace to answer "how much".

## Avoid creating many small files

- Drop outputs you do not need in the job script itself, before they pile up.
- Store collections in container formats (HDF5, Parquet, tar, WebDataset
  shards). Lustre sees one large file and puts it on OSTs.
- Keep Python environments out of workspaces where possible: pack the env into
  a tarball and unpack to `/tmp` at job start, or use an Apptainer image.
- Avoid very large numbers of entries in a single directory.

## If small files are unavoidable: restripe first

Set a layout that bypasses the MDTs on the directory **before** filling it:

```bash
lfs getstripe <dir>
lfs setstripe -E 1G -c 1 -S 1M -E 10G -c 8 -S 1M -E -1 -c -1 -S 1M <dir>
```

- New files and subdirectories inherit the layout; existing files do not
  change.
- `mv` keeps the old layout. To convert existing data, create a new directory
  with the layout, `cp` the data in, then delete the original.
- The same applies when moving data off `mlnvme`: `mv` into a scratch
  workspace does not free the mlnvme OSTs. Copy, then delete the source.

## Deleting many files

`rm -r` stats every file before unlinking and hammers the metadata server.
Use (after the user has approved the path):

```bash
find -P <dir> -type f -print0 -o -type l -print0 | xargs -0 munlink
find -P <dir> -type d -empty -delete
```

Do this before `ws_release` as well: releasing a workspace does not delete its
data for 21 days.

## Listing

`ls` is cheap. `ls -l` asks the OSTs for every file's size. Use `ls -l` on a
specific file, never on a large directory. `lfs find` is the Lustre-aware
alternative to `find` when a bounded search is really needed.
