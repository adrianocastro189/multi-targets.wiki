These are the steps to start a new release branch once a group of stories are ready to be developed.

1. Checkout `main` branch
1. Fetch origin
1. Determine what's the next version number according to [Semantic Versioning 2.0.0](https://semver.org/)
1. Create a new branch with `release-` + the version number, for example: `release-v1.1.0`
1. Edit the version number in the following files
    * [x] ~For each version of Memory.toc~
      * [x] ~Title~
      * [x] ~Version~
    * [ ] Run the **update-addon-version** job with **DevWowps**
    * [ ] `README.md`
      * [ ] Create a new version line with `### yyyy.mm.dd - version x.y.z`, replacing `x.y.z` with the version number
    * [ ] Update the Stormwind Library version in the metatable name where it's instantiated
1. Commit and push these changes with `Bump version to x.y.z` as the commity summary
1. Open a new release PR with the title `Release - vx.y.z`