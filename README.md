# QuickTime 7.7 for Mac OS X 10.5 Leopard (PowerPC and Intel)

[日本語](README.ja.md)

QuickTime 7.7 for Leopard is gone from Apple's download page and from Software
Update. Apple's server still had the file on 2026-12-29:

### [Download QuickTime770Leopard.dmg from Apple](http://appldnld.apple.com/QuickTime/041-0741.20110803.fEi4R/QuickTime770Leopard.dmg)

    http://appldnld.apple.com/QuickTime/041-0741.20110803.fEi4R/QuickTime770Leopard.dmg
    72195463 bytes
    SHA-1  0deb99cc44015af7c396750d2c9dd4cbd59fb355

The file is not in this repository. Apple's license does not allow passing it on.

## Installing

Check the download first. The SHA-1 is one I computed from Apple's file, not one
Apple published.

    openssl sha1 QuickTime770Leopard.dmg

Open the disk image, double-click the package, and restart when it is done.

It is for Mac OS X 10.5 only. I installed it on a Power Mac G5 with 10.5.8, where
it replaced 7.5.5. I have not tried it on an Intel Mac.
