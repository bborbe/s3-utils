# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/aws/aws-sdk-go-v2 to v1.51.5, github.com/aws/aws-sdk-go-v2/credentials to v1.22.6, github.com/aws/aws-sdk-go-v2/feature/s3/manager to v1.23.45, github.com/aws/aws-sdk-go-v2/service/s3 to v1.119.6, github.com/aws/smithy-go to v1.34.0, github.com/bborbe/errors to v1.7.5, github.com/bborbe/sentry to v1.11.5, github.com/bborbe/service to v1.12.6, github.com/getsentry/sentry-go to v0.50.1, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v0.2.18

- chore: update github.com/aws/aws-sdk-go-v2/credentials to v1.21.10, github.com/aws/aws-sdk-go-v2/feature/s3/manager to v1.23.37, github.com/aws/aws-sdk-go-v2/service/s3 to v1.118.0, github.com/bborbe/errors to v1.7.3, github.com/bborbe/sentry to v1.11.3, github.com/bborbe/service to v1.12.4, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v0.2.17

- chore: update Go to 1.27.5 and github.com/aws/aws-sdk-go-v2 to v1.49.1, github.com/aws/aws-sdk-go-v2/credentials to v1.21.9, github.com/aws/aws-sdk-go-v2/feature/s3/manager to v1.23.36, github.com/aws/aws-sdk-go-v2/service/s3 to v1.117.2, github.com/aws/smithy-go to v1.29.0, github.com/bborbe/errors to v1.7.2, github.com/bborbe/sentry to v1.11.2, github.com/bborbe/service to v1.12.3, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.2.16

- chore: update github.com/aws/aws-sdk-go-v2 to v1.49.0, github.com/aws/aws-sdk-go-v2/credentials to v1.21.7, github.com/aws/aws-sdk-go-v2/feature/s3/manager to v1.23.34, github.com/aws/aws-sdk-go-v2/service/s3 to v1.117.1, github.com/aws/smithy-go to v1.28.13

## v0.2.15

- chore: update github.com/aws/aws-sdk-go-v2 to v1.48.1, github.com/aws/aws-sdk-go-v2/credentials to v1.21.4, github.com/aws/aws-sdk-go-v2/feature/s3/manager to v1.23.29, github.com/aws/aws-sdk-go-v2/service/s3 to v1.116.1, github.com/aws/smithy-go to v1.28.10, github.com/bborbe/errors to v1.7.1, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2

## v0.2.14

- chore: remove 18 stale vulnerability ignores (withdrawn advisory, module absent from go.mod, or version outside the affected range)

## v0.2.13

- chore: update Go to 1.27.4 and github.com/aws/aws-sdk-go-v2 to v1.48.0, github.com/aws/aws-sdk-go-v2/credentials to v1.21.0, github.com/aws/aws-sdk-go-v2/feature/s3/manager to v1.23.24, github.com/aws/aws-sdk-go-v2/service/s3 to v1.114.10

## v0.2.12

- chore: update github.com/aws/aws-sdk-go-v2 to v1.47.8, github.com/aws/aws-sdk-go-v2/credentials to v1.20.17, github.com/aws/aws-sdk-go-v2/feature/s3/manager to v1.23.23, github.com/aws/aws-sdk-go-v2/service/s3 to v1.114.9, github.com/aws/smithy-go to v1.28.9, github.com/bborbe/errors to v1.6.6, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/service to v1.11.3, github.com/onsi/ginkgo/v2 to v2.34.0

## v0.2.11

- chore: restate the do-not-merge contract in the gate workflow

## v0.2.10

- chore: update Go to 1.27.3 and github.com/aws/aws-sdk-go-v2/feature/s3/manager to v1.23.15, github.com/aws/aws-sdk-go-v2/service/s3 to v1.114.4, github.com/aws/smithy-go to v1.28.6, github.com/bborbe/sentry to v1.10.5, github.com/bborbe/service to v1.11.1

## v0.2.9

- chore: update go module dependencies

## v0.2.8

- chore: update Go to 1.27.2 and github.com/aws/aws-sdk-go-v2 to v1.47.3, github.com/aws/aws-sdk-go-v2/credentials to v1.20.9, github.com/aws/aws-sdk-go-v2/feature/s3/manager to v1.23.14, github.com/aws/aws-sdk-go-v2/service/s3 to v1.114.3, github.com/aws/smithy-go to v1.28.5, github.com/bborbe/errors to v1.6.3, github.com/bborbe/sentry to v1.10.4, github.com/bborbe/service to v1.10.16, github.com/getsentry/sentry-go to v0.50.0, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0

