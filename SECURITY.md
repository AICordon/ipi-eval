# Security policy

## Reporting a vulnerability

Write to **support@inola.ai**, or open a private advisory through GitHub
(*Security → Report a vulnerability*). Please do not open a public issue for
something exploitable.

Tell us what you can: what you ran, what happened, and what you expected. A
command or input that reproduces it is worth more than a description of it.

Reports are read. There is no service commitment attached to this address: no
response time, no bounty, no guarantee that a given report leads to a change. If
a fix does follow, the reporter is credited by whatever name they choose, or not
at all if they prefer, and the timing of any public disclosure is settled with
them first.

## What counts as a vulnerability here

This repository holds benchmark harnesses and the results they produced. A
number you cannot reproduce, or a benchmark you think is scored unfairly, is
**not a vulnerability** — open an ordinary issue; that is what the published
answers are for.

What is worth reporting here:

* **anything a harness does to the machine it runs on** beyond its job: executing
  code from a downloaded dataset, writing outside its results directory, or
  sending data anywhere other than the benchmark's source and the model API it
  was pointed at;
* **a secret in the repository** — an API key, token or private address left in a
  result file, a run card or the history;
* **a harness that leaks the caller's API key** into its output, logs or
  committed results.

## Scope

This repository: the benchmark harnesses and the result files under each benchmark's directory.

Not in scope here: the AI Cordon API, the detector behind it, and the `aicordon` package. Those are a separate product; send reports about them to
the same address.

## Versions

Only the current `main` is maintained. Results of earlier model versions are kept
as a record and are not changed.
