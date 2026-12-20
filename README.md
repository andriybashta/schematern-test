# SchemaTern pull request tests

This repository checks the [SchemaTern Action](https://github.com/andriybashta/schematern) against a small OpenAPI document. Each pull request starts from the same version of [api.yaml](api.yaml).

| Change | Expected result |
| --- | --- |
| Add `GET /orders` | Pass with one compatible change and exit code 0 |
| Remove `GET /items` | Fail with one breaking change and exit code 1 |

A failed setup or incomplete comparison does not count as a successful negative test. Open the **API compatibility** job to see the exit code and changed paths. The [workflow](.github/workflows/schematern.yml) reads repository contents and writes a job summary. It uses no application credentials, external service or pull request comments.
