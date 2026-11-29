---
'@composio/core': patch
'@composio/python-sdk': patch
---

`dereferenceJsonSchema` (TypeScript) and `dereference_json_schema` (Python) copy the values of `const`, `default`, `enum` and `examples` as they are. A `$ref` key inside one of those values is data, but it used to be resolved: the value was replaced with the referenced schema, or the call threw `JsonSchemaRefResolutionError` when the pointer did not resolve.
