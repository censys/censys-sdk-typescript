# TlsGroupProbeResult

accepted: the server chose an offered group. refused: the server answered but chose none. closed: the server closed the connection without a TLS reply. error: no usable answer (connect failure, timeout, unparseable reply).

## Example Usage

```typescript
import { TlsGroupProbeResult } from "@censys/platform-sdk/models/components";

let value: TlsGroupProbeResult = "error";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"" | "accepted" | "refused" | "error" | "closed" | Unrecognized<string>
```