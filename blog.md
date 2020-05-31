Micro Blog
==========

- **2020-05-30**  [v3.5.3](https://github.com/xxxserxxx/gotop/releases/tag/v3.5.3) released. It's mainly focused on resolving the remaining FreeBSD issues, so if you're on that platform it may be of interest to you.  As a side-effect, the builds are no longer failing.
- **2020-05-13**  The build is failing because (golang) x/sys/unix introduced breaking API changes in the FreeBSD code; this impacts gopsutil, causing it to not compile on FreeBSD, which in turn has broken gotop builds on FreeBSD. No work-around has been identified, and upstream tickets have been created.
