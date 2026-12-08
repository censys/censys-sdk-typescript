# Result

accepted: the responder chose an offered group. refused: the responder answered but chose none. no_reply: the responder did not reply. error: the set was not resolved, because of an unusable or unexpected reply or because the packet cap or the scan deadline was reached first; for IKEv2 ML-KEM as the key exchange, also when the responder chose a classical group although ML-KEM was offered first.

## Example Usage

```typescript
import { Result } from "@censys/platform-sdk/models/components";

let value: Result = "error";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"" | "accepted" | "refused" | "no_reply" | "error" | Unrecognized<string>
```