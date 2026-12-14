# Working on Assembly

The maintainer works directly on main. Short-lived branches are useful when experiments overlap. Discuss a proposed change in an issue before spending time on an outside contribution.

Read the repository instructions and run its wrapper from the build root. Use Java 25, run `./gradlew spotlessApply`, inspect the diff and run `./gradlew check`. Include a focused test that would have caught the bug. Explain what a builder can now do and what remains unverified.

Keep commands that affect a world explicit and reviewable. Use synthetic fixtures, disposable sites and offline adapters for tests. Never post a live server address, world backup or credentials in an issue.

Prefer small commits with a plain imperative subject. Explain invariants and failure behavior close to the code that depends on them. A reader should be able to understand the change from the repository alone.
