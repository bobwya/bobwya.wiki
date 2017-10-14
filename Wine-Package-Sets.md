## Overview

These packages are based heavily on NP's hard work - packaging Wine in the main Gentoo Portage tree. Thanks for his hardwork on this!
Now Gentoo has the most awesome Wine support of any GNU/Linux distribution!

Note: the **::bobwya Overlay** Wine packages _do_ _not_ support the **Gallium 9** / **D3D9** patchset. This is purely down to lack of a testing system, which doesn't use the Nvidia Proprietary graphics driver.

**********************************************************************************************************************
## Package Listing

Full listing of all **::bobwya Overlay** Wine packages:

```
app-eselect/eselect-wine : Manage active Wine version for multislot Wine variants.
app-emulation/wine:0 : Free implementation of Windows(tm) on Unix (single-slot version, supporting vanilla Wine & Wine Staging patchset).
app-emulation/wine-desktop-common : Core desktop menu entries and icons for Wine (shared by all app-emulation/wine[-staging|-vanilla] packages).
app-emulation/wine-gecko : A Mozilla Gecko based version of Internet Explorer for Wine (multi-slot version - shared by all app-emulation/wine[-staging|-vanilla] packages).
app-emulation/wine-mono : Wine Mono is a replacement for the .NET runtime and class libraries in Wine (multi-slot version - shared by all app-emulation/wine[-staging|-vanilla] packages).
app-emulation/wine-staging:${PV} : Free implementation of Windows(tm) on Unix (multi-slot version, only supports Wine with Wine Staging patchset automatically applied).
app-emulation/wine-vanilla:${PV} : Free implementation of Windows(tm) on Unix (multi-slot version, only supports vanilla Wine).
virtual/wine:0 : Allows for any variant of Wine, regardless of slotting to fulfill the dependencies traditionally fulfilled by the non-slotted, pre-variant, app-emulation/wine:0.
```

**********************************************************************************************************************
## Are the ::bobwya Overlay Wine Packages compatible with the official Gentoo Portage Tree Wine Packages?
### In a word... NO!!

The Wine packages in the **::bobwya Overlay** are _not_ compatible with the main **::gentoo** Wine packages.
It is necessary to mask the main **::gentoo** Wine packages, e.g. for Multi-slot Wine support:

```
echo -e \
'app-emulation/wine::gentoo\n'\
'app-emulation/wine-any::gentoo\n'\
'app-emulation/wine-d3d9::gentoo\n'\
'app-emulation/wine-desktop-common::gentoo\n'\
'app-emulation/wine-gecko::gentoo\n'\
'app-emulation/wine-mono::gentoo\n'\
'app-emulation/wine-staging::gentoo\n'\
'app-emulation/wine-vanilla::gentoo\n'\
'virtual/wine::gentoo\n'\
  >> /etc/portage/package.mask/gentoo_wine
```
when using the **::bobwya** **Overlay** Multi-slot Wine packages.

Using a mixture of Wine packages from the **::bobwya** **Overlay** and the main **::gentoo** Gentoo Portage tree is not supported!

**********************************************************************************************************************
## User patching with Multislot Wine

As with most Gentoo packages the newer Multi-slot Wine packages support **User patches**. But now multiple versions of the same Wine package can be installed simultaneously.  

As an extreme (!!) example:

