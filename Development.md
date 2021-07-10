## Generated Documentation
* [Repository](https://github.com/lightray22/andromeda-server-docs)
* [Doctum Output](https://lightray22.github.io/andromeda-server-docs/doctum_build)
* [PhpDocumentor Output](https://lightray22.github.io/andromeda-server-docs/phpdoc)

[USAGE.txt](https://lightray22.github.io/andromeda-server-docs/USAGE.txt) has the output of the `server usage` command (all API calls).

The API documentation is generated using the tools/mkdocs script.

## Versioning Scheme
Andromeda follows the standard major.minor.patch version scheme.  

* New patch versions are only for bugfixes and security updates and shall not break any APIs.
* New minor versions may introduce new (optional) features but may not break APIs.
* New major versions may remove or change APIs (no restrictions).

The rules apply to both internal and external APIs.  External client programs must support the major version exactly. They should work with newer minor versions than they explicitly support, just without the newer functionality.  Server patch versions are not revealed to non-admin users.
