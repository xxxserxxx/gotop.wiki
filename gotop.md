<div align="center">

<a href="https://github.com/xxxserxxx/gotop">
    <img src="https://raw.githubusercontent.com/xxxserxxx/gotop/master/assets/logo/logo.png" width="20%" />
</a>
<br><br>

Another terminal based graphical activity monitor, inspired by [gtop](https://github.com/aksakalli/gtop) and [vtop](https://github.com/MrRio/vtop), this time written in [Go](https://golang.org/)!

<img src="https://raw.githubusercontent.com/xxxserxxx/gotop/master/assets/screenshots/kitchensink.gif" />

## Wiki pages

- An explanation about the decision to use Go's (immature and sensitive) [plugin API for gotop extensions](Plugins-in-gotop)
- Design discussion about possible directions for [abstracting sensors](Sensor-abstraction)

## Related projects

- [NVidia GPU extension](https://github.com/xxxserxxx/gotop-nvidia).  **This is alpha code**; it's not easy to get running.
- [Dummy extension](https://github.com/xxxserxxx/gotop-dummy).  **This is alpha code**. It's used as POC, since I don't have an NVidia card to test the NVidia extension.
- [gotop Homebrew keg](https://github.com/xxxserxxx/homebrew-gotop).  For tapping and installation on MacOS, until we get the official downstream package updated.
- [AUR packages](https://github.com/xxxserxxx/gotop-linux). This repository will contain package information for all Linux distribution channels that I can get my hands on, for the purpose of assisting maintainers with automated updates for releases. Used where appropriate; right now, contains only AUR.
- [Benchmarking suite](https://github.com/xxxserxxx/gotop-perf) containing code used to compare various third party libraries used by gotop.  This code is not in the main repository to avoid introducing unnecessary package dependencies.  Please do feel free to fork this, add benchmarks for new libraries, and submit pull requests.  I'll merge just about anything here.  There are quite a few systems sensor libraries available, and it's quite interesting to see the difference in how they compare, performance-wise.

## Not gotop-specific, but related projects

- [Github actions](https://github.com/xxxserxxx/actions) used in gotop's CI
