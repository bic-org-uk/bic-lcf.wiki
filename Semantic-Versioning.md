From version 1.1 onwards, the LCF Specification will use [Semantic Versioning](https://semver.org/) 2.0.0.

In summary given a version number MAJOR.MINOR.PATCH, increment the:

* **MAJOR** version when you make incompatible API changes,
* **MINOR** version when you add functionality in a backwards-compatible manner, and
* **PATCH** version when you make backwards-compatible bug fixes.

However, as this specification is not an API, there will necessarily be some flexibility in the interpretation.

# PATCH

**PATCH** updates will be for resolving what are clearly errors in the documentation, or for clarifications which do not change the technical specification. The exception is that PATCH updates may make a non-backwards compatible change to the XML Schema files, where due to an error the schema does not match the Data Frameworks and XML Binding documentation.

# MINOR

**MINOR** updates will add functionality in a backwards compatible manner. This may include the addition of optional\non-mandatory elements to the data model. Clients and Servers should expect unknown elements in XML messages, but these elements would be optional and safe to ignore.

# MAJOR

**MAJOR** updates will include changes which are not backwards compatible, and as a result will use different namespaces and web-service endpoints.