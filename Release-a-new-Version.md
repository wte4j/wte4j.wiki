# Requirements
You need a account for [OOSRH of Sonatype](http://central.sonatype.org/pages/ossrh-guide.html#deployment)
And gpg installed for signing ([Guide for gpg on Sonatype](http://central.sonatype.org/pages/working-with-pgp-signatures.html))

# Maven Settings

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
# Perform the release

´´´
   mvn clean release:prepare -Prelease
   mvn release:perform
