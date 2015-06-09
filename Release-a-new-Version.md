# Requirements
You need a account for [OOSRH of Sonatype](http://central.sonatype.org/pages/ossrh-guide.html#deployment)
And pgp installed for signgin ([Guide for gpg on Sonatype](http://central.sonatype.org/pages/working-with-pgp-signatures.html))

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
   ......
   <profiles>
       <profile>
          <id>ossrh</id>
          <activation>
          <activeByDefault>true</activeByDefault>
          </activation>
          <properties>
             <gpg.executable>gpg</gpg.executable>
             <gpg.passphrase>the_pass_phrase</gpg.passphrase>
          </properties>
       </profile>
   </profiles>
   ......
   </settings>
```
# Perform the release


