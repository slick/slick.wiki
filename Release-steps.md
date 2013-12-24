## Requirements
* All DBMS installed and activated in test-dbs/database.properties 
* gpg plugin for sbt installed `.sbt/plugins/gpg.sbt`: `addSbtPlugin("com.jsuereth" % "xsbt-gpg-plugin" % "0.6")`
* keys setup for pgp plugin
* you have a sonatype account https://oss.sonatype.org/ and permissions for typesafe
* `.sbt/sonatype.sbt`: `credentials += Credentials("Sonatype Nexus Repository Manager", 
                           "oss.sonatype.org", 
                           "XXX USER XXX",
                           "XXX PASS XXX")`

## Steps
* optional: branch and checkout release specific branch
* change Slick and Scala versions in `project/Build.scala` and `src/sphinx/conf.py`
* transfer changes in copy test-dbs/database.properties.example to test-dbs/database.properties
* `sbt clean`
* `sbt make-site`
* `sbt test-only`
* `sbt doctest:test`
* `sbt publish-local`
* Update and test slick-examples
* Update and test slick-codegen-example
* Update and test slick-codegen-customization-example
* Update and test slick-extensions
* Update and test slick-testkit-example
* Tag release, e.g. `git tag -a -m "Release 0.10.0" 0.10.0`, and push to github
 * do the same for slick-examples, slick-extensions and slick-textkit-example, slick-codegen-example, slick-codegen-customization-example
* Copy generated docs from target/site/ into a new folder with the version number under https://github.com/slick/doc/tree/gh-pages
* Unzip the doc JAR into a new "api" folder under the docs generated in the previous step
* slick.typesafe.com / https://github.com/slick/slick.github.com
 * update docs version
 * create news item (copy old one and edit) in slick.typesafe.com news\_posts using * create log summary using [this command line](https://gist.github.com/cvogt/5924001/raw/50ecaff0d3b49472dbc01959f6a5d09ad004adc7/gistfile1.txt), but change the mentioned version to the previous released version
 * update download version
* `sbt publish`
* Go to sonatype - staging repositories
 * select slick
 * close
 * release
* Publish slick-extensions (to Typesafe repository)
* Update download page at typesafe.com with new version
* Announce the release on the Slick mailing list and through the usual Typesafe channels

## 1.0.0-RC2 release
* Publish against old groupId with relocation info (http://maven.apache.org/guides/mini/guide-relocation.html)