# openemr-test — source mirror for QA tooling

A **sanitised, read-only snapshot** of the OpenEMR 7.0.2 application source from
the local test instance. It exists so the QA platform's code consultant agent can
answer questions about how the application is wired — "what populates this
dropdown", "what does this form post", "how is this control bound" — by searching
real source instead of guessing.

This is **not** a deployable OpenEMR installation and is not a fork intended for
upstream contribution. For the real project see https://github.com/openemr/openemr.

## What was removed, and why

| Removed | Reason |
| --- | --- |
| `sites/*/sqlconf.php` | Contains live database credentials |
| `sites/*/documents/` | Instance data |
| Private keys / certificates | Upstream test fixtures; excluded so secret scanners stay quiet |
| `vendor/`, `node_modules/` | Dependencies — answers about UI wiring come from application code |
| `public/assets/` | Built binary assets, poor compression, no search value |

Nothing was added or modified. Application source is byte-identical to the
running instance, which is what makes it usable as an answer source.

## Licence

OpenEMR is GPL-3.0. See `LICENSE`; the upstream licence and headers are intact.
