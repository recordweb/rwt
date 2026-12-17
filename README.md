# RecordWeb Terminology (RWT)

RWT defines the terms that are used across RecordWeb reports. A term is defined once here, and other reports such as RWP and RWC refer to this definition instead of repeating it.

**Status:** Draft Community Group Report. Published at <https://recordweb.github.io/rwt/>.

## What RWT is, and what it is not

- RWT fixes the **meaning** of a term. The English text is normative for meaning.
- Requirements that use a term (RFC 2119 keywords) stay in the report that needs them, for example in [RWP](https://github.com/recordweb/rwp).
- German terms are informative translations.

## Contents

| File | Purpose |
|---|---|
| `index.bs` | The report, written in [Bikeshed](https://speced.github.io/bikeshed/). Published as HTML. |
| `rwt.ttl` | The same terms as a [SKOS](https://www.w3.org/TR/skos-reference/) concept scheme, with English and German labels and definitions. |

Every term has a stable identifier. The `id` of a definition in `index.bs` is the local name of the concept in `rwt.ttl`. For example, the term "DID provider" is `#did-provider` in the report and `rwt:did-provider` in the concept scheme.

| Prefix | IRI | Use |
|---|---|---|
| `rwt:` | `https://w3id.org/recordweb/terms#` | RecordWeb terminology |
| `rwo:` | `https://w3id.org/recordweb/ontology#` | RecordWeb ontology |

## Terms in this version

- Record terms: Record, recordId, namespace
- Content terms: content, content value, content fragment, fragment scheme
- Resolution and provision: namespace resolution, namespace resolver, namespace provider, DID resolution, DID resolver, DID provider
- Roles: role, producer, custodian, consumer, source adapter, attester, verifier

A role (provider) provides something. A resolver is the component that resolves it. This applies to namespaces and to DIDs.

## Using a term in another report

In a Bikeshed report, add an `anchors` block that points to RWT, and a bibliographic entry:

```html
<pre class="anchors">
urlPrefix: https://recordweb.github.io/rwt/; spec: RWT
    type: dfn
        text: custodian; url: #custodian
        text: DID provider; url: #did-provider
</pre>

<pre class="biblio">
{
  "RWT": {
    "title": "RecordWeb Terminology",
    "href": "https://recordweb.github.io/rwt/",
    "publisher": "RecordWeb Community Group",
    "status": "Draft Community Group Report"
  }
}
</pre>
```

Then link the term in the text:

```markdown
A [=custodian=] MUST retain the information required to verify each Record it manages.
```

A term that RWT defines should not be defined again with its own `<dfn>` in the other report.

## Build locally

```sh
pip install bikeshed
bikeshed update
bikeshed spec index.bs
```

This produces `index.html`. Keep `index.bs` and `rwt.ttl` consistent: when a definition changes, change both files in the same commit.

## Contributing

Governance, the contribution process and the Call for Consensus (CfC) are described in the [recordweb/.github](https://github.com/recordweb/.github) repository. Discuss changes to a term in an issue in this repository. A change to the meaning of a term that RWP uses normatively follows the technical decision process in the governance document.

## License

Contributions are made under the W3C Community Contributor License Agreement (CLA). The document is published by the RecordWeb Community Group under the W3C document license.
