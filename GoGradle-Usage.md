## Step 1: Gradle and plugin Setup
Install Gradle and download gogradle plugin

## Step 2: Setup build.gradle
download build.gradle
## Step 3: Modify .gitignore
    # Gogradle folders
    .gogradle
    .gradle
    
    # Binaries for programs and plugins
    release
    *.exe
    *.exe~
    *.dll
    *.so
    *.dylib
    
    # Test binary, build with `go test -c`
    *.test
    
    # Output of the go coverage tool, specifically when used with LiteIDE
    *.out

## Step 4: BUILD
gradle build
gradle build --rerun-tasks
gradle quickbuild