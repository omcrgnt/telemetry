# telemetry — developer guide

Status: draft. Generated for org-wide developer automation; review before turning this into a PR.

## Purpose

OpenTelemetry trace export (OTLP HTTP) with resources in `res/unique`. The package is a system resource:
`telemetry/use` blank-import registers `DefaultTrace` in `res/unique` as `Replaceable`. Application code
obtains tracing through the standard OpenTelemetry API after `Inject` sets the global `TracerProvider`.

## Core types

| Entity | Role |
| --- | --- |
| `Provider` | system resource: `BuildConfig() (app.Materializer, error)`, `Deps() []any`, `Inject([]any)`, `Close(ctx)` |
| `Config` | ecfg-configured OTLP trace provider (`ecfg:"SERVICE_NAME"`, `ecfg:"HOST"`, `ecfg:"PORT"`, `ecfg:"INSECURE"`); `Build()` returns a `Provider` resource |
| `DefaultTrace()` | system default resource registered by `telemetry/use` (localhost, 4318, insecure, service "app") |
| `Insecure` | named bool with `Usage()` and `Validate()`; ecfg-compatible field for TLS skip |

## Usage

Composition root (service or tool `main`):

```go
import _ "github.com/omcrgnt/telemetry/use"
```

### Automatic pipeline

Declare a catalog field so the standard fill/LoadEnv/materialize/merge pipeline builds and
replaces the `Replaceable` default automatically — no manual `Build` call needed:

```go
type Resources struct {
    Telemetry *telemetry.Provider `ecfg:"TELEMETRY"`
}
```

The ecfg framework fills the `*Provider` field via `BuildConfig() → Config.Build()`, then
`materialize/merge` replaces the `Replaceable` entry registered by `telemetry/use`.

### Manual override

When a Configurable catalog field is not a fit, build a `Provider` from an explicit
`Config` and register it with `unique.Global().Add` (replaces the system default, as in
`TestRegistry_configOverride`):

```go
built, err := (telemetry.Config{
    ServiceName: &commonv1.Label{Value: "demo"},
    Host:        &commonv1.Host{Value: "collector"},
    Port:        &commonv1.Port{Value: 4318},
    Insecure:    telemetry.Insecure(true),
}).Build()
if err != nil {
    log.Fatal(err)
}
if err := unique.Global().Add(built); err != nil {
    log.Fatal(err)
}
```

Without a catalog field and without a manual override, `DefaultTrace` remains the active
provider (hardcoded dev defaults: localhost:4318, insecure=true, service name "app").

## Rules

1. Blank-import `telemetry/use` at the composition root (see Purpose for details).
2. Declare `Telemetry *telemetry.Provider` in your catalog with `ecfg:"TELEMETRY"` for automatic pipeline override from environment variables.
3. Rely on `sdi.Resolve` to apply `Inject` during bootstrap, before `runner.Run`; call `Inject` manually only for standalone wiring.
4. Provider implements `Close(ctx)` for `runner.Closer` compatibility; traces flush automatically on shutdown.
5. Use `DefaultTrace` for development with a local collector (localhost:4318); override with `Config.Build()` for production endpoints.
6. In containerized setups, point `HOST` at the collector service name (e.g. the compose service name) and set `PORT`/`INSECURE` accordingly.

## Integration

- Depends on `res/unique` (registration), `proto/gen/go` common/v1 types (`Label`, `Host`, `Port`), OpenTelemetry SDK (trace exporter and propagators).
- Pipeline position: `telemetry/use` registers `DefaultTrace` before Bootstrap; `sdi.Resolve` calls `Inject` (sets global `TracerProvider` and propagators); tracing is active after Resolve.
- For container networks, set `HOST` to the collector compose service name (Rule 6).
