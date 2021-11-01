Welcome to the miyoo-toolchain wiki!



# todo

* use the toolchain from buildroot
* document what packages are needed for each different source package

# dependencies and other package notes

## gmenunx

required packages: `g++ zip make`

## buildroot

required packages: `file patch wget cpio rsync bc git`

running `make` as root errors with:
> checking whether mknod can create fifo without root privileges... configure: error: in `/src/output/build/host-tar-1.29':
> configure: error: you should not run configure as root (set FORCE_UNSAFE_CONFIGURE=1 in environment to bypass this check)

so, running `FORCE_UNSAFE_CONFIGURE=1 make`

// todo: add another user account. or maybe use the built-in "games" user?

seems to download a log of stuff during the process, e.g. http://ftpmirror.gnu.org/binutils/binutils-2.35.1.tar.xz and https://cdn.kernel.org/pub/linux/kernel/v4.x/linux-4.14.200.tar.xz

## final collection of packages

`apt-get install -y build-essential g++ zip make file patch wget cpio rsync bc git`

(build-essential includes g++ and make, and apparently patch (perhaps transiently?) - https://packages.ubuntu.com/focal/build-essential)