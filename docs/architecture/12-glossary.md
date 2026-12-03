# Glossary

| Term         | Meaning                                                                                         |
| ------------ | ----------------------------------------------------------------------------------------------- |
| Breadcrumbs  | The withheld records attached to a fault when it is exported                                    |
| Export floor | The severity a record has to reach before it leaves the device                                  |
| Guard        | `safely()` and the lazy observers: instrumentation cannot throw                                 |
| Sink         | The one `Talker` that everything in the app writes to                                           |
| Spool        | The on-disk copy of a batch, written before the network is tried and replayed at the next start |
| Zone         | `runGuarded`: every uncaught-error channel wired to one function                                |
