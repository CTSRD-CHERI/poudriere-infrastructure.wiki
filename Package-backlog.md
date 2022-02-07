The following list includes software that has been ported to CHERI and should be added to the [freebsd-ports](https://github.com/CTSRD-CHERI/freebsd-ports) fork.

| Port                 | Version | Patch                                                   | State                                       |
| -------------------- | ------- | ------------------------------------------------------- | ------------------------------------------- |
| graphics/libdrm      | ?       | https://people.freebsd.org/~br/drm_hack_panfrost.patch  | working with the patch                      |
| graphics/mesa-dri    | ?       | https://people.freebsd.org/~br/mesa3d_panfrost.patch    | working with the patch                      |
| lang/perl5.32        | 5.32    | https://github.com/CTSRD-CHERI/perl5                    | patches in the branch and locally (@jrtc27) |
| ports-mgmt/pkg       | 1.17.5  | https://github.com/CTSRD-CHERI/pkg/tree/1.17.5-cheriabi | packaged                                    |
| shells/bash          | 5.0     | https://github.com/CTSRD-CHERI/bash                     | patches in the branch                       |
| sysutils/seatd       | ?       | https://people.freebsd.org/~br/seatd_dri.patch          | working with the patch                      |
| x11-toolkits/wlroots | devel   | https://people.freebsd.org/~br/wlroots.patch            | requires the latest development branch      |
| x11-wm/sway          | devel   | -                                                       | requires the latest development branch without additional changes |