## Change log
----------------------

Version 8-SNAPSHOT
-------------

CHANGED:

- this version needs Java 25, which makes it a new major version; 7 is the last one for Java 17
- update of gradle to new version 9.9.4
- update of gradle plugins: spotless to version 8.12.0, version-catalog-update to 1.1.3, lombok to 9.8.3, and versions
  to 0.67.0 under its new id 'io.github.ben-manes.versions'
- update of dependency lombok to new version 1.18.48, which is needed at compile time only
- update of test dependencies junit-jupiter to version 6.1.3, mockito to 5.25.0, commons-text to 1.15.0, file-worker
  to 21.1, gradle-migration-data to 3.0, jobj-core to 10.0, silly-collection to 30.0 and silly-io to 5.0
- releases go to Maven Central through the Central Portal, as in the rest of the family: the
  `com.gradleup.nmcp` plugin uploads, the maintainer releases each deployment in the Portal, and a
  `RELEASE-*` tag runs `publish.yml`, which signs with the signing subkey that the secret
  `GPG_KEY_ID` names. An upload leaves only from CI, a release only from its tag; a half-configured
  key and a release without a key are refused. The OSSRH staging API settings, the switch that held
  the checksums to md5 and sha1, and the Makefile targets `central-upload`, `central-list`,
  `central-upload-repository`, `central-drop`, `publish` and `release` are gone; `make tag-release`
  refuses a SNAPSHOT version and asks for `CONFIRM=yes` (#19)
- the javadoc jar holds no web fonts any more, which made it about 4 MB larger; the pages use the fonts of the system

Version 7
-------------

ADDED:

- new CHANGELOG.md file created

Notable links:
[keep a changelog](http://keepachangelog.com/en/1.0.0/) Don’t let your friends dump git logs into changelogs
