# Rules Identifiers
Rules have a ruleID field, a reference value which is the unique identifier for a rule.

A RuleID is made up of two parts
```rule naming authority code``` and ```rule number``` seperated by a ```-``` (hyphen).

To solve the problem of uniqueness in a human-readable manner we are inspired by a scheme and process that was developed
to [
manage CVE names and numbers](https://www.govinfo.gov/content/pkg/GOVPUB-C13-e1840672bcc4d823d5a2b11dcb45d280/pdf/GOVPUB-C13e1840672bcc4d823d5a2b11dcb45d280.pdf). By standardizing on a naming and numbering scheme the CVE developers were able
to create

* a comprehensive list of publicly known software flaws
* a globally unique name to identify each vulnerability
* a basis for discussing priorities and the risks of vulnerabilities
* a way for disparate products and services to integrate vulnerability information

Similarly, by standardizing on a naming and numbering scheme we can create

* a comprehensive list of known cloud security rules
* a globally unique name to identify each rule
* a basis for discussing vulnerabilities, rules and remediation
* a way for a user of disparate products and services to integrate rules and their products and services

### Rule Naming Authority Code
A rule naming authority is any individual or organization that wants develop and publish public rules. Open Raven, the
developers of Magpie are a rule naming authority using the RuleID opnrvn. While not required, we recommend people
that are developing private rules also register for a namespace to avoid potential local rule clashes.

If you would like to be a rule naming authority submit a PR against this page with your details and your preferred 
six character string.

The current Rule Naming Authorities and their namespaces are 

[Open Raven](https://www.openraven.com) - opnrvn