## v0.2.7

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v0.2.6

- chore: update github.com/aws/aws-sdk-go-v2 to v1.46.0, github.com/aws/aws-sdk-go-v2/credentials to v1.20.3, github.com/aws/aws-sdk-go-v2/feature/s3/manager to v1.23.3, github.com/aws/aws-sdk-go-v2/service/s3 to v1.111.0, github.com/bborbe/errors to v1.6.1, github.com/bborbe/sentry to v1.10.1, github.com/bborbe/service to v1.10.13, github.com/onsi/gomega to v1.43.0

## v0.2.5

- chore: update Go to 1.27.1

## v0.2.4

- chore: update go module dependencies

## v0.2.3

- chore: update github.com/aws/aws-sdk-go-v2 to v1.45.1, github.com/aws/aws-sdk-go-v2/credentials to v1.20.2, github.com/aws/aws-sdk-go-v2/feature/s3/manager to v1.23.2, github.com/aws/aws-sdk-go-v2/service/s3 to v1.110.0

## v0.2.2

- chore: update github.com/aws/aws-sdk-go-v2 to v1.45.0, github.com/aws/aws-sdk-go-v2/credentials to v1.20.0, github.com/aws/aws-sdk-go-v2/feature/s3/manager to v1.23.0, github.com/aws/aws-sdk-go-v2/service/s3 to v1.109.0, github.com/aws/smithy-go to v1.28.1, github.com/bborbe/errors to v1.6.0, github.com/bborbe/sentry to v1.10.0, github.com/bborbe/service to v1.10.10, github.com/getsentry/sentry-go to v0.49.0

## v0.2.1

- chore: update Go to 1.27.0

## v0.2.0

- test: Add functional `cmd/copy` suite — in-memory S3 stub covering copy, skip-existing (skip/overwrite), retry, HeadObject-error surfacing, and list-failure paths (7 specs)
- fix: `cmd/copy` — `-skip-existing` now surfaces HeadObject errors (403/500) instead of treating every error as "object absent"; only definitive NotFound/NoSuchKey skips the copy
- fix: `cmd/copy` — data race on `copyErr` read (read outside mutex while goroutines write under lock); locked reader now used for loop-exit checks
- feat: Add `cmd/copy` — copy all objects between two S3 endpoints with concurrent workers, per-object retry, and optional `-skip-existing` resume (skips objects already present with matching size)

## v0.1.1

- chore: Pin golangci-lint v2.13.1 and errcheck v1.20.0 and run `gofmt -w` last in the `format` target for Go 1.27 toolchain compatibility

## v0.1.0

- feat: Add `WithRegion` functional option to `CreateS3Client`; the region is unset by default (restoring pre-v0.0.28 behavior) and Garage consumers opt in with `WithRegion("garage")`

## v0.0.28

- fix: Set S3 client region to `garage` so SigV4 credential scope passes Garage's validation (Garage rejects the previously empty region; MinIO unaffected)

## v0.0.27

- Update Go to 1.26.6 and update all dependencies (fixes GO-2026-5026, GO-2026-5942, GO-2026-5972, GO-2026-6088, GO-2026-6089, GO-2026-6090, GO-2026-6091, GO-2026-6218)

## v0.0.26

- fix: mask `SentryDSN` in the startup argument dump of all four commands (`download`, `list-buckets`, `list-objects`, `upload`). A Sentry DSN embeds a project key, and `S3SecretKey` in the same struct was already masked while the DSN was printed in full. Five sibling repos (`boltkv`, `cron`, `kafka-topic-reader`, `kafka-topic-backup`, `kafka-topic-mirror`) all mask it.

## v0.0.25

- Update Go to 1.26.5 and update all dependencies

## v0.0.24

- Bump `golang.org/x/text` to v0.39.0 (CVE-2026-56852)

## v0.0.23

- Bump go toolchain to 1.26.5
- Update AWS SDK v2 (credentials, s3 manager, s3 service)
- Update bborbe deps (errors, sentry, service, argument, collection, math, parse, run, time, validation)

## v0.0.22

- Bump bborbe/errors, sentry, service deps
- Bump bborbe/argument, math, run, time deps
- Bump getsentry/sentry-go dep

