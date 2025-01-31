# Build Setting
## Install maven
- This project use `maven` as a build system.
- For build the project, `maven` must be installed.
  - If using homebrew, command `brew install mvn` on terminal.

## Change JDK version
- When you install `maven` using homebrew, default JDK version would be `JDK 23` which is not compatible with this project.
- This project use `JDK 1.8` for java jobs.

### Download JDK 1.8
- On apple silicon on mac, we need to install `adoptopenjdk8` for `JDK 1.8`.
  - Command `brew tap AdoptOpenJDK/adoptopenjdk`
  - Command `brew install --cask adoptopenjdk8`
  - Add `export JAVA_HOME=$(/usr/libexec/java_home -v 1.8)` on ~/.zshenv
  - Command `source ~/.zshenv`
  - Check JDK version in maven by `mvn -v`

## Build project
- Use `mvn package -DskipTests` on project root, you can build `.jar` output
  - Output file is in `root/module/target`

## After task
- After build the project, you need to change the JAVA_HOME path for default one.