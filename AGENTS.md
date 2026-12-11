# Agent instructions

This repository is public and accepts external pull requests. Keep `.github/workflows/ci.yml` and its test step. Do not remove CI to save minutes.

## Checks before push or merge to `main`

There is no Makefile. Run the commands from `.github/workflows/ci.yml` locally before pushing or merging to `main`. These are the checks CI runs, and failing them locally avoids a paid CI run on a preventable failure:

```bash
go mod verify
go vet ./...
go build ./...
go test -race -count=1 ./...
```

`postgresql` and `repository` tests start Postgres with testcontainers. Docker must be running for `go test -race -count=1 ./...` to match CI.

CI does not run for changes that only touch `**/*.md` or `docs/**`. Changes to Go files, `go.mod`, `go.sum`, or workflow files still run the job above.
