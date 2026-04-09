# FlagBridge Go SDK

> **Early development.** The API is not stable and breaking changes may occur before v1.0.

Official Go SDK for [FlagBridge](https://github.com/flagbridge/flagbridge).

## Installation

```bash
go get github.com/flagbridge/sdk-go
```

## Quick Start

```go
package main

import (
    flagbridge "github.com/flagbridge/sdk-go"
)

func main() {
    client := flagbridge.NewClient("your-api-key")

    enabled, _ := client.BooleanValue("new-feature", false)
}
```

## Features

- Boolean, string, and number flag evaluation
- SSE real-time updates (planned)
- Context-aware evaluation
- OpenFeature compatible (planned)

## Documentation

Full docs at [flagbridge.io/docs/sdk/go](https://flagbridge.io/docs/sdk/go)

## License

Apache 2.0
