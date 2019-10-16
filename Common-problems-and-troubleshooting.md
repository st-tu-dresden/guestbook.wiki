On this page, we collect some common problems and their solutions, that are encountered during development with Java, Maven and Spring.

## Common problems

### Maven – Fatal error compiling: invalid target release: 11

**Explanation**: This means that Maven picked up the wrong Java version to compile the project.

**Solution**: Ensure you have [installed OpenJDK 11 correctly](#ensure-a-proper-openjdk-11-installation). 


## Common solutions

### Ensure a proper OpenJDK 11 installation

Both `java -version` and `javac -version` should identify as OpenJDK 11. If this is not the case, you should modify your `PATH` environment variable so that the `bin` directory of OpenJDK 11 has priority over any other JDK/JRE version. Furthermore, check that in case the `JAVA_HOME` environment variable is set, it points to the corresponding OpenJDK 11 directory.

Note that the procedures to modify environment variables vary between operating systems (Google is your friend), and that in most cases you need to either login again or restart your command line session for the changes to become active.
