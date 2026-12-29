Build runner for a private project. No source code is stored here.

Workflows:
- gate.yml    - checks out a commit, runs the full test suite, compiles the web build. Never publishes.
- release.yml - inputs: sha, dir, carry, repo. Full test gate, then windows parts + installer bat, then the web build. Publishes to surge.
