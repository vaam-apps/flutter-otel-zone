# Introduction and goals

`otel_zone` gives a Flutter app one `Talker`, one OpenTelemetry SDK, and one
guarded zone that funnels every uncaught error into both. A severity floor
decides what is worth a metered radio.

## Quality goals

| Priority | Goal                                                                                                        | Where it is explained                               |
| -------- | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| 1        | No class of uncaught error is lost: all four of Flutter's channels report to one function                   | [The guarded zone](../concepts/guarded-zone.md)     |
| 2        | Telemetry never blocks the app: `start()` never throws, and instrumentation is never in the functional path | [Never blocks the app](../concepts/never-blocks.md) |
| 3        | A phone on a metered connection sends only what is worth the radio                                          | [The export floor](../concepts/export-floor.md)     |
| 4        | Nothing that must not leave the device does: `redact` scrubs logs and spans, and fails closed               | [Scrubbing with redact](../guide/redaction.md)      |

## Stakeholders

| Who                              | What they need                                                                     |
| -------------------------------- | ---------------------------------------------------------------------------------- |
| Developers of a Flutter app      | One call, `runGuarded`, and observers that drop into the slots the app already has |
| Operators who read the collector | Faults with their breadcrumbs, and the previous run's native crashes               |
| The person using the app         | An app that opens without a network, and data that stays on the phone              |
