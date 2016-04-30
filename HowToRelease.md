This is an example of what needs to be done to release PowerMock (version 0.9 is used as an example)

  1. Use Java 6 to test ObjenesisDeepClonerTest and easymock/junit4-test (some tests have been disabled for Java 8 due to JVM crash or byte-code issues)
  1. Update the changelog.txt and add the date when 0.9 was released to the header.
  1. Switch to JDK 8
  1. `mvn release:prepare -Prelease,acceptance -DautoVersionSubmodules=true -DdevelopmentVersion=1.0-SNAPSHOT`
     If it fails saying that pom.xml file already exists this is because of a bug in the maven release or SVN tool. A work-around is to do:
      1. mvn install -Dmaven.test.skip=true -o
      1. mvn release:prepare -Dresume
  1. mvn release:perform -Prelease,acceptance
  1. Create the download binaries
      1. Copy the generated release jar/zip files to a temporary folder
      1. Since mockito2 is not generated automatically (since profile mockito and mockito2 clashes) reset git to the hash of the released version and then go into the release folder run `mvn clean install -Prelease,mockito2` to generate the binaries for mockito2. Copy these to the temporary folder.
      1. Open all zip files and replace the powermock jars with the corresponding full jar. Also make sure that the dependencies are correct.
  1. Log in to [Sonatype](https://oss.sonatype.org)
    1. Delete the release projects so that they're not synced to maven central
    1. Close and then release
  1. Generate javadoc by running the `generate_javadoc.sh` script (this should be done after the sync process have taken place to Maven central)
  1. At the powermock website, upload the artifacts copied in step 3 and write an appropriate description. Don't forget to add powermock-0.9-full.jar and powermock-0.9-src.zip as featured.
  1. Update the documentation on the wiki! Don't forget updating all the links, news etc.
  1. Send an e-mail to the google group mailing list (powermock@googlegroups.com) announcing the new release.