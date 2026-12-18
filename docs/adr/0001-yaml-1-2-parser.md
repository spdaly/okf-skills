# Parse frontmatter with ruamel.yaml (YAML 1.2), not PyYAML

OKF v0.3 §4 says frontmatter MUST parse as YAML 1.2 with the core schema, but PyYAML implements YAML 1.1: it read `type: yes` as `True` (so the file silently stopped being a concept), `status: off` as `False`, `010` as `8`, and `1:20` as `80`. We moved every shipped reader and writer (validator, MCP server, visualizer, `okf_init.py`) and the tests to `ruamel.yaml` in safe, pure-Python mode, so the plugin reads frontmatter the way the spec says every tool should.

## Considered Options

- **A SafeLoader subclass that strips PyYAML's YAML 1.1 resolvers** (about 20 lines, no new dependency). Rejected: it reimplements a parser's schema by hand and still reads YAML 1.1 everywhere we forget to patch.
- **ruamel.yaml** (chosen): a maintained YAML 1.2 parser. It also rejects duplicate keys natively, which retires our `UniqueKeyLoader`.

## Consequences

- `pure=True` is required: ruamel's C loader (`ruamel.yaml.clib`) follows YAML 1.1.
- ruamel still honours `<<` merge keys, which the 1.2 core schema does not define; we turn merging off so `<<` is a plain key, as a core-schema reader sees it.
- Existing bundles can read differently: `yes`/`no`/`on`/`off` are now strings, so a concept with `type: yes` now counts, and `status: off` is an unknown status rather than `False`.
- `benchmark/` stays on PyYAML so published benchmark results stay reproducible; it is outside the "supports OKF v0.3" claim.
