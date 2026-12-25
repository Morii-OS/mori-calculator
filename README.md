# Mori Calculator

The calculator of the Mori desktop, and nothing more: + − × ÷ and percentages on a keypad you can also drive from the keyboard, with the last calculations above the one you are typing.

<img src="screenshots/calculator.png" alt="Calculator" width="371">

## Dependencies

Calculator uses cutefish-toolkit; GoogleTest for the tests.

```sh
sudo apt install cmake libgtest-dev
```

## Build and install

```sh
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr ..
make
sudo make install
```

## Tests

```sh
cmake -DBUILD_TESTING=ON ..
make
ctest --output-on-failure
```

## License

BSD-3-Clause; see [LICENSE](LICENSE).

## Part of Mori OS

Mori OS is a personal Linux distribution for people at home on a Mac. Its desktop
is derived from the [Cutefish](https://github.com/cutefishos) desktop, and this
repository is Mori's copy of
[`cutefishos/calculator`](https://github.com/cutefishos/calculator).

**What stays upstream's name, and why.** The code keeps the names it was written with: `cutefish_*` libraries and CMake targets, `org.cutefish.*` D-Bus services, Debian package names, desktop-entry identifiers. They are the interface other software already uses, so renaming them would break machines rather than make a point. The product name a person sees — the session, the menus, the about box, the ISO — is Mori's.

**Provenance.** No commit was rewritten and no licence header was changed during
the migration, so `git log` and `git blame` in this repository still name the
original authors. The licence terms of each component and the record of what Mori
is built on live in
[`mori-os`](https://github.com/Morii-OS/mori-os) — see
[docs/architecture.md](https://github.com/Morii-OS/mori-os/blob/main/docs/architecture.md)
for how the pieces fit.

**Build.** This repository is compiled and tested by Mori's own continuous
integration, the reusable workflows in
[`Morii-OS/.github`](https://github.com/Morii-OS/.github), against Mori sources on
every push and pull request.