```
ls -hl /etc/portage/patches/app-emulation/
drwxr-xr-x 2 root root 4.0K 04.10.2017 12:04 wine-staging/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:24 wine-staging:1.8/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:28 wine-staging:1.8.1/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:28 wine-staging:1.8.2/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:28 wine-staging:1.8.3/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:28 wine-staging:1.8.4/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:28 wine-staging:1.8.5/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:28 wine-staging:1.8.6/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.0/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.1/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.10/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.11/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.12/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.13/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.14/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.15/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.16/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.17/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.18/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.19/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.2/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.20/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.21/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.22/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.23/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.3/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.4/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.5/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.6/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.7/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.8/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:30 wine-staging:1.9.9/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:31 wine-staging:2.0/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:40 wine-staging:2.1/
drwxr-xr-x 2 root root 4.0K 11.07.2017 15:08 wine-staging:2.10/
drwxr-xr-x 2 root root 4.0K 11.07.2017 15:10 wine-staging:2.11/
drwxr-xr-x 2 root root 4.0K 11.07.2017 15:06 wine-staging:2.12/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:40 wine-staging:2.2/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:40 wine-staging:2.3/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:40 wine-staging:2.4/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:40 wine-staging:2.5/
drwxr-xr-x 2 root root 4.0K 04.05.2017 13:40 wine-staging:2.6/
drwxr-xr-x 2 root root 4.0K 16.05.2017 14:02 wine-staging:2.7/
drwxr-xr-x 2 root root 4.0K 11.07.2017 15:07 wine-staging:2.8/
drwxr-xr-x 2 root root 4.0K 11.07.2017 15:08 wine-staging:2.9/
drwxr-xr-x 2 root root 4.0K 25.07.2017 22:46 wine-staging:9999/
drwxr-xr-x 2 root root 4.0K 25.04.2017 16:10 wine-vanilla/
drwxr-xr-x 2 root root 4.0K 06.05.2017 18:08 wine-vanilla:1.9.23/
drwxr-xr-x 2 root root 4.0K 06.05.2017 18:11 wine-vanilla:1.9.24/
drwxr-xr-x 2 root root 4.0K 06.05.2017 18:11 wine-vanilla:2.0/
drwxr-xr-x 2 root root 4.0K 06.05.2017 18:11 wine-vanilla:2.0.1/
drwxr-xr-x 2 root root 4.0K 06.05.2017 18:11 wine-vanilla:2.1/
drwxr-xr-x 2 root root 4.0K 11.07.2017 15:03 wine-vanilla:2.10/
drwxr-xr-x 2 root root 4.0K 11.07.2017 15:03 wine-vanilla:2.11/
drwxr-xr-x 2 root root 4.0K 11.07.2017 15:11 wine-vanilla:2.12/
drwxr-xr-x 2 root root 4.0K 06.05.2017 18:11 wine-vanilla:2.2/
drwxr-xr-x 2 root root 4.0K 06.05.2017 18:11 wine-vanilla:2.3/
drwxr-xr-x 2 root root 4.0K 06.05.2017 18:11 wine-vanilla:2.4/
drwxr-xr-x 2 root root 4.0K 06.05.2017 18:11 wine-vanilla:2.5/
drwxr-xr-x 2 root root 4.0K 06.05.2017 18:11 wine-vanilla:2.6/
drwxr-xr-x 2 root root 4.0K 06.05.2017 18:11 wine-vanilla:2.7/
drwxr-xr-x 2 root root 4.0K 11.07.2017 15:03 wine-vanilla:2.8/
drwxr-xr-x 2 root root 4.0K 11.07.2017 15:03 wine-vanilla:2.9/
drwxr-xr-x 2 root root 4.0K 22.07.2017 17:48 wine-vanilla:9999/
```

### Global User patches

It is recommended to group globally applied Multi-slot Wine **User patches** into a single common package patch directory.  
Where the directory ```/etc/portage/patches/app-emulation/wine-staging``` holds patches common to all versions of the package **wine-staging**. E.g.

```
-rw-r--r-- 1 root root 1.2K 18.09.2017 17:11 wine-2.0_d3d_swap_interval_extra_trace.patch.bak
-rw-r--r-- 1 root root  276 17.07.2017 22:00 wine-allow_dnd_with_any_object.patch
-rw-r--r-- 3 root root  710 28.01.2016 18:40 wine-block-nvidia-xrandr-error.patch
-rw-r--r-- 1 root root  535 28.08.2017 17:40 wine-fallout4_dsound_udelay.patch
-rw-r--r-- 3 root root 2.4K 05.07.2016 20:51 wine-support_systray_registry_toggle.patch
-rw-r--r-- 1 root root 1.4K 19.07.2017 14:31 wine-winegcc-verbose.patch
```
The directory ```/etc/portage/patches/app-emulation/wine-vanilla``` holds patches common to all versions of the package **wine-vanilla**.
Best suited to simple patches which only reference very stable parts of the Wine code-base.

### Version-specific User patches

Version-specific (single version and version range) **User patches** should be seperated off and stored into slot-specific package version matching directories.  
To handle patches that cover version ranges or a single version it is probably best to use a combination of slotted directories and symbolic links. E.g.

```
ls -hl /etc/portage/patches/app-emulation/wine-staging\:2.11
lrwxrwxrwx 1 root root  63 11.07.2017 15:08 wine-2.0-msi-deferred-action-handling.patch -> ../wine-staging:2.0/wine-2.0-msi-deferred-action-handling.patch
-rwxr-xr-x 1 root root 781 11.07.2017 15:10 wine-staging-2.11-ws2_32-Set-return-size-when-calling-WSAIoctl-with-WS.patch*
```

Here the 2 **User patches** are only applied to version **2.11** of the **wine-staging** package.  
The rebased ```wine-2.0-msi-deferred-action-handling.patch``` is applied, using a symbolic link to the original copy of the patch, to the package version: ```=app-emulation/wine-staging-2.11```  
The patch: ```wine-staging-2.11-ws2_32-Set-return-size-when-calling-WSAIoctl-with-WS.patch``` is only applied to the package version: ```=app-emulation/wine-staging-2.11```

