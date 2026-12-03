# otel_zone

One `Talker`, one OpenTelemetry SDK, and one guarded zone that funnels every
uncaught error in a Flutter app into both. A severity floor keeps a phone on a
metered connection from being billed for telemetry nobody reads. It is for
Flutter apps that export logs and traces over OTLP.

## Install

```yaml
dependencies:
  otel_zone:
    git:
      url: https://github.com/vaam-apps/flutter-otel-zone.git
      ref: <a commit sha>
```

Pinned to a commit, not a branch. This package is not on pub.dev.

## Use it

```dart
import 'package:flutter/material.dart';
import 'package:otel_zone/otel_zone.dart';

final OtelZone observability = OtelZone(
  OtelZoneConfig(serviceName: 'my-app', endpoint: Env.otelEndpoint),
);

Future<void> main() => observability.runGuarded(() async {
  WidgetsFlutterBinding.ensureInitialized();
  final build = await PackageInfo.fromPlatform();
  await observability.start(serviceVersion: build.version, buildId: build.buildNumber);
  runApp(const MyApp());
});
```

`example/lib/main.dart` is the whole thing in one file, and the
[getting started guide](docs/guide/getting-started.md) adds the Riverpod and
router observers.

## How it works

- [Architecture](docs/architecture/README.md): the arc42 of the package.
- [How it fits together](docs/concepts/index.md): the zone, the sink, the floor
  and the guard.
- [The export floor](docs/concepts/export-floor.md),
  [the offline spool](docs/guide/spool.md),
  [native crashes](docs/guide/native-crashes.md) and
  [scrubbing with `redact`](docs/guide/redaction.md).
- [Configuration](docs/reference/configuration.md) and
  [what reaches the collector](docs/reference/telemetry.md).

The same pages are published as a site at
[vaam-apps.github.io/flutter-otel-zone](https://vaam-apps.github.io/flutter-otel-zone/).

## Contributing · Security · License

[Building and testing](docs/development/index.md) ·
[Crash harness](docs/development/crash-harness.md) · [License](LICENSE)
