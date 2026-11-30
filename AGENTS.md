# Bibit

Go backend template with an HTTP server, a gRPC server, a background job worker, and PostgreSQL.

## Running

Copy `.env.sample` to `.env` and fill it in. The database needs PostgreSQL 18 or later because the schema uses `uuidv7()`.

| Command | What it does |
| --- | --- |
| `./bin/dev` | Rebuilds on file changes and runs every process in `Procfile` |
| `./bin/server start` | Starts the HTTP and gRPC servers |
| `./bin/worker start` | Starts the background job worker |
| `./bin/db setup` | Runs `create`, `migrate`, then `seed` |
| `./bin/db reset` | Runs `drop`, then `setup` |
| `./bin/db create` / `drop` | Creates or drops the database in `DB_SQL_NAME` |
| `./bin/db migrate` / `rollback` | Applies pending migrations, or reverts the last one |
| `./bin/db seed` | Runs the seeder |
| `./bin/generate <kind> <name>` | Scaffolds an `entity`, `migration`, `repository`, `usecase`, or `job` |
| `./bin/test [go test args]` | Recreates the `<DB_SQL_NAME>_test` database, migrates it, and runs `go test` |
| `./bin/mockery` | Regenerates every `mock.go` under `internal/` |
| `./bin/protoc` | Compiles `proto/**/*.proto` into `pkg/pb/` |
| `./bin/nilaway [args]` | Runs the nil-safety checker on `./...` |

Before finishing a change, run `go build ./...`, `go vet ./...`, `./bin/nilaway`, and `./bin/test`.

## Generated files

- `mock.go` files come from `./bin/mockery`. Run it after adding or changing any interface under `internal/`.
- `pkg/pb/` comes from `./bin/protoc`. Run it after editing `proto/`.
- Start new code with `./bin/generate`, then fill in the generated files.

## Component shape

Every component in `internal/` has this shape:

```go
func init() {
	do.Provide(bootstrap.Injector, NewRepository)
}

type IRepository interface {
	FindById(ctx context.Context, id uuid.UUID) (*entity.Product, error)
}

type Repository struct {
	sqlDB dbSql.IDB
}

var _ IRepository = (*Repository)(nil)

func NewRepository(i do.Injector) (*Repository, error) {
	return &Repository{
		sqlDB: do.MustInvoke[*dbSql.PostgresDB](i),
	}, nil
}
```

- The constructor fetches the concrete type with `do.MustInvoke[*Concrete](i)` and stores it in an interface-typed field, so tests can pass mocks.
- `init()` runs only when a package on the import chain from `cmd/` imports the component. Wire new handlers into `internal/server/http_server.go` or `internal/server/grpc_server.go`, and new jobs into `internal/worker/worker.go`.
- A component with `Shutdown(ctx context.Context) error` is shut down on SIGINT or SIGTERM, with a 30 second limit.
- Read configuration with `config.Get()`. Configuration is not in the injector.

## Layers

A request goes from middleware to handler to usecase to repository. Handlers own transport. Usecases own business rules and import nothing HTTP-specific. Repositories own queries and contain no business rules.

### Entity

- Entities live in `internal/entity` and embed `Base`, which gives a UUIDv7 `Id`, `CreatedAt`, and `UpdatedAt`.
- The struct name maps to a plural snake_case table, and fields map to snake_case columns, so most fields need no tags.
- Put behavior that belongs to one record on the entity as a method.

### Migration

- Migrations live in `migrations/` and are embedded in the binary.
- `./bin/generate migration <name>` creates SQL. Add `go` as a third argument for a Go migration.
- Tables use `id UUID PRIMARY KEY DEFAULT uuidv7()` and `created_at` and `updated_at` columns of type `TIMESTAMPTZ NOT NULL DEFAULT now()`.

### Repository

- One package per table in `internal/repository/<table>`. Keep underscores in the package name, such as `order_item`.
- Run every query through `r.sqlDB.DB(ctx)`. It returns the transaction in `ctx` when one exists.
- Return database errors unchanged. A missing row is `sql.ErrNoRows`.
- Wrap multi-step writes in `repository.Repository.Transaction(ctx, func(ctx context.Context) error { ... })`. Every call that uses the inner `ctx` joins the transaction. A returned error rolls it back.

### Usecase

- One package per feature in `internal/usecase/<path>`. The path mirrors the route, so `internal/usecase/api/v1/app/product` serves `/api/v1/app/product*`.
- `dto.go` holds request and response structs. `usecase.go` holds `Usecase`. `http_handler.go` and `grpc_handler.go` hold the handlers.
- Methods take `ctx` and a request struct, and return a pointer to a response struct and an error.
- Validate first with `validationErr := u.validator.Struct(&req)`. Add extra field errors with `validationErr.AddError(field, err)`, then return `validationErr` when `validationErr.IsFail()`.
- Check `errors.Is(err, sql.ErrNoRows)`, and map it and other expected failures to an `*api.Error` declared in `internal/consts/error.go`.
- Read request-scoped values, such as the signed-in user, from `ctx` with the `current` package.

Request field tags:

