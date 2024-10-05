Note to self on how to release the project.

# Release process
## Preconditions
- `NumberTypesTest#shouldSupportAllJdkNumberTypes` passes (must be run locally outside of Maven)
- Java 8 is default version `java -version`
- `gpg` command available on machine: `whereis gpg`
- gpg + Github SSH key known (to check: `ssh git@github.com`)
- Login details for ossrh repo and gpg key present in /.m2/settings.xml (must match repo ID of pom.xml)
  - https://oss.sonatype.org/#profile;User%20Token
- Latest build successful (see [GitHub actions](https://github.com/ljacqu/JavaTypeResolver/actions?query=branch%3Amaster))
- Ensure that Javadoc can be generated without errors: `mvn javadoc:javadoc`
- No local changes
- Dependencies branch merged (or intentionally not)

## Preparation
- Clone new copy: `git clone git@github.com:ljacqu/JavaTypeResolver.git typeresolver-release && cd typeresolver-release`
  - If this fails (access denied), probably the SSH key for GitHub is not properly set up. Do not clone with the https URL as it may create issues in the releasing process later on!
- Not releasing from master? Run `git fetch && git switch other-branch`, otherwise go to next point
- Create new branch `git checkout -b release && git push --set-upstream origin release`
- Check right Git author settings `git config user.name && git config user.email`
  - Otherwise change them with `git config --global user.name ljacqu && git config --global user.email ljacqu@users.noreply.github.com`

## Prepare release
- `mvn release:prepare -P release`
  - Specify tag name as `v0.2.0` (for version 0.2.0)
- Use dryRun to test: `mvn release:prepare -P release -DdryRun=true`

<details>
  <summary>If it failed:</summary>

- `mvn release:rollback -P release`
- delete remote branch: `git push origin :<tag-name>` 
- delete the [release tag](https://github.com/ljacqu/JavaTypeResolver/tags) if it was created
- delete the local checkout

</details>

## Perform release
- `mvn release:perform -P release`
- merge `release` branch into master, delete `release`
- delete project copy

## Check release success
- Check on https://oss.sonatype.org/#nexus-search;gav~ch.jalu~typeresolver~~~

## Project cleanup
- Close GitHub [milestone](https://github.com/ljacqu/JavaTypeResolver/milestones)
- Create a [release](https://github.com/ljacqu/JavaTypeResolver/releases) entry
- Update version in README and add entry to changelog