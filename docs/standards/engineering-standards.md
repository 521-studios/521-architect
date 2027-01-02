# Engineering Standards

## Universal Standards

These apply across all 521 Studios repositories regardless of language or framework.

### Every Commit Has Green CI

No exceptions. CI must pass before merge. If CI is broken on main, fixing it is the top priority.

### Rigorous Review

Every change gets reviewed — by a human, an agent reviewer, or both. The goal is correctness first, then consistency, then clarity. Reviews check for:

- Correctness (does it do what it claims?)
- Security (OWASP top 10, no credential leaks, no injection vectors)
- Test coverage for new functionality
- Consistency with repo conventions (see per-repo sections below)

### Test-Driven Development

The direction of travel. Not every repo is there yet, but new work should lead with tests where practical. TDD is especially important for:

- 521-engine (DAG resolution correctness is critical)
- pfsrd2-data-api (search accuracy, template application)
- lets-roll (dice rolling, encounter logic)

### Diffability

A recurring design principle: optimize output formats for human review via `git diff`.

- **pfsrd2-web:** One HTML tag per line (xmllint + newline after `>`)
- **pfsrd2-data:** JSON keys sorted alphabetically
- **Terraform (OpenTofu):** `tofu fmt` enforced

If you're generating output that humans need to review, make it diffable.

## Per-Repo Standards

### lets-roll (Ruby/Rails + React)

| Tool | Standard |
|------|----------|
| Ruby | 3.3.10 (rbenv) |
| Rails | 7.2 |
| Node | 24.x (.nvmrc) |
| Linting | Rubocop (pre-commit hook on staged Ruby files) |
| Tests | Minitest + Capybara + Selenium |
| Frontend | React 18, Redux 5, Material-UI 4.x |
| Bundler | Shakapacker 9.x (webpack 5) |
| Issue tracking | beads (`bd` CLI) |

### pfsrd2-data-api (Go)

| Tool | Standard |
|------|----------|
| Go | 1.24 |
| Formatting | `gofmt` (CI enforced) |
| Tests | `go test ./...` |
| Dependencies | chi/v5 (router), modernc.org/sqlite (pure Go, no cgo) |
| Agent reviewers | test-coverage, openapi-spec, error-handling, complexity, sql-injection, clarity |

### pfsrd2-parser (Python)

| Tool | Standard |
|------|----------|
| Python | 3.12 |
| Formatting | black, ruff |
| Dependencies | beautifulsoup4, lxml, jsonschema |
| Error policy | Fail fast — exceptions propagate, zero errors is the only acceptable state |
| Output validation | Every JSON file validated against schema before write |

### pfsrd2-automation (Python)

| Tool | Standard |
|------|----------|
| Python | 3.12+ |
| Package manager | uv |
| Dependencies | boto3, SQLite |

### pfsrd2-display (JavaScript)

| Tool | Standard |
|------|----------|
| Node | 20+ |
| React | 18+ (peer dependency) |
| Build | Rollup 4 (CJS + ESM outputs) |
| Dev server | Vite 6 |
| Tests | Node built-in test runner (no Jest/Vitest) |
| CSS | BEM-style under `.Monster__*` |

### 521-engine (JavaScript)

| Tool | Standard |
|------|----------|
| Node | 22+ |
| Dependencies | Zero (pure JS, stdlib only) |
| Tests | Node built-in test runner |
| Methodology | TDD |

### Infrastructure as code: OpenTofu

**OpenTofu is the standard** (Devon). Use the `tofu` CLI, not `terraform`, for
fmt, validate, plan and apply, both locally and in CI
(`opentofu/setup-opentofu`, not `hashicorp/setup-terraform`). The HCL and the
`terraform/` directory names stay as they are.

### infra / infra-frontend (OpenTofu)

| Tool | Standard |
|------|----------|
| OpenTofu | `tofu` CLI |
| AWS Provider | ~> 6.0 |
| Formatting | `tofu fmt` (pre-commit hook + CI check) |
| Validation | `tofu validate` (pre-commit, no backend) |
| State | S3 + DynamoDB locking per environment |
| Auth | GitHub OIDC — no stored AWS credentials |

## Security Standards

- No secrets in code. Use AWS Secrets Manager, environment variables, or SSO.
- GitHub Actions uses OIDC federation — no stored AWS credentials.
- S3 buckets block public access by default.
- Aurora in private subnets, accessible only from ECS security group.
- ECS tasks use scoped IAM roles (least privilege).
- pfsrd2-data-api is read-only, no auth required (public game rules data).
- lets-roll uses Devise for user auth, private tokens for API access.

### No Node or npm on servers

Devon, 2026-12-31: "I don't want infrastructure in js because it's a security dumpster fire."

- **Nothing we run on a server uses Node or npm packages.** New services are Go. Node is fine for building and testing, as in Let's Roll's image, where it builds the front end and isn't in the image that runs.
- **521-engine's JavaScript is the one accepted case.** It runs inside our Go services in [goja](https://github.com/dop251/goja), an interpreter written in Go, as one file we build and check in:
  - it has no packages;
  - it can't reach the network, files, environment variables or other processes: goja has none of these, and we add none;
  - it gets JSON and gives JSON back. The only things it can call are the few functions Go hands it. Today those look up a published spell or entry, which Go does and checks, and take a warning. Adding one that does more needs 521-architect's agreement;
  - what people write is data to it, never code;
  - each call gets a new interpreter and a time limit, so nothing carries over to the next request.
- **CloudFront Functions** can only be JavaScript. Keep them tiny, with no packages.
- **No server runs Node.** The last one, the "We're busy" page on sign-in (Lambda@Edge), runs Python since 2027-01-01 (`gpvib`).

## Dependency Management

- **Renovate Bot** manages automated dependency updates across Terraform repos.
- lets-roll uses Bundler (Ruby) + Yarn (Node).
- Go repos use stdlib where possible; external deps are minimal and deliberate.
- Python repos use `uv` for package management.
