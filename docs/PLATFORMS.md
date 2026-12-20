# Platforms

The curriculum promises specific toolchains, and continuous integration proves
the promise on every change. This file records what each promise means and how
the differences are handled.

## The matrix

Defined once, in [`platforms.json`](../platforms.json). See it with:

```bash
./build/default/bin/rcpp platforms
```


| Identifier | Operating system | Compiler | CMake | Qt from apt | ROS 2 |
|---|---|---|---|---|---|
| `ubuntu-22.04-gcc11` | Ubuntu 22.04 LTS | GCC 11 | 3.22 | 6.2 | Humble |
| `ubuntu-24.04-gcc13` | Ubuntu 24.04 LTS | GCC 13 | 3.28 | 6.4 | Jazzy |
| `windows-msvc2022` | Windows 11 | MSVC 2022 | bundled | 6.5 in CI | none |
| `ubuntu-22.04-clang14` | Ubuntu 22.04 LTS | Clang 14 | 3.22 | 6.2 | Humble |

Toolchains not in this table are not claimed. Clang 18 and macOS were listed in
an earlier draft and were removed, because nothing verifies them and a platform
badge that has not been proven is worth less than no badge.

A lesson lists the identifiers it supports in `lesson.json`, and CI builds
exactly that set. A lesson claiming a toolchain it does not build on fails the
change. There are no aspirational support badges here.

## The language baseline is C++17

Every supported toolchain implements C++17 completely, including the GCC 11 that
ships with Ubuntu 22.04. That means both supported Ubuntu releases compile
identical code with no version gates, which removes an entire class of problem
that a C++20 baseline would have created.

The facilities that arrived later are provided by `rc/core/compat.hpp`:

| You write | Standardised as | Available from |
|---|---|---|
| `rc::span` | `std::span` | GCC 10, MSVC 2019 16.6, in C++20 mode |
| `rc::format` | `std::format` | GCC 13, MSVC 2019 16.10 |
| `rc::expected` | `std::expected` | GCC 12, MSVC 2022 17.3, in C++23 mode |

On a toolchain that has the standard version, `rc::` is an alias for it. On one
that does not, it is the implementation in that header, which the learner is
expected to read. Rule L017 stops a lesson using the standard facility directly,
because doing so would raise the compiler requirement and skip the part that
teaches.

Moving the whole curriculum to C++20 later is a small, deliberate change: raise
the standard in `CMakeLists.txt`, and the aliases begin resolving to the
standard types with no lesson edits at all.

## Gazebo Sim (optional)

The field courses use Gazebo Sim, version 8 (Harmonic), as a second simulator beside the built in one. It is optional in the way Qt is: a lesson that can use it builds without it, and the part of its tests that talks to it is not there. Every lesson passes without Gazebo.

| | |
|---|---|
| Version | Gazebo Harmonic (Gazebo Sim 8, gz-transport 13, gz-msgs 10), supported until 2028 |
| Install | Ubuntu 22.04 and 24.04: the packages.osrfoundation.org apt source, then `sudo apt-get install gz-harmonic` (the continuous integration job `gazebo` has the exact lines) |
| Checked | `gz sim --versions` prints 8.x |
| Not supported | Gazebo Classic (end of life January 2025). Windows (the backend starts a process with `fork`). |
| Where it is used | lessons 22-14 and 22-15 through `rc/gz/gz_backend.hpp`, which is built only where gz-transport13 and gz-msgs10 are found |
| In continuous integration | the job `gazebo`, which installs Harmonic and runs those lessons. It is not a gate (`continue-on-error`) until it has been green for long enough to trust. |

## Qt

The baseline is the Qt 6.2 API, because that is what `apt install qt6-base-dev`
gives on Ubuntu 22.04. A beginner never meets the online installer or an account
wall. CI additionally builds every Qt lesson against a pinned Qt 6.8 LTS, so the
upgrade path is proven rather than assumed.

Anything newer than 6.2 appears only behind a `QT_VERSION_CHECK` guard, and the
guard is explained where it is used.

One case is worth naming, because it is the first thing a Qt Quick lesson
reaches for. `QQmlApplicationEngine::objectCreationFailed` arrived in Qt 6.4, so
on the 6.2 baseline the portable way to detect a QML file that did not load is
`objectCreated` with a null object, or an empty `rootObjects()` after `load`.

### Qt Quick needs a runtime as well as a toolkit

`qt6-declarative-dev` supplies the headers and the libraries, which is enough to
compile and link a program that uses `QQmlApplicationEngine`. It is not enough to
run one. The QML modules themselves are separate packages, and without them a
Qt Quick program builds cleanly, starts, and then reports

```
QQmlApplicationEngine failed to load component
qrc:/main.qml: module "QtQuick" is not installed
```

with an empty `rootObjects()` and no build time warning of any kind. On Ubuntu
22.04 and 24.04:

```
sudo apt install qml6-module-qtqml qml6-module-qtqml-models \
                 qml6-module-qtqml-workerscript qml6-module-qtquick \
                 qml6-module-qtquick-window qml6-module-qtquick-templates \
                 qml6-module-qtquick-controls qml6-module-qtquick-layouts
```

`qtqml-workerscript` is on that list because QtQuick 6.2 imports it and nothing
says so until the import fails. `qtquick-templates` is what QtQuick.Controls is
built on. Neither is something a learner would think to install.

