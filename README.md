# Shared project configuration

The [organization profile](profile/README.md) introduces the projects. GitHub uses the community files here as defaults when a project has no copy of its own.

Each project calls [Java CI](.github/workflows/java-ci.yml) from its own push workflow. A caller pins a commit in this repository. After editing the workflow, update the callers and check their runs. Keep repository contents read-only during verification.

The Engine and the extensions are checked on several machines at once. `checks` leaves out the longest test tasks, and the other parts run them. For the Engine those are two halves of `:cli:conformance` and the tests of `build-logic`. For an extension they are the parts of `planTest`, or of `roadTest` in Roadways. A task that `checks` leaves out has to be one that another part runs. A repository has to understand `-PconformancePart`, `-PplanPart` or `-ProadPart` before its pin moves here, or each part runs everything.

Java CI keeps two caches: what Gradle downloaded, and the Engine runtime that the extensions pin. Only a run on main saves them, and other branches read them. Task results are not kept, so a green run means that its tests ran. On main two projects rely on an earlier run for their longest tests. Roadways leaves its road tests out there. Infrastructure leaves its plan checks out when they already passed for the same commit, and names that run in the summary. To start both afresh, raise the version in their keys.

## Publishing Java APIs

| Project | Gradle modules |
| --- | --- |
| Assembly Engine | `extension-api`, `authoring-api` |
| Assembly Studio | `studio-api`, `studio-testkit` |

Each API publishes under `org.assemblyengine`. Set the version in its module build file. Change versions deliberately. If a published binary or its dependencies change, use a fresh version.

1. Run `./gradlew publishAllPublicationsToStagingRepository` in the project's Gradle root. Review the jars, dependencies, sources, Javadoc and POM under `build/api-repository`.
2. Merge the two staging directories into a temporary local Maven repository. Earthworks also compiles an older formation example against `org.assemblyengine:extension-api:0.5.22`. [Add that version alongside the current APIs](https://github.com/AssemblyEngineers/assembly-earthworks#add-the-compatibility-api-to-a-local-repository) and [select the pinned Engine](https://github.com/AssemblyEngineers/assembly-earthworks#offline-integration-checks). From the Earthworks checkout, run `./gradlew -PapiRepository=/absolute/path/to/repository build fixtureSite`.
3. Push to main and check the build. In the project's Actions tab, run **Publish API** on main for the specific module. Publish a dependency before its consumers. The workflow uses GitHub's job token.
4. Verify the version in the project's GitHub Packages listing. Update dependent builds and test from an empty Gradle dependency cache.

GitHub Packages requires authentication for Maven downloads. Follow the [Gradle registry guide](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-gradle-registry) and use the Earthworks README for the property names. Do not put access tokens in a repository.

The publication workflow only distributes Java APIs. It does not publish desktop applications, servers or installable extensions.
