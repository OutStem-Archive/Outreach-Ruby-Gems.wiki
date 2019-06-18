# Ruby Git Client (Release)
## Class Methods (class Release)

### increaseVersion(version, releaseType)
Used to increase the Maven project version.

Params:
 + version (String): Version of the project  
 + releaseType (String): The release type of the project (either "major" or "minor")

Returns newly versioned project value.

### getProjectVersion(projectLocation)
Gets the version of a maven project.

Params:
 + projectLocation (String): Location of where the Maven project resides on disk

Returns the version of the maven project at the project location.

### removeSnapshot(version)
Removes the word "-SNAPSHOT" from a string.

Params:
 + version (String): Version that contains the word "-SNAPSHOT"

Returns a string containing the version without the word "-SNAPSHOT" .

### mavenVersion(projectLocation, newVersion)
Gets the maven version of a project.  
Note: must have Maven 3.x or higher installed.

Params:
 + projectLocation (String): Change directories to the projectLocation location
 + newVersion (String): Change the maven project version to the newVersion

### gitMerge(projectLocation, branch) 
Performs a merge operation between two branches.

Params: 
 + projectLocation (String): Change directories to the projectLocation location
 + branch (String): The branch you would like to merge into your project

### gitCheckout(projectLocation, branch)
Performs a checkout operation on a repository.

Params: 
 + projectLocation (String): Change directories to the projectLocation location
 + branch (String): The branch you would like to check out

### gitAddAll(projectLocation)
Performs an `add .` operation on a repository.

Params:
 + projectLocation (String): Change directories to the projectLocation location

### gitCommit(projectLocation, commitMessage)
Performs a commit operation on a repository.

Params:
 + projectLocation (String): Change directories to the projectLocation location
 + commitMessage (String): Message to add to the git commit

### gitPush(projectLocation)
Performs a push operation on a repository.

Params:
 + projectLocation (String): Change directories to the projectLocation location

### gitTag(projectLocation, tagName)
Perform a tag operation on a repository.

Params:
 + projectLocation (String): Change directories to the projectLocation location
 + tagName (String): Name of the tag to apply

### changeVersionNumber(file, from, to)
Change the contents of a file, which takes the text `from` and converts it to `to`.

Params:
 + file (File): File to be changed
 + from (String): The original string value
 + to (String): The string value to change the `from` value to

Returns the changed file with the `to` text replacing `from`.




