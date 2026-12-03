# Building block view

The Dart package decides what leaves the device; the Android and iOS plugins
recover the previous run's crashes. Each row's text is the file's own doc
comment.

| Block               | Path                                                     | What it does                                                                                                       |
| ------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| The zone            | `lib/src/otel-zone.dart`                                 | One `Talker`, one OpenTelemetry SDK, and one guarded zone that funnels every uncaught error into both              |
| Root isolate errors | `lib/src/root-isolate-errors.dart`                       | Reports the errors the root isolate raises outside any zone                                                        |
| The bridge          | `lib/src/bridge.dart`                                    | Forwards `Talker` records to OpenTelemetry: only those worth the radio, only once the SDK is up, never by throwing |
| The floor           | `lib/src/export-floor.dart`                              | The severity a record has to reach before it leaves the device                                                     |
| Configuration       | `lib/src/config.dart`                                    | `OtelZoneConfig`, and the `redact` function                                                                        |
| Span redaction      | `lib/src/span-redaction.dart`                            | Hands the exporter a scrubbed copy of every span                                                                   |
| Spool               | `lib/src/spool.dart`                                     | Puts a batch on disk before the network is tried, and replays what is left at the next start                       |
| Exporter headers    | `lib/src/otlp-exporter.dart`                             | The headers the logs exporter sends                                                                                |
| Native crashes      | `lib/src/native-crash.dart`, `lib/src/crash-screen.dart` | The previous run's native deaths, and the screen it died on                                                        |
| End user            | `lib/src/end-user.dart`                                  | The `enduser.id` attribute that `setEndUser` stamps                                                                |
| Android plugin      | `android/src/main/kotlin/com/vaam/otel_zone/`            | JVM crashes, exit records, the crash store                                                                         |
| iOS plugin          | `ios/otel_zone/Sources/otel_zone/`                       | MetricKit and `NSException` crashes                                                                                |
| Pigeon contract     | `pigeons/native_crash.dart`                              | Generated into Dart, Kotlin and Swift                                                                              |

[How it fits together](../concepts/index.md) shows the path a record takes.