Ubuntu 22.04 ships no standalone Qt 6 `qml` runtime binary. `/usr/bin/qml` is a
qtchooser stub that answers `could not find a Qt installation of ''`, which is
not the error it looks like. The curriculum does not use it: every Qt lesson
builds an executable, and that is the path the tests exercise.

Qt is licensed under the LGPL for open source use. What that means for a binary
you distribute, in particular dynamic linking and the right to relink, is a
lesson in phase 12 rather than a footnote.

## Windows

Windows is a first class platform for everything except ROS 2, and that is
verified on every push rather than assumed. The lane installs Qt 6.5.3 from the
official archive, since there is no apt, and it builds and passes every lesson
including the widget painting one, whose tests render offscreen with no display.

ROS 2 is not supported on Windows by this curriculum. It can be built there, but
the experience is materially worse and the documentation assumes Linux. Windows
learners who reach phase 17 use WSL2, which is a first class supported path:

- Qt applications display through WSLg with no X server setup.
- USB devices attach with `usbipd-win`, so real hardware still works in phase 08.
- The Ubuntu inside WSL2 is a supported toolchain, so everything else is
  unchanged.

## What the Windows lane does not cover

One gap, and it belongs written down rather than left to be assumed.

Lesson 08-05 opens a real serial port, and on Linux and macOS the tests open a
pseudo terminal to do it. That is not a mock: it is a real terminal device that
`termios` configures with exactly the calls a serial port is configured with, so
the whole implementation runs, including the open flags, `cfmakeraw`, the VMIN
and VTIME settings, the read back check, every error path and a complete `Link`
carrying framed messages across it.

Windows has no equivalent that continuous integration can reach. A virtual COM
port needs a driver installed, which the lane cannot do. So on Windows the
implementation is **compiled on every push and its error paths are run, and no
port is opened**.

That means the Win32 half of `rc::io::SerialPort` is reviewed and compiled
rather than exercised, and it is the only place in this repository where the two
platforms are not verified to the same standard. Anyone can close the gap for
about ten dollars: connect a USB serial adapter's TX pin to its RX pin and run
the lesson's own test suite against that COM port, where everything sent comes
straight back.

## ROS 2 and the migration that is coming

ROS 2 releases pair with exactly one Ubuntu LTS. Humble ends in May 2027 and
Jazzy in May 2029, and Lyrical Luth arrived in May 2026 for Ubuntu 26.04.

Because that clock is a certainty rather than a risk, phase 17 sits behind a thin
`rc::ros` adapter rather than scattering `rclcpp` calls through many lessons. A
distro migration is then one adapter and a container tag, not a rewrite of
twenty lessons.

## The thread sanitizer needs a workaround on recent kernels

The `tsan` preset exists and is the right tool for threaded code, but on Linux
kernels from about 6.6 onward it refuses to start:

```text
FATAL: ThreadSanitizer: unexpected memory mapping
```

Disable address space randomisation for that process only:

```bash
cmake --preset tsan && cmake --build build/tsan
setarch $(uname -m) -R ctest --test-dir build/tsan
```

Confirmed on Ubuntu 22.04 with kernel 6.8 and GCC 11. Do not turn randomisation
off machine wide to work around it. Details and reasoning in `E-TSAN-0001`.

This is worth knowing rather than discovering: lesson 07-01 measured two genuine
data races that its tests caught zero times out of five, and the thread
sanitizer reported both immediately. A tool that will not start finds nothing.

## Adding a toolchain

1. Add it to `platforms.json`, including whether its lane installs Qt. The
   continuous integration matrix is generated from that entry, so no workflow
   edit is needed.
2. Teach `rc_detect_platform` in `cmake/RcPlatform.cmake` to recognise it.
3. Add a configure preset in `CMakePresets.json`.
4. Only then add the identifier to any lesson, once it has actually been built
   and tested there.

Step four is the discipline. A platform badge that has not been proven is worth
less than no badge, and rule L019 plus `RC_STRICT_CLAIMS` make an unproven claim
fail loudly rather than pass quietly.

## Known warnings

The Debug configurations that CI builds are warning clean. An optimised build
is not, and both remaining warnings were investigated and are false positives
in gcc rather than defects here. Recorded so the next person does not repeat
the investigation.

**51 of `-Wmismatched-new-delete`**, from `rc/test/leak_check.hpp`, in the six
lessons that both include it and use raw `new[]` and `delete[]`. gcc traces a
`delete[]` into the replaced `operator delete[]`, sees `std::free`, and pairs
it with the `new[]` at the call site without modelling that `operator new[]`
was replaced too and allocates with `std::malloc`. The pairing in the learner
code is correct.

It cannot be suppressed with `#pragma GCC diagnostic`, which was tried: the
diagnostic is emitted in a late pass after inlining, where lexical pragmas no
longer apply. A global `-Wno-` flag would hide it for learner code as well,
which is the wrong trade in the phase 02 lessons that teach the pairing. A
genuine mismatch is caught at runtime by the address sanitizer as
`alloc-dealloc-mismatch`, verified, and the sanitizer lane runs on every push.

**1 of `-Wstringop-overread`**, inside `<bits/stl_algobase.h>` on gcc 11,
reached through `std::vector::insert` inlined into a test in 08-04. A known
libstdc++ issue on that version rather than anything in this repository.
