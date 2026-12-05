# TODO

<p align="center"><a href="TODO.md">English</a> · <a href="docs/TODO_es.md">Español</a></p>

Only what is **open**, laid out like a Trello board. A task lives here **or** in
the [ROADMAP](ROADMAP.md) (ideas), never in both. When a task is finished *and
tested* it is deleted from this file: if it affects users it stays in the
[CHANGELOG](CHANGELOG.md); if it is only worth remembering it goes to
[docs/HISTORY.md](docs/HISTORY.md).

## In progress / next

_(Nothing in progress.)_

## To do

Ordered by priority within each area.

### Releases and CI

- [ ] **Coverage threshold that breaks the build.** Add the JaCoCo `check` goal to
      `pom.xml` with a minimum coverage (the value is to be agreed). Done when
      the build fails if coverage drops below it.
- [ ] **`-SNAPSHOT` version convention between releases.** Today the build
      version is always the last tag's. Decide and apply a `X.Y.Z-SNAPSHOT`
      scheme in `pom.xml` and describe when to flip it in
      [CONTRIBUTING](CONTRIBUTING.md#releasing-a-version). Done when a build made
      between two tags does not report itself as the already-released version.
- [ ] **Linux / macOS packaging.** Extend `release.yml` beyond `windows-latest`
      (`jpackage` needs a runner of each OS, and someone able to test the result
      there). Done when a tag also attaches the artifacts of each OS that is
      supported.

## Tests

Implemented, still to be checked.

- [ ] **Release body from the CHANGELOG.** `release.yml` now fills the GitHub
      Release body with the tag's `CHANGELOG.md` section (and fails if there is
      none). Push the next `vX.Y.Z` tag and check the release page shows that
      section.
- [ ] **Version shown by «About» in an installed build** (to be confirmed). «About»
      reads the version from a Maven-filtered `app.properties`. Install the
      `.msi` (or unzip the portable version) of a release and check that
      Settings → About shows the right version.
