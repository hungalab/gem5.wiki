Kagamin Extension Patch Improve variable stages to garnet fixed-pipeline

T. Kagami, H. Matsutani, M. Koibuchi and H. Amano, "Headfirst sliding routing: A time-based routing scheme for bus-NoC hybrid 3-D architecture," 2013 Seventh IEEE/ACM International Symposium on Networks-on-Chip (NoCS), Tempe, AZ, 2013, pp. 1-8.
doi: 10.1109/NoCS.2013.6558406
http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=6558406&isnumber=6558393

# Branch

https://github.com/hungalab/gem5/tree/merge-kagami-patch

# Docker image

https://github.com/hungalab/gem5/pkgs/container/gem5/59827688?tag=merge-kagami-patch

## Usage

First, please pull docker image.

```sh
docker pull ghcr.io/hungalab/gem5:merge-kagami-patch
```

The directory of gem5 is `/usr/local/src/gem5`.

Prepare Linux kernel and Disk images. (For example `$HOME/images`)

Run the container

```sh
docker run -v $HOME/images:/usr/local/images -w /usr/local/src/gem5 -it ghcr.io/hungalab/gem5:merge-kagami-patch
```

In container, you can run the gem5.

```sh
export M5_PATH=/usr/local/images/x86
./build/X86_MOESI_CMP_directory/gem5.opt \
  --remote-gdb-port=0 configs/example/ruby_fs.py \
  --kernel=x86_64-vmlinux-2.6.22.9.smp-20 --disk-image=linux-x86-omp.img \
  --cpu-clock=2GHz --cpu-type=detailed --num-cpus=4 --num-dirs=1 \
  --caches --l2cache --l1d_size=32kB --l1i_size=32kB --l2_size=320kB \
  --num-l2caches=1 \
  --topology=Pt2Pt --garnet-network=fixed \
  --number_of_pipe_stages=3
```