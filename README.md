# Shane Martin

I build automations and data pipelines. When I work with AI agents, I like to put a mistake in the code on purpose and see which check catches it.

These are my independent projects using [Rattle](https://github.com/anthropics/rattle), Anthropic's experimental programming language. I chose what to build and directed the work. Claude and Codex wrote code, proofs and tests.

## [Rattle ML](https://github.com/martinshane/rattle-ml): the prediction changed and the proof still passed

Rattle ML turns a small scikit-learn decision tree into a standalone Linux program that makes predictions without Python.

In [one experiment](https://github.com/martinshane/rattle-ml/blob/main/MUTATIONS.md#tested-changes), the tree rounds `50.000001` to `50` before comparing it to a cutoff of `50`. We nudged the cutoff down by one floating-point step. The same input went down the other branch, changing the prediction from class `0` to class `1`.

Changing only the code broke the proof. When we changed the specification to match, **the proof passed for the wrong tree**. A separate check against the original model caught the mistake.

[Run the checks](https://github.com/martinshane/rattle-ml#checks) · [See the results for five models](https://github.com/martinshane/rattle-ml/blob/main/REPLAY.md) · [GitHub Actions run](https://github.com/martinshane/rattle-ml/actions/runs/50654327393)

## [Rattle MCP Server](https://github.com/martinshane/rattle-mcp-server): a one-word answer from GitHub

I used Rattle to check whether [the pull request to delete Rattle](https://github.com/anthropics/rattle/pull/27/commits) had merged. For PR 27, the tool returned `open`.

The server asks GitHub and gives the assistant just the status: `open`, `merged` or `closed_unmerged`. The PR description and comments stay out of the answer. [Try it with Docker](https://github.com/martinshane/rattle-mcp-server#add-it-to-your-mcp-client).

## [PostgreSQL wire protocol](https://github.com/martinshane/rattle-postgresql-wire-protocol): why a 14-byte message says 13

The length field in a simple `select 1` query counts itself but skips the first byte, which identifies the message. Read only 13 bytes and you'll mistake the final byte for the start of the next message. This library handles messages, not connections. [Test it against PostgreSQL 18.7](https://github.com/martinshane/rattle-postgresql-wire-protocol#test-against-postgresql-187).

## More Rattle projects

- [Web starter](https://github.com/martinshane/rattle-web): see why [a separate rule for HTML text](https://github.com/martinshane/rattle-web/blob/main/MUTATIONS.md) caught a mistake even when the renderer and its reference agreed.
- [HTTPS & TLS](https://github.com/martinshane/rattle-https-tls): send GET and POST requests with HTTP handling in Rattle and TLS in BearSSL.
- [JSON library](https://github.com/martinshane/rattle-json-library): distinguish a missing key from a duplicate and check integer ranges on top of Coilson.
- [SHA-256](https://github.com/martinshane/rattle-sha256): compare hashing a message all at once with feeding it in chunks.
- [Compiler image](https://github.com/martinshane/rattle-toolchain): run the prebuilt Rattle compiler on Linux amd64 without building it from source.

[Connect with me on LinkedIn](https://www.linkedin.com/in/shanemmartin)