```go
type CreateRequest struct {
	OwnerId    uuid.UUID `json:"-"`
	Name       string    `json:"name" validate:"required" field:"name" label:"Name"`
	PriceCents int64     `json:"priceCents" validate:"required|min:1" field:"priceCents" label:"Price"`
}
```

- JSON keys are camelCase.
- `field` is the key in the error response, and `label` is the name in the error message.
- Values the handler sets itself, such as IP address, user agent, or owner, use `json:"-"`.

### Errors

Usecases return plain errors. `api.HttpErrorHandler` maps them:

| Error | Status | `errors` field |
| --- | --- | --- |
| `*api.Error` | its `Status` | `{"message": "..."}` when `Errors` is a string, otherwise `Errors` |
| `api.ValidationError` | 422 | `{"params": {"field": ["message"]}}` |
| `*echo.HTTPError` | its code | `{"message": "..."}` |
| any other error | 500 | `{"message": "Something went wrong"}` |

Unknown error messages never reach the client.

### HTTP handler

- A handler binds the request, calls the usecase with `c.Request().Context()`, and writes the response. It has no business logic.
- Respond with `api.NewResponse(c).SetStatus(code).SetData(res).Send()`. Use `SetMeta` for pagination, `SendMessage(msg)` for a message, and `SendOk()` for `{"message": "ok"}`.
- Every response has the shape `{"ok", "meta", "data", "errors"}`. `ok` is true for 2xx statuses.
- Register routes in `internal/server/route.go` inside `namespace(...)` groups. Middleware added with `e.Use` inside a namespace applies only to that group.

### gRPC handler

- Define the service in `proto/<name>/service.proto` and run `./bin/protoc`.
- `GrpcHandler` embeds the generated `Unimplemented...Server` and calls the usecase.
- Register it in `registerGrpcHandlers` in `internal/server/grpc_server.go`.
- `internal/usecase/health` serves both HTTP and gRPC and is the reference.

### Middleware

- One package per middleware in `internal/middleware/<name>`, with methods of type `func(next echo.HandlerFunc) echo.HandlerFunc`.
- Pass data to later layers with a `current.SetX(ctx, v)` setter, then `c.SetRequest(c.Request().WithContext(ctx))`.
- Add a new request-scoped value as a key plus a getter and setter pair in `internal/current/current.go`.

### Job

- One package per job in `internal/job/<name>`. `Args` is the JSON payload, and `Args.Kind()` returns a unique name.
- Returning an error from `Work` retries the job.
- Register each job with a separate `addWorkers` call in `NewWorker`.
- Enqueue with `u.riverClient.Client().Insert(ctx, jobName.Args{...}, nil)`. The insert uses its own connection, so it does not join a `Transaction`.

### File storage

- `internal/storage/s3` wraps S3-compatible storage. An empty `Bucket` in the input defaults to `STORAGE_S3_BUCKET`.
- Build attachment records with `entity.NewAttachmentFromFileHeader` or `entity.NewAttachmentFromFile`, which give each object a unique name.
- Return files to clients with `dto.NewAttachmentBlueprint`, which returns `{id, fileName, url}` with a presigned URL, or `nil` for a `nil` attachment.

## Code conventions

- Write initialisms in mixed case: `Id`, `OwnerId`, `Http`, `Grpc`, `Url`, `IpAddress`. Generated code and third-party types keep their own casing.
- Spell names out: `EmailAddress`, `PriceCents`, `productRepository`.
- Alias imports that share a package name with the layer plus the path: `repositoryProduct`, `repositoryOrderItem`, `usecaseApiV1AppProduct`, `middlewareAdmin`, `jobSendReceipt`, `clientRiver`, `storageS3`, `dbSql`, `pbHealth`.
- Assign and check errors on separate lines: `err := f()`, then `if err != nil`. Reuse `err` with `=` later in the function.
- Use the `uuid` standard library package.
- Write code without comments. Keep `//go:embed`, goose annotations, and doc comments on public contracts.

## Tests

- Name tests `TestType_Method`. Give each case a `t.Run` whose name states the behavior, such as "returns sql.ErrNoRows when no product has that id".
- Separate arrange, act, and assert with one blank line each.
- Use `require` for errors and preconditions, and `assert` for values.
- Repository tests hit the real test database. Each test file has a `newRepository()` helper that returns `&Repository{sqlDB: do.MustInvoke[*dbSql.PostgresDB](bootstrap.Injector)}`. Use unique values, such as `uuid.New().String() + "@example.com"`, so tests do not collide.
- Usecase tests build `&Usecase{...}` with mocks for only the fields the case uses, and set expectations with `mock.EXPECT().Method(...).Return(...).Once()`.
- Handler tests use `httptest` with a mocked usecase and assert the status code, the JSON body with `assert.JSONEq`, and cookies.

## Commits

Use Conventional Commits with a lowercase summary: `feat: add health check`, `fix: shutdown observability`, `refactor: simplify observability`, `chore: bump deps`, `docs: update README`.

This file is the single reference for commands and layer rules. `README.md` links to it, so update only this file when a command or layer pattern changes. `CLAUDE.md` is a symlink to this file.
