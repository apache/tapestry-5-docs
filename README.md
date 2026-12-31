# Apache Tapestry API Documentation

The Javadoc and CoffeeScript documentation of Apache Tapestry releases, served at <https://tapestry.apache.org/docs/>.

> Only the latest patch release of each minor version is kept, e.g. `5.8.7` for 5.8.x.
URLs of older patch releases and of the legacy locations (`/current`, `/stable`, `/5.4/…`) are redirected by the `.htaccess` file of [tapestry-5-site-builder](https://github.com/apache/tapestry-5-site-builder).

## Branches

| Branch        | Contents                                          | Served at                                   |
|---------------|---------------------------------------------------|---------------------------------------------|
| `main`        | This README and the GitHub settings (`.asf.yaml`) | not served                                  |
| `asf-staging` | The documentation, one folder per version         | <https://tapestry.staged.apache.org/docs/>  |
| `asf-site`    | Same as `asf-staging`, once approved              | <https://tapestry.apache.org/docs/>         |

The documentation only lives in `asf-staging` and `asf-site`, never in `main`.

Each branch has its own `.asf.yaml`: don't change it when merging between them.

Each version folder has the same layout:

```
5.9.2/
├── index.html          Landing page linking to both docs
├── apidocs/            Javadoc
├── coffeescript/       CoffeeScript docs
├── bootstrap-2.2.2/    Styles of the landing page
└── tapestry-logo.png
```

## Adding a release

1. Get the documentation of the release (see below), then on `asf-staging`:
   - add it as a new folder named after the version, and
   - remove the folder of the previous patch release of the same minor version, if there is one.
2. Commit and push `asf-staging`, then check the result on the staged site.
3. In tapestry-5-site-builder, update `.htaccess`:
   - point `/current` to the new version, if it's the latest release, and
   - add the new patch version to the redirect of its minor version.
4. To publish, merge `asf-staging` into `asf-site`.

### Getting the documentation

Preferably, use the `apache-tapestry-<version>-apidocs.zip` of the release, as it's exactly what was released.
It contains the landing page and both docs in the folder layout above.

Otherwise, build it from the release tag of [tapestry-5](https://github.com/apache/tapestry-5):

```shell
./gradlew --no-daemon clean aggregateJavadoc coffeeScriptDocs
```

The output is written to `build/documentation/javadocs` and `build/documentation/coffeescript`.
The landing page is `src/docroot-template/index.html`, with `@version@` replaced by the version.

Things to know about the build:

- **Use JDK 17 or newer.**
  `tapestry-spring` requires Java 17 and is left out of the build, and the Javadoc, on older JDKs.
  Until it's fixed in tapestry-5, the build needs two changes to get a complete and styled Javadoc on JDK 17: the `exclude "org/apache/tapestry5/spring/**"` in `build.gradle` must be removed, and the doclet needs the `src/javadoc/stylesheet17.css` theme instead of `stylesheet7.css`.

- **The CoffeeScript docs need [docco](https://www.npmjs.com/package/docco) 0.7.0** on the `PATH`.
  It must be 0.7.0: 0.6.x uses a different template, and 0.8.0 and newer write the full source paths into the output.
  docco's dependency versions are unbounded, so pin them to versions of that time:

  ```shell
  npm install docco@0.7.0 commander@2.6.0 marked@0.3.2 fs-extra@0.14.0 underscore@1.7.0 highlight.js@8.4.0
  export PATH="$PWD/node_modules/.bin:$PATH"
  ```

- **Run Gradle with `--no-daemon`**, or `docco` might not be found:
  a running daemon looks up executables on the `PATH` it was started with.
