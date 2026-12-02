Practice 6: File System -- student kit
======================================

Read the statement first (P6_File_System.pdf).

Files
  fs.c          YOUR CODE. The only file you modify (and submit).
                The comments above each function give the steps, hints
                and typical mistakes.
  fs.h          Constants, on-disk structures and prototypes.
  disk.c        The emulated disk: disk_read_block / disk_write_block.
                The ONLY way to access the disk image.
  fs_given.c    Given helpers: fs_mount, inode_read/write, bitmaps,
                dir_lookup, block_alloc, dir_add_entry, fs_dump.
  runtests.c    The test runner.
  fsutil.c      Tool to inspect and modify a disk image with your code.
  Makefile
  tests/        Disk images (base.img, path.img) and one folder per test.

Build and test
  make                 build ./runtests and ./fsutil
  make test            run all the tests (T00 .. T14)
  make T05             run only test T05
  make T05 V=1         ... printing every operation

At the beginning only T00 passes. The practice is complete when all 15
tests pass.

Inspect a disk image (always on a COPY)
  cp tests/base.img /tmp/d.img
  ./fsutil /tmp/d.img dump
  ./fsutil /tmp/d.img ls
  ./fsutil /tmp/d.img cat small.txt

Submit (see the statement): fs.c, questions.txt and AIstatement.txt.
