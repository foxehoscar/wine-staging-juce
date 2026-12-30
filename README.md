Wine Staging with JUCE 7/8 fixes
================================

This is an unofficial fork of [Wine Staging](https://gitlab.winehq.org/wine/wine-staging).
It is Wine Staging plus a few extra patchsets that make programs built with
[JUCE](https://juce.com) 7 and 8 work: mostly audio plugins (VST3) run through
[yabridge](https://github.com/robbert-vdh/yabridge), and JUCE apps that draw with
Direct2D and DirectComposition.

**This fork is not affiliated with WineHQ or the Wine Staging maintainers.** The
patches were written with the help of AI coding assistants (Claude, by
Anthropic, and OpenAI Codex). WineHQ does not accept LLM-generated code, so these patches are not
submitted upstream. Please don't report problems with this fork to the WineHQ bug
tracker or forums; open an issue in this repository instead. If a problem also
happens with official Wine or Wine Staging, report it to WineHQ as usual.

What the extra patches fix
--------------------------

| Patchset | What you notice without it |
|---|---|
| `dxgi-WaitForVBlank` | The window of a JUCE 8 program never appears: the program deadlocks during start-up ([bug 56799](https://bugs.winehq.org/show_bug.cgi?id=56799)). |
| `d2d1-Layers` | Most of the window disappears whenever part of it is redrawn. |
| `dcomp-DCompositionCreateDevice2` 0068, 0069 | Frames are sometimes shown half-drawn, so the window flickers ([bug 60636](https://bugs.winehq.org/show_bug.cgi?id=60636)). |
| `dcomp-DCompositionCreateDevice2` 0070 | Areas that weren't redrawn show an older frame: graphs flicker, the previous view shows through after switching views, dialogs have black rectangles over them. |
| `d2d1-Gradient_Premultiply` | Soft glows are drawn as solid discs. |
| `d2d1-Stroke_Joins` | Bars and spikes stick out past the corners of outlined shapes. |
| `d2d1-Effects_CPU` | Glows and drop shadows are drawn hard-edged instead of blurred. (0003 makes the blur faster.) |
| `d2d1-Shape_AA` | Shapes have jagged edges: Wine ignored Direct2D's default per-primitive antialiasing. Set `WINE_D2D_AA=0` to turn the smoothing off. |
| `dcomp-Frame_Readback` | Showing each frame allocates new buffers every time, which costs CPU time while a plugin animates. |
| `d2d1-Flat_Beziers` | The program freezes while drawing some shapes made of straight lines (seen when opening reFX Rippler's library). |
| `kernelbase-GetPhysicallyInstalledSystemMemory` | Plugins that identify the computer by its installed memory ask to be activated again after some reboots, using up activations. |
| `user32-recursive-activation` 0003 | Every second mouse click is lost, so double-clicks don't work. This bug comes from Wine Staging's own `user32-recursive-activation` patch; official Wine isn't affected. |

Tested with reFX Nexus 5, Rippler, Vanguard and reFX Cloud, HahmoDSP
SuperClassic, and Native Instruments Massive XL in REAPER through yabridge
5.1.2. Runtime test system: Wine Staging 11.23 (Wine commit `23d161d8c6b`),
the default wined3d OpenGL renderer (no DXVK), an AMD RX 7900 and KDE Plasma on
Wayland. Wine's own d2d1 tests pass with the patches, and its dxgi, user32 and
gdi32 tests show no new failures.

**Current base:** Rebased onto Wine Staging `v12.0-rc3` (Wine commit
`c8cb72863a2`), where all patches apply cleanly with `patchinstall.py --all`.
No prebuilt binaries are published yet; apply and build from source as shown
below.

Known limitations:

- The dcomp and dxgi patches build on Wine Staging's existing DirectComposition
  patchset, so they can't be used with official Wine.
- `kernelbase-GetPhysicallyInstalledSystemMemory` rounds the installed memory up
  to whole gigabytes so that it stays the same between boots. Windows reports the
  exact size of the memory modules instead.
- Effects are rendered on the CPU, and only Gaussian blur and convolve matrix
  effects are handled.
- Antialiasing covers shapes filled or outlined with solid colours and gradients.
  Shapes drawn with image brushes or through opacity masks keep hard edges, and
  round line joins and caps are drawn square or bevelled. Smoothed edges are
  computed on the CPU; still shapes are cached, moving ones cost a little more.
- `dxgi 0068`/`0070` copies stay on the GPU (`wined3d`/OpenGL); `dcomp` still
  performs a CPU readback to composite via GDI, though `dcomp-Frame_Readback`
  reuses the staging texture/DIB and skips frames when no `Present()` occurred.
- After a window is uncovered without the program redrawing, it can show
  slightly old content for up to a quarter of a second.

Building
--------

Build it exactly like Wine Staging (see below), with the Wine source at the commit
named in `staging/upstream-commit`:

```
./staging/patchinstall.py DESTDIR=/path/to/wine-source --all
```

The extra patchsets are applied together with all of Wine Staging. Then configure
and build Wine as usual.

License
-------

Same as Wine Staging: LGPL 2.1 or later; see [LICENSE.md](LICENSE.md).

The original Wine Staging README follows.

---

What is Wine Staging?
---------------------

**Wine Staging** is the testing area of winehq.org. It contains bug fixes and
features, which have not been integrated into the development branch yet. The
idea of Wine Staging is to provide experimental features faster to end users and
to give developers the possibility to discuss and improve their patches before
they are integrated into the main branch. More information about Wine Staging
can also be found [on the WineHQ wiki](https://wiki.winehq.org/Wine-Staging).

Installation
------------

Ready-to-use packages for Wine Staging are available for a variety of Linux
distributions and for Mac OS X. Just follow the [installation
instructions](https://wiki.winehq.org/Download) for your operating system.

On most distributions the `wine-staging` package is installed to
`/opt/wine-staging`, such that multiple Wine versions can be installed in
parallel. If this is the case for your distribution, you will have to type
`/opt/wine-staging/bin/wine` instead of just `wine`. The same also applies for
other wine-specific programs like `winecfg`. To learn more about how to use
Wine Staging, please take a look at the
[usage instructions](https://wiki.winehq.org/Wine-Staging_Usage).

Building
--------

Wine Staging is maintained as a set of patches which has to be applied on top of
the development branch. In order to build Wine Staging, the first step is to
setup a build environment for Wine, including all required dependencies. A lot
of information about that is collected in the
[WineHQ Wiki](http://wiki.winehq.org/BuildingWine).

In order to apply all Wine Staging patches it is recommended to use the
`patchinstall.py` utility which takes care of applying all patches in the
correct order. For reference, the possible commandline arguments are:

```
Usage: ./staging/patchinstall.py [DESTDIR=path] [-W patchset] [patchset ...]

Autogenerated script to apply all Wine Staging patches on your Wine
source tree.

Configuration:
  DESTDIR=path         Specify the path to the wine source tree
  --all                Select all patches
  --force-autoconf     Run autoreconf and tools/make_requests after each patch
  --help               Display this help and exit
  --no-autoconf        Do not run autoreconf and tools/make_requests
  --no-patchlist       Do not apply patchlist (needed for 'wine --patches')
  --upstream-commit    Print the upstream Wine commit SHA1 and exit
  --version            Show version information and exit
  -W patchset          Exclude a specific patchset

Backends:
  --backend=patch      Use regular 'patch' utility to apply patches (default)
  --backend=git-am     Use 'git am' to apply patches
  --backend=git-apply  Use 'git apply' to apply patches
```

If you want to apply *all* patches with the `patch` utility, the commandline
should look similar to this:
```
./staging/patchinstall.py DESTDIR="/path/to/wine" --all
```

Before you proceed with the compilation, please make sure that you installed all
additional build dependencies required for the Wine Staging features you are
interested in (check output of `./configure`). More information about building
Wine Staging, optional build dependencies, and hints for packagers are collected
in our [Wiki](https://wiki.winehq.org/Wine-Staging).

Contributing
------------

For information on contributing to Wine-Staging, please see
<https://wiki.winehq.org/Wine-Staging_Contributing>. Note that GitHub pull
requests are strongly dispreferred, especially for patches.

Donations
---------

wine-staging is a large set of experimental patches which provide various
improvements to WINE, but are not quite suitable for upstreaming. This set of
patches has been continuously managed for many years by a small group of
volunteers. The way this works is that we often review patches attached to
various bug reports found at https://bugs.winehq.org/ which may fix bugs, but
may not be quite suitable to be upstreamed due to needing some cleanup or more
proper implementation. In the event that this happens, we add the patches to
wine-staging instead, and keep them updated and maintained as well as attempt to
clean them up to be upstreamed. We also both write and verify patches which fix
various bugs that may not have patches, and in turn allow them run better using
WINE. This includes testing on various hardware, games and applications.

Any expenses for applications, games, or hardware which we do not own comes out
of pocket. In order to alleviate these expenses, we are now accepting donations.
This in turn allows us to continue to perform testing, provide fixes, and get
them upstreamed, ultimately aiming to provide a better experience for all WINE
users. All of our work is provided publicly for free and can be found at
<https://gitlab.winehq.org/wine/wine-staging>. We do not expect to be paid for
any of the work provided, nor will donators receive any special benefits or
compensation.

Donations are recieved through Patreon. Anyone interested may donate here:

https://www.patreon.com/winestaging
