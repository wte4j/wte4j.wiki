Currently the release of a new version an publish it in the maven central repository is a manual task. Snaphots are build an loaded to [OOSRH Snapshot Repository](https://oss.sonatype.org/content/repositories/snapshots/) automatically by continuous integration builds.

### Requirements
You need a account for [OOSRH of Sonatype](http://central.sonatype.org/pages/ossrh-guide.html#deployment)
And gpg installed for signing ([Guide for gpg on Sonatype](http://central.sonatype.org/pages/working-with-pgp-signatures.html))

### Maven Settings
You need the following entries in your settings.xml for maven (~/.m2/settings.xml):
 ```
   <settings>
   ......
   <server>
       <id>ossrh</id>
       <username>yourJiraAccount</username>
       <password>yourJiraPassword</password>
   <server>
   <server>
      <id>gpg.passphrase</id>
      <passphrase>clear or encrypted text</passphrase>
   </server>
   
   ......
   </settings>
```
### Perform the release

```
   mvn clean release:prepare 
```
This will update versions in the pom-files, runs the build, creates the tags in the git repository. Use the released Version-Number as Tag name, when the plugin asks you for the tag name.
```
   mvn release:perform
```
This will upload the artifacts to the staging repository of the Sonatype OOSRH.
Then release the artifacts to the central repository with:
```
cd target/checkout
mvn nexus-staging:release
```
