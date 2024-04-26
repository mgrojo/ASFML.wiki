![ASFML](https://raw.githubusercontent.com/mgrojo/ASFML/master/images/ASFML_Logo.svg)

Welcome to the ASFML wiki!

## Documentation for users
Available resources:
* [API documentation for ASFML](https://mgrojo.github.io/ASFML/doc/).
* [Tutorials for SFML](https://www.sfml-dev.org/learn.php) (C++) or CSFML (C) are useful. Applicability to Ada is usually straightforward.

## Video-tutorials by users
### _Build the SFML and CSFML and use it through the ASFML in Ada (Linux)_ by [HonkiTonk](https://github.com/HonkiTonk)
[![Build the SFML and CSFML and use it through the ASFML in Ada (Linux)](http://img.youtube.com/vi/XkRKcNy32f4/0.jpg)](https://www.youtube.com/watch?v=XkRKcNy32f4 "Build the SFML and CSFML and use it through the ASFML in Ada (Linux)")

([German version](https://www.youtube.com/watch?v=oYOsjgAjYAc))

## List of projects using ASFML
Feel free to add yours!
* [16 Games](https://github.com/mgrojo/16-Games)
* [Play 2048](https://github.com/mgrojo/play_2048)
* [pygamer-simulator](https://github.com/Fabien-Chouteau/pygamer-simulator)
* [lvgl-ada-simulator](https://github.com/Fabien-Chouteau/lvgl-ada-simulator)
* [Honki Tonk's Zivilisationen](https://github.com/HonkiTonk/Honki-Tonks-Zivilisationen)
* [BingAda](https://github.com/jfuica/bingada) (only for sound)
* [Quiza](https://github.com/nbrk/quiza) (archived)
* [qva](https://github.com/nbrk/qva)
* [VcAdaSfmlTetris](https://github.com/nguray/VcAdaSfmlTetris)
* [Spaceport](https://github.com/iatearock/spaceport) (unfinished)

## Distributions and indexes including ASFML
* [Alire](https://alire.ada.dev/crates/asfml)
* [FreeBSD](https://reviews.freebsd.org/R11:0e5cb2d39a0de284d0f3e75f65c6addc9ebd7265)

## Notes for developers

Steps to update to a new CSFML release:
1. Install the new CSFML release.
1. Change current directory to `include/generated`.
1. Run `make CSFML_PREFIX=/your/path/to/CSFML check`, in order to get the list of new symbols to import.
1. Read the release notes for SFML and CSFML to get an idea of API changes.
1. Compare the two tags (current bound release and new release) to see differences in header files, for example: https://github.com/SFML/CSFML/compare/2.5.2...2.6.0
1. Run `make CSFML_PREFIX=/your/path/to/CSFML generate` to get the automatically generated specifications.
1. Merge generated specifications with current ones and edit accordingly.
1. Update tests if needed.
1. Repeat until `make check` says everything is updated and compile and run tests.
1. Update version numbers in `include/sf.ads`
1. Regenerate documentation and update `README.md`.
1. Make new release in GitHub and in Alire.