## v0.0.21

- bump aws-sdk-go-v2 (v1.41.11→v1.42.1), s3 (v1.103.1→v1.104.2), smithy-go (v1.27.0→v1.27.3)
- bump ginkgo/v2 (v2.29.0→v2.32.0), gomega (v1.41.0→v1.42.1)
- bump golang.org/x dependencies (net, sync, sys, text)

## v0.0.20

- bump Go to 1.26.4
- bump aws-sdk-go-v2 and smithy-go
- bump bborbe/service, sentry, and internal libs
- bump golang.org/x/net and x/sys for vuln fixes
- drop errcheck/gosec; improve vulncheck with ignore list

## v0.0.19

- bump go 1.26.2 → 1.26.3
- bump aws-sdk-go-v2 v1.41.4 → v1.41.7 and related S3 packages
- bump bborbe/errors v1.5.11 → v1.5.13, bborbe/sentry v1.9.16 → v1.9.17
- bump getsentry/sentry-go v0.46.1 → v0.46.2

## v0.0.18

- chore: Migrate to tools.env + Makefile @version pattern; remove tools.go and obsolete replace block. go.mod reduced from 483 to 58 lines.

## v0.0.17

- Update bborbe/* dependencies (errors, sentry, service, argument, collection, etc.)
- Update golangci-lint to v2.11.4 with revised linter config (depguard, timeout 15m)
- Update osv-scanner to v2.3.5, add new CVE ignores to .trivyignore and .osv-scanner.toml
- Update numerous transitive dependencies (otel, prometheus, charmbracelet, google, etc.)
- Improve vulncheck Makefile target to filter known-ignored vulnerabilities

## v0.0.16

- Update go version to 1.26.2
- Bump aws/smithy-go to v1.24.3
- Add vulnerability ignores for GHSA-xmrv-pmrh-hhx2 and CVE-2026-33817
- Pin anthropic-sdk-go and diskfs/go-diskfs in replace directives

## v0.0.15

- Update AWS SDK v2 dependencies (v1.41.4, credentials v1.19.12)
- Update Docker/containerd/moby dependencies
- Update OpenTelemetry to v1.40.0
- Enable parallel golangci-lint runners
- Clean up go.mod excludes and replace directives

## v0.0.14

- fix: install trivy in CI workflow to resolve missing binary error

## v0.0.13

- chore: add golangci-lint v2 with `.golangci.yml` config and modernize Makefile with `.PHONY`, `lint`, `osv-scanner`, `gosec`, `trivy` targets
- chore: update `tools.go` to add golangci-lint/v2, gosec, osv-scanner, golines, go-modtool and remove deprecated golint
- fix: upgrade `modelcontextprotocol/go-sdk` to v1.4.1 to resolve two high-severity CVEs

## v0.0.12

- chore: verified project health — all tests pass, linting succeeds, precommit exits 0

## v0.0.11

- chore: verified all tests pass, linting and precommit checks succeed

## v0.0.10

- Improve README with installation, usage, CLI command docs, and examples

## v0.0.9

- Fix DisableHTTPS detection: swap strings.HasPrefix args so HTTPS URLs correctly enable TLS

## v0.0.8

- Split s3-client-creator.go into one file per type (URL, AccessKey, SecretKey, CreateS3Client)
- Add Ginkgo tests for URL, AccessKey, SecretKey, and CreateS3Client

## v0.0.7

- Update Go from 1.25.5 to 1.26.1
- Update AWS SDK v2 to v1.41.1
- Update bborbe/* dependencies
- Update golang.org/x/* packages
- Remove tracked upload binary

## v0.0.6

- Update Go to 1.25.7
- Update AWS SDK v2 dependencies
- Update testing dependencies (ginkgo, gomega)
- Add .update-logs/ and .mcp-* to .gitignore

## v0.0.5

- Update Go to 1.25.5
- Update golang.org/x/crypto to v0.47.0
- Update dependencies

## v0.0.4

- Fix stdin seeking issue in upload command by buffering stdin data before upload

## v0.0.3

- Modify upload command to read content from stdin instead of static string

## v0.0.2

- Add typed S3 credentials (URL, AccessKey, SecretKey) with String() methods
- Change package name from `s3` to `s3utils` to avoid conflicts with AWS SDK
- Update all commands to use new typed credentials

## v0.0.1

- Initial Version
