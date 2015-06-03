# PhpSpec Dev Wiki

If you are looking for the user documentation for PhpSpec, this is online at [phpspec.net](http://phpspec.net)

## Contributing to PhpSpec

To make a change to PhpSpec, open a PR directly to the `master` branch. Contributions to PhpSpec are expected to:

* Improve the tool in a way that encourages a BDD workflow
* Have considered Backward Compatibility with extensions and provided compatibility layers to avoid breaks as much as possible
* Have been driven by examples, so will be accompanied by relevant test coverage

If there is a release in the near future, pull requests may be assigned the milestone of a future release. In these cases they will be merged soon after that release.

## Coding standards

* We officially support PSR-2
* New classes should, in most cases, be declared `final` (this has not been upheld in the past but is the policy going forwards)
* Interfaces currently should be named `*Interface` for consistency but this may change in a future major release. To facilitate this, concrete classes should not be named the same as the interface they implement; try and find a more specific name for the concrete implementation.

## Release process

PhpSpec is actively maintained and under normal circumstances a new version will be released at least every few months.

A new version is released when one of the following conditions is met:

* A high-priority bug has been found and fixed
* New features have been added, the codebase is in a stable state, and there are no issues open that would prevent release

Whether a released version is a `major`, `minor` or `patch` version number is determined by the versioning policy.

### Current roadmap

* **2.2.0** - Expected Feb-Apr 2015. 
* **3.0.0** - 2016 at the earliest.

## Versioning policy

It is a goal of the project to at some point adopt [Semantic Versioning](http://semver.org) from version `3.0.0` and if possible sooner, however at the present time there are areas of the internal codebase that **may** be refactored in non-Backwardly Compatible ways during the `2.x.x` series.

It is not planned to introduce any backward compatibility breaks in the APIs users use to write specs; if that ever happens there will be a change in the Major version number.

PhpSpec versions are in the format `Major`.`Minor`.`Patch`

* *Patch* Version numbers indicate minor bug fixes, but no changes to external or internal APIs (as described in Semantic Versioning policies).

* *Minor* Version numbers indicate the changes implied by Patch version numbers and additionally there may be new features and new public APIs.  In extreme cases, there *may* be backward compatibility breaks in PhpSpec's internal APIs (see note below).

* *Major* Version numbers indicate the changes implied by Minor version numbers and additionally there may be backward compatibility breaks in the API used to build specs, and there may be widespread changes in the internal APIs used by Extensions.

### When are internal API breaks allowed?

The following conditions have to be met for a Minor version to have internal API breaks

1. The change must introduce a clear design improvement and clear benefits for maintainability in future
2. A compatibility layer must have been considered but have introduced too much complexity to reasonably be implemented.
3. Known extensions (specifically those linked in the PhpSpec documentation) must have been surveyed for usage.

### Consequences for users

When including PhpSpec in your projects you should be able to upgrade between minor versions with no incompatibility issues between your specs and newer versions of PhpSpec.  

This translates to a composer versioning something like `~2.1`.

You may find when a new version of PhpSpec is released that you cannot use it yet because one of your extensions has not been tested against it. In these instances you can help by notifying the extension maintainers, or even testing it yourself with the new version.

### Consequences for extension authors

Because changes inside minor patches are not planned to happen regularly, there is a very high chance extensions will continue working between minor releases.

However, because these breaks *may* happen you should only tag up to the next minor version.

This translates to a composer versioning something like '~2.1,<2.2'.

Once a new version of PhpSpec is released you can test your extension and update the dependencies.