**********************************************************************************************************************
## Differentiating Factors... AKA "you've just copied the Gentoo ebuilds to your Overlay - right?!!"

Wrong!

Customisations, on top of the stock Gentoo ebuilds for: ```app-emulation/wine:0```; include:
* Customised **winecfg** utility - with clearer **Wine**/**Wine Staging** version information displayed in the **about** tab.
* Supports all **Wine** releases back to version 1.8.
  Uses custom Gentoo 11-part patchset: ```wine-1.8-gstreamer-1.0_{01,02,03,04,05,06,07,08,09,10,11}.patch``` to provide: GStreamer 1.0 support; for all these older versions of **Wine**.
  Includes various additional backported patches to allow building **Wine**/**Wine Staging** against newer system libraries.
* USE **+staging** supports live building against **Wine Staging** Git commits or branches.
* USE **+staging** supports live building against **Wine** Git commits or branches. In the event that **Wine Staging** is unsupported for the specified commit - a helper utility will walk the **Wine** and **Wine Staging** Git trees. This helper utility will determine (automatically) the closest (date/time based) **Wine** Git commit which supports the **Wine Staging** patchset and display this to the user.
* Supports **Wine** Release Candidate version mangling.

Customisations, on top of the stock Gentoo ebuilds for: ```app-emulation/wine-desktop-common```:
* BASH script which generates a full selection of Wine desktop files, with broad locale support.
* BASH/awk script to extract scalable icons from the current Wine Git tree.
  The awk script (optionally) overlays Wine icon on Wine places icons
* BASH script to regenerate Makefile.

Customisations, on top of the stock Gentoo ebuilds for: ```app-emulation/wine-gecko```:
* Supports **Wine Gecko** beta versions.

Customisations, on top of the stock Gentoo ebuilds for: ```app-emulation/wine-staging:${PV}```; include:
* Customised **winecfg** utility - with clearer **Wine Staging** version information displayed in the **about** tab.
* Supports all **Wine Staging** releases back to version 1.8.
  Uses custom Gentoo 11-part patchset: ```wine-1.8-gstreamer-1.0_{01,02,03,04,05,06,07,08,09,10,11}.patch``` to provide: GStreamer 1.0 support; for all these older versions of **Wine Staging**.
  Includes various additional backported patches to allow building **Wine Staging** against newer system libraries.
* Supports live building against **Wine Staging** Git commits or branches.
* Supports live building against **Wine** Git commits or branches. In the event that **Wine Staging** is unsupported for the specified commit - a helper utility will walk the **Wine** and **Wine Staging** Git trees. This helper utility will determine (automatically) the closest (date/time based) **Wine** Git commit which supports the **Wine Staging** patchset.

Customisations, on top of the stock Gentoo ebuilds for: ```app-emulation/wine-vanilla:${PV}```; include:
* Customised **winecfg** utility - with clearer **Wine** version information displayed in the **about** tab.
* Supports all **Wine** releases back to version 1.8.
  Uses custom Gentoo 11-part patchset: ```wine-1.8-gstreamer-1.0_{01,02,03,04,05,06,07,08,09,10,11}.patch``` to provide: GStreamer 1.0 support; for all these older versions of **Wine**.
  Includes various additional backported patches to allow building **Wine** against newer system libraries.
* Supports **Wine** Release Candidate versions (which are typically not included in the main Gentoo Overlay).

Customisations, on top of the stock Gentoo package: ```app-eselect/eselect-wine```; include:
* Provides more detailed error messages.
* Supports more verbose output about operations.
* Handles specifying multiple Wine variants - for a larger set of **eselect wine** operations.
* Handles simultaneous installation of _multiple_ live versions, of: ```app-emulation/wine-staging:9999_p*``` / ```app-emulation/wine-vanilla:9999_p*```; on a single system.
* Live package versions of: ```app-emulation/wine-staging:9999_p*``` / ```app-emulation/wine-vanilla:9999_p*```; stored **eselect** data includes Git metadata support. Currently this metadata consists of the Wine Git tree SHA-1 commit hash and Wine Git commit date.
* Avoids using shell globbing for symbolic link validity tests.
* Features an unset option to allow detection and removal of hanging / orphaned symbolic links (associated with this module / not associated with any installed packages).
* Allows creation of ```/usr/lib{32,64}/wine``` symbolic links to allow building 3rd party applications (e.g. **wineasio**) against any installed version of Wine.
* Supplies a manual page entry.