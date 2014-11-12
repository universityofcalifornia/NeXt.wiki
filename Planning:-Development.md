This document is intended to lay out some general principles around development. If you're looking for a development plan, please see [[Planning: Roadmap]].

## Workflow

Primarily, development should follow the **[GitHub Flow model](https://guides.github.com/introduction/flow)**. This model is based on two GitHub-facilitated actions: [forking a repository](https://help.github.com/articles/fork-a-repo) and [using pull requests](https://help.github.com/articles/using-pull-requests/).

## Versioning

Leverage Semantic Versioning 2.0 relatively closely:
http://semver.org

Only real variation from the spec is that the PATCH number, under our workflow, may include new features as long as they are part of larger overarching features already in the application (so like a few new fields for a profile, but not the introduction of an events calendar).

## Quality Assurance

Type  | Service | Status
------------- | ------------- | -------------
Continuous Integration  | Travis CI | [![Build Status](https://travis-ci.org/universityofcalifornia/NeXt.png?branch=master)](https://travis-ci.org/universityofcalifornia/NeXt)
Test Coverage | Coveralls | [![Coverage Status](https://coveralls.io/repos/universityofcalifornia/NeXt/badge.png?branch=master)](https://coveralls.io/r/universityofcalifornia/NeXt?branch=master)
Static Analysis | Code Climate | [![Code Climate](https://codeclimate.com/github/universityofcalifornia/NeXt.png)](https://codeclimate.com/github/universityofcalifornia/NeXt)
Dependencies | Gemnasium | [![Dependency Status](https://gemnasium.com/universityofcalifornia/NeXt.png)](https://gemnasium.com/universityofcalifornia/NeXt)
