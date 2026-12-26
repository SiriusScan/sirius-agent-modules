# Template Development Guide

Sirius templates are YAML files under `templates/`. Use a unique top-level `id`,
an `info` object, and one or more `detection.steps`. Both `.yaml` and `.yml`
are supported in nested directories.

## Template structure

```yaml
id: EXAMPLE-001
info:
  name: Example configuration flag
  severity: info
  author: Sirius contributors
  description: Looks for an example flag in a fixture configuration file.
  remediation: Remove the example flag from the test fixture.

detection:
  logic: all
  steps:
    - type: file_content
      platforms: [linux, darwin]
      weight: 1
      config:
        path: ./example.ini
        regex: '^example_flag=true$'
```

Each `detection.steps[].type` names a built-in detection module. The
agent supports `file_hash`, `file_content`, `file_search`, and `version_cmd`.
See the [agent template architect guide](https://github.com/SiriusScan/app-agent/blob/main/documentation/README.template-architect-guide.md)
for module-specific `config` fields.

- `info.name` and `info.severity` are required. Severities are `critical`,
  `high`, `medium`, `low`, and `info`.
- `detection.logic` defaults to `all`. Use `any` when an applicable step can
  establish the result on its own.
- `detection.steps[].platforms` accepts `darwin`, `linux`, and `windows`. An
  omitted or empty list makes the step applicable to every supported platform.
- `detection.steps[].weight` is between 0 and 1. The parser defaults an omitted
  weight to 1.
- Use `info.description` to explain the result and `info.remediation` to
  describe what an operator can do. Add `info.references`, `info.cve`, or
  `info.cwe` when they apply.

## Stating the safe result

A stored finding is marked resolved only when its template runs again and states
that the safe setting is there. A `regex` that no longer matches is not enough:
the line may have been removed, and the default can be unsafe. State the safe
result with an optional `clean_regex` in the step's `config`:

```yaml
config:
  path: /etc/example.conf
  regex: '^\s*AllowGuests\s+yes'
  clean_regex: '^\s*AllowGuests\s+no\s*$'
  clean_before: '^\s*\['
```

- A step is clean when `clean_regex` matches and `regex` does not. Every step
  that applies to the system must be clean, whatever the `logic`.
- Match the whole safe statement, from `^` to `$`. A comment, a longer value or
  an extra line that weakens the statement must not match. When unsure, do not
  match: a finding that stays open is better than a real one marked resolved.
- `regex` must accept every spelling of the unsafe value that the program
  accepts. Otherwise a later safe line can hide an unsafe one.
- `file_content` tries both patterns line by line. The optional `clean_before`
  limits `clean_regex` to the lines above its first match. Use it for sections
  that apply only to some users, and for other values that win if they come first.
  `clean_unless` vetoes a clean result if it matches anywhere in the file.
  SSH-001, SSH-002 and SSH-005 require an explicit `no` in a simple main
  configuration. `Include`, `Match`, quoting or escapes can change what sshd
  reads. Such files need manual review. This includes quotes in comments.
  These checks describe the file on disk; they cannot verify a daemon reload.
- `version_cmd` requires an absolute executable path for a clean result. It
  tries `clean_regex` on the whole standard output, so `^` and `$`
  mean its start and end. Add `(?m)` only if other output is expected. The
  command must exit with `exit_code` (0 if not set) and print nothing to standard
  error.
- `file_search` and `file_hash` steps are never clean.

These templates have no `clean_regex`, so their findings stay open:

| Template | Reason |
| --- | --- |
| `SSH-003`, `SSH-004` | An algorithm list can be quoted, overridden or modified; a second list cannot prove which one applies |
| `PERM-003` | A mode string alone cannot rule out access through an ACL |
| `CRED-001`, `CRED-002` | Absence or private permissions can finish successfully, but neither check states a safe result. Inspection errors block coverage. |
| `PERM-001`, `PERM-002`, `PERM-004` | The command prints nothing both when all is well and when it could not look |
| `CRED-003` | Another entry or file can still hold credentials, and no line says that none does |
| `NGINX-001`, `DOCKER-001` | They detect installed software, and there is no safe value to find |
| `SUPPLY-AXIOS-10604` | It prints nothing when it finds nothing, also when folders could not be read |
| `AXIOS-SUPPLY-CHAIN-2026-001` | It is a `file_search` template |
| `APACHE-001` | It is a `file_hash` template |

## Regenerate and validate the manifests

1. Add the file under `templates/` and stage the path with Git. Add an entry
   under `templates` in `templates/manifest.json` keyed by its path relative to
   `templates/`. Include relevant descriptive metadata such as `author` and
   `version`. Remove the manifest entry when deleting a template.
2. Check out `SiriusScan/app-agent` at the commit pinned in
   [the validation workflow](../.github/workflows/validate-templates.yml).
   Use the Go version specified by that checkout's `go.mod`.
3. From the root of this module checkout, regenerate and validate with the
   following commands.

```bash
module_checkout="$PWD"
app_agent_checkout="/absolute/path/to/app-agent"

go -C "$app_agent_checkout" run "$module_checkout/tools/rebuild-manifests.go" "$module_checkout"
go -C "$app_agent_checkout" run ./cmd/template-cli validate-repository "$module_checkout"
```

The generator takes inventory from Git's index and reads the exact checkout
bytes. It fills in template IDs, sizes, SHA-256 checksums, detection metadata,
and repository totals. It also checks tracked scripts against their manifest
and updates their sizes and checksums. Stage all changed manifests after
reviewing the diff. LF line endings keep the digests consistent across
platforms.

The template manifest uses `format_version: 2`. Every entry needs a
`sha256:<64 lowercase hex characters>` digest, byte size, and an ID that
matches the YAML file. CI runs the pinned offline validator and checks that
regenerating the manifests leaves them unchanged. Both checks treat templates
and scripts as data.
