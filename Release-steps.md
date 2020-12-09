## Automated Release

- Create a release at https://github.com/slick/slick/releases. Starting with 3.2.1 and the automated release process our release tags should follow the convention of starting with a `v`, for example `v3.2.1`.

- When the build on Travis CI is finished, the release should be available in the Sonatype staging repository where it has to be closed and released by someone who is authorized to publish under the `com.typesafe` group ID. https://oss.sonatype.org/

## Web Site

The web site still has to be updated manually:

- Update the main web site repository at https://github.com/slick/slick.github.com:
  - Update docs index page
  - Update recommended download version (unless making a milestone or RC release)
  - Create news item (copy old one and edit) in `news/_posts`. The log can be created with a command like the following (using the appropriate version number for the previous release):

     ```bash
     $ git log '--format=format:* [``%h``](https://github.com/slick/slick/commit/%H) %s' --no-merges 3.2.0..head
     ```
    The list of contributors can be generated like this:

    ```bash
    $ git log '--format=format:* [``%h``](https://github.com/slick/slick/commit/%H) %s' --merges 3.1.1..head | grep -v "from slick/tmp" | sed -e 's/.* from //' | grep -v "Merge branch" | sed -e 's|/.*||' | sort | uniq | sed -e 's|\(.*\)|, [\1](https://github.com/\1)|'
    ```

- Announce the release on the Slick mailing list and through the usual Lightbend channels
  - https://gitter.im/slick/slick
  - https://groups.google.com/forum/#!forum/scalaquery
  - https://twitter.com/
  - https://users.scala-lang.org/c/announce

## Documentation

If you need to release the documentation manually, do the following

- Check out the release tag on a local machine

- Run `makeSite` with the correct version number, for example:

  ```bash
  $ sbt 'set every version := "3.2.1"' clean packageDoc ornate
  ```

- Copy `doc/target` to a local checkout of https://github.com/slick/doc with the appropriate path for the version number and push the changes to the repository, for example:

  ```bash
  $ cp -r doc/target ../slick-doc/3.2.1
  ```

