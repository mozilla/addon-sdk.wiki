##  Overview

- Changes should follow the [design guidelines][] for Jetpack
- All changes must be accompanied by tests
- In order to land, changes must have review from a core Jetpack developer
- Changes should have additional API review when needed
- Changes should have additional review from a Mozilla platform domain-expert when needed 

If you have questions, ask in [#jetpack on IRC][jetpack irc channel] or on the [Jetpack mailing list]. 

## How to Make Code Contributions

If you have code that you'd like to contribute the Jetpack project, follow these steps:

1. Look for your issue in the [bugs already filed][open bugs]
2. If no bug exists, [submit one][submit bug]
3. Make your changes, per the Overview
4. Write a test ([intro][test intro], [API][test API])
5. Submit pull request with a changes or attach patch to the bug. In case of
   pull request please use title in a form of `Bug XXX - description`.
6. Ask for code review to one of the Jetpack reviewers listed below. This
   step is optional, but could speed things up.

## Reviewers

All changes must be reviewed by someone on the Jetpack review crew:

### Current Reviewers

- [@ochameau][]
- [@mossop][]
- [@gozala][]
- [@wbamberg][]
- [@ZER0][]
- [@erikvold][]

### Reviewer Emeritus

- [@warner][]
- [@autonome][] a.k.a. **dietrich** on IRC & Bugzilla
- [@0c0w3][]
- [@mhammond][]
- [@mykmelez][]
- [@toolness][]

For review of Mozilla platform usage and best practices, ask [@autonome][],
[@0c0w3][], or [@mossop][] to find the domain expert.

For API and developer ergonomics review, ask [@gozala]. 

[design guidelines]:https://wiki.mozilla.org/Labs/Jetpack/Design_Guidelines
[jetpack irc channel]:irc://irc.mozilla.org/#jetpack
[Jetpack mailing list]:http://groups.google.com/group/mozilla-labs-jetpack
[open bugs]:https://bugzilla.mozilla.org/buglist.cgi?quicksearch=product%3ASDK
[submit bug]:https://bugzilla.mozilla.org/enter_bug.cgi?product=Add-on%20SDK&component=general
[test intro]:https://jetpack.mozillalabs.com/sdk/latest/docs/#guide/implementing-reusable-module
[test API]:https://jetpack.mozillalabs.com/sdk/latest/docs/#module/api-utils/unit-test

[@ochameau]:https://github.com/ochameau/
[@warner]:https://github.com/warner/
[@mossop]:https://github.com/mossop/
[@autonome]:https://github.com/autonome/
[@0c0w3]:https://github.com/0c0w3/
[@gozala]:https://github.com/Gozala/
[@mhammond]:https://github.com/mhammond/
[@mykmelez]:https://github.com/mykmelez/
[@wbamberg]:https://github.com/wbamberg/
[@toolness]:https://github.com/toolness/
[@ZER0]:https://github.com/ZER0/
[@erikvold]:https://github.com/erikvold/

