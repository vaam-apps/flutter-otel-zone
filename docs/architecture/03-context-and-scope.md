# Context and scope

The package runs inside one Flutter app. It sends log records and spans to an
OTLP collector, and reads the previous run's crashes from the platform.

```mermaid
flowchart LR
  dev["App developer<br/>[Person]<br/>Wraps main in runGuarded"]
  app["Flutter app<br/>[Software system]<br/>Dart, with the Android and iOS plugin"]
  os["Android or iOS<br/>[External system]<br/>Exit records, MetricKit, crash files"]
  col["OTLP collector<br/>[External system]<br/>Receives logs and spans"]
  dev -->|Configures OtelZoneConfig| app
  app -->|Drains the previous run's crashes, Pigeon| os
  app -->|Posts logs and spans, OTLP| col
```

## What crosses each boundary

| Boundary             | What crosses it                                                             | Source                                                  |
| -------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------- |
| App to the collector | Log records past the floor, and spans, scrubbed by `redact` when one is set | [What reaches the collector](../reference/telemetry.md) |
| App to its own disk  | The offline spool: a batch is written before the network is tried           | [The offline spool](../guide/spool.md)                  |
| Dart to the platform | One generated Pigeon contract, `pigeons/native_crash.dart`                  | [Platforms](../platforms/index.md#the-pigeon-channel)   |

## Out of scope

Native crash recovery is a no-op on the web and on desktop. See
[web and desktop](../platforms/web-desktop.md).
