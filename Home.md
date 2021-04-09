Welcome to the ASFML wiki!

## Steps to create a new release
1. Install the new release in the OS and use `include/generated/check.sh` to get the list of new symbols to import.
1. Read the release nots for SFML to get an idea of API changes.
1. Compare the two tags (current bound release and new release) to see differences in header files, for example: https://github.com/SFML/CSFML/compare/2.4...2.5
1. Run `include/generated/gen.sh` to get the automatically generated specifications.
1. Merge generated specifications with current ones and edit accordingly.
1. Update tests if needed.
1. Repeat until `check.sh` says everything is updated and compile and run tests.
1. Update version numbers in `include/sf.ads`
1. Regenerate documentation and update README.
1. Make new release in GitHub.