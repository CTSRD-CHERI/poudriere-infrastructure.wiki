## Already ported

The following list includes software that has been ported to CHERI and should be added to the [cheribsd-ports](https://github.com/CTSRD-CHERI/cheribsd-ports) repository.

| Port                 | Version | Patch                                                          | State                                       |
| -------------------- | ------- | -------------------------------------------------------------- | ------------------------------------------- |
| graphics/libdrm      | ?       | [[1]](https://people.freebsd.org/~br/drm_hack_panfrost.patch)  | working with the patch                      |
| graphics/mesa-dri    | ?       | [[1]](https://people.freebsd.org/~br/mesa3d_panfrost.patch)    | working with the patch                      |
| shells/bash          | 5.0     | [[1]](https://github.com/CTSRD-CHERI/bash)                     | patches in the branch                       |
| sysutils/seatd       | ?       | [[1]](https://people.freebsd.org/~br/seatd_dri.patch)          | working with the patch                      |
| x11-toolkits/wlroots | devel   | [[1]](https://people.freebsd.org/~br/wlroots.patch)            | requires the latest development branch      |
| x11-wm/sway          | devel   | -                                                              | requires the latest development branch without additional changes |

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

| Port                        | ABI      | Failing Dependencies | Notes |
| --------------------------- | -------- | -------------------- | ----- |
| devel/bison                 | aarch64c | perl                 | |
| devel/cmake                 | aarch64c | libffi               | |
| devel/gh                    | aarch64c | go                   | Requires go so low priority |
| devel/git-lfs               | aarch64c | libffi, perl         | |
| devel/ninja                 | aarch64c | python3.8            | |
| devel/swig                  | aarch64c | swig                 | swig fails on the configure step |
| editors/vim                 | aarch64c | libffi               | |
| graphics/ImageMagick7-nox11 | aarch64c | python3.8            | Requested by gp472@ |
| misc/cloc                   | aarch64c | perl                 | |
| net/nss_ldap                | aarch64c | perl                 | |
| net/samba413                | aarch64c |                      | version matters only so far as we need something for cheribuild and qemu |
| security/gnupg              | aarch64c | libffi, rhash        | |
| sysutils/tmux               | aarch64c |                      | checking for working strtonum... configure: error: |
| textproc/jq                 | aarch64c | perl                 | |
| www/lynx                    | aarch64c | perl                 | |
