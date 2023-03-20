This page is some unofficial notes from Kieran to support Distributions and packaging teams.
Consider this a draft which can be updated until it could be added to the libcamera documentation.

# Notes for Packaging and Distributions

## versioning and soname

libcamera is in active development, including investigations into what a 'good' API is for the implementation. We can't guarantee we have all features implemented, or designed correctly yet, and we have plans to make considerable changes to the API and ABI in our roadmap.

Even so, we have been asked to provide 'releases' to support distributions and packaging teams.
To support this we are currently making releases of the 0.0.x version scheme, loosely following semver.

In the foreseeable future, the following applies:

- 0.0.z : Each release bumps the soname. API/ABI may be consistent but not necessarily stable between 
- 0.y : Active development, but with ABI breakage detection. The 0.y version will only bump on an ABI/API breakage.
- 1.0 : Stable API and ABI guarantees. Following semantic versioning as documented at https://semver.org/

## IPA Signatures

`'Image Processing Algorithms'` are contained within `'IPA modules'` and they are loaded dynamically with dlopen at initialisation time of the libcamera library. 

## Reproducibility

# Distributions

## Debian
 - https://salsa.debian.org/multimedia-team/libcamera/-/tree/debian/experimental/debian

Debian ensure that the IPA modules are resigned after stripping with the following commit:
 - https://salsa.debian.org/multimedia-team/libcamera/-/commit/7871e6737d82e76942aaa3b6f56a2f03f28b1d91

## Fedora / Redhat

## ArchLinux
 - https://github.com/archlinux/svntogit-packages/tree/packages/libcamera/trunk 


## Buildroot

## Yocto/OpenEmbedded
