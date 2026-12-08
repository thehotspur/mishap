# Mishap

[![Package Version](https://img.shields.io/hexpm/v/mishap?style=for-the-badge&color=75618E)](https://hex.pm/packages/mishap)
[![Hex Docs](https://img.shields.io/website?url=https%3A%2F%2Fmishap.hexdocs.pm%2F&style=for-the-badge&label=hex&up_message=docs&up_color=FF891F&down_message=not%20found&down_color=lightgrey)](https://mishap.hexdocs.pm/)
[![Tests](https://img.shields.io/github/actions/workflow/status/thehotspur/mishap/test.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/thehotspur/mishap/actions/workflows/test.yml)

Grouped failure records for Pooka services, kept in SQLite. Failures
from requests, Loggit and Tattle are grouped so each one is counted
rather than repeated, and nothing that could leak is stored: no bodies,
concrete URLs, messages or database values. Groups can be resolved, and
come back marked as regressions.

## Installation

```sh
pooka add mishap
```

## Usage

```pooka
module main

import mishap
import pooka/http

main() {
  let store = mishap.Store("failures.sqlite3")
  let assert Ok(Nil) = mishap.initialize(store)
  let handler = mishap.capture(store, fn(_) { "/" }, fn(_request: http.Request) {
    http.text(500, "Something broke")
  })
  let assert Ok(request) = http.get("http://127.0.0.1:8000/")
  let _ = handler(request)
  let assert Ok(groups) = mishap.groups(store, 10)
  echo groups
}
```

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).
