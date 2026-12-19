# makerblocks.github.io

The published site of [MakerBlocks](https://github.com/MakerBlocks/makerblocks), a block editor based on Scratch
that programs maker boards in MicroPython.

- **The editor:** https://makerblocks.github.io/
- **The user guide:** [this repository's wiki](https://github.com/MakerBlocks/makerblocks.github.io/wiki)
- **The source, issues and releases:** https://github.com/MakerBlocks/makerblocks

This repository holds no code. Each editor release (a `vX.Y.Z` tag in `MakerBlocks/makerblocks`) builds the site,
attaches it to the release and asks this repository to publish it: `.github/workflows/deploy.yml` adds the firmware
images and the C++ compilers from the releases and deploys the whole site here. The wiki is written from
`docs/guide` in the editor's repository at each release, so edit the guide there rather than here.

The test site, rebuilt on every merge to `main`, is at https://makerblocks.github.io/makerblocks/.
