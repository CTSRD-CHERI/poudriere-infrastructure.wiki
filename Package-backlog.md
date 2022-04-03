## Already ported

The following list includes software that has been ported to CHERI and should be added to the [cheribsd-ports](https://github.com/CTSRD-CHERI/cheribsd-ports) repository.

| Port                 | Version | Patch                                                   | State                                       |
| -------------------- | ------- | ------------------------------------------------------- | ------------------------------------------- |
| graphics/libdrm      | ?       | [[1]](https://people.freebsd.org/~br/drm_hack_panfrost.patch)  | working with the patch                      |
| graphics/mesa-dri    | ?       | [[1]](https://people.freebsd.org/~br/mesa3d_panfrost.patch)    | working with the patch                      |
| shells/bash          | 5.0     | [[1]](https://github.com/CTSRD-CHERI/bash)                     | patches in the branch                       |
| sysutils/seatd       | ?       | [[1]](https://people.freebsd.org/~br/seatd_dri.patch)          | working with the patch                      |
| x11-toolkits/wlroots | devel   | [[1]](https://people.freebsd.org/~br/wlroots.patch)            | requires the latest development branch      |
| x11-wm/sway          | devel   | -                                                       | requires the latest development branch without additional changes |

## Already packaged and previously requested

Important requested packages that and are available at pkg.CheriBSD.org now.

| Port                 |
| -------------------- |
| devel/cscope         |
| devel/git            |
| devel/pkgconf        | 
| lang/perl5.32        |
| net/rsync            |
| ports-mgmt/pkg       |
| security/sudo        |

## Requested packages

Important requested packages that aren't available yet.

| Port                 | Failing Dependencies | Notes |
| -------------------- | ---------------------| ------ |
| devel/bison          | perl | |
| devel/cmake          | libffi | |
| devel/gh             | go | Requires go so low priority |
| devel/git-lfs        | libffi, perl | |
| devel/ninja          | python3.8 | |
| devel/swig           | swig fails on the configure step | |
| editors/vim          | libffi | |
| graphics/ImageMagick7-nox11 | python3.8 | Requested by gp472@ |
| misc/cloc            | perl | |
| net/nss_ldap         | perl | |
| net/samba413         | | version matters only so far as we need something for cheribuild and qemu |
| security/gnupg       | libffi, rhash | |
| sysutils/tmux        | | checking for working strtonum... configure: error: |
| textproc/jq          | perl | 
| www/lynx             | perl |