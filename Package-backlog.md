## Already ported

The following list includes software that has been ported to CHERI and should be added to the [cheribsd-ports](https://github.com/CTSRD-CHERI/cheribsd-ports) repository.

| Port                 | Version | Patch                                                   | State                                       |
| -------------------- | ------- | ------------------------------------------------------- | ------------------------------------------- |
| devel/cscope         |         |                                                         | |
| graphics/libdrm      | ?       | [[1]](https://people.freebsd.org/~br/drm_hack_panfrost.patch)  | working with the patch                      |
| graphics/mesa-dri    | ?       | [[1]](https://people.freebsd.org/~br/mesa3d_panfrost.patch)    | working with the patch                      |
| lang/perl5.32        | 5.32    | [[1]](https://github.com/CTSRD-CHERI/perl5)                    | patches in the branch and locally (@jrtc27) |
| ports-mgmt/pkg       | 1.17.5  | [[1]](https://github.com/CTSRD-CHERI/pkg/tree/1.17.5-cheriabi) | packaged                                    |
| security/sudo        |         |                                                                |                         |
| shells/bash          | 5.0     | [[1]](https://github.com/CTSRD-CHERI/bash)                     | patches in the branch                       |
| sysutils/seatd       | ?       | [[1]](https://people.freebsd.org/~br/seatd_dri.patch)          | working with the patch                      |
| x11-toolkits/wlroots | devel   | [[1]](https://people.freebsd.org/~br/wlroots.patch)            | requires the latest development branch      |
| x11-wm/sway          | devel   | -                                                       | requires the latest development branch without additional changes |

## Desirable packages

In the following table the packages which we have tried to build are marked as Y or N in the Builds? column and we now list out the failing dependencies.

| Port                 | Builds?  | Failing Dependencies | Notes |
| -------------------- | -------- | ---------------------| ------ |
| devel/bison          | N | perl | |
| devel/cmake          | N | libffi | |
| devel/gh             | | go | Requires go so low priority |
| devel/git            | Y | 
| devel/git-lfs        | N | libffi, perl | |
| devel/ninja          | N | python3.8 | |
| devel/pkgconf        | |
| devel/swig           | N | swig fails on the configure step | |
| editors/vim          | N | libffi | |
| graphics/ImageMagick7-nox11 | | | Requested by gp472@ |
| misc/cloc            | N | perl | |
| net/nss_ldap         | N | perl | |
| net/rsync            | Y | libffi | |
| net/samba413         | | | version matters only so far as we need something for cheribuild and qemu |
| security/gnupg       | N | libffi, rhash | |
| sysutils/tmux        | N | | checking for working strtonum... configure: error: |
| textproc/jq          | N | perl | 
| www/lynx             | N | perl |