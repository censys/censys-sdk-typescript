# Kind

key_exchange: the groups were offered as the key exchange transform. hybrid_key_exchange: ML-KEM offered as an additional key exchange alongside a classical group (hybrid, RFC 9370). IKEv2 only.

## Example Usage

```typescript
import { Kind } from "@censys/platform-sdk/models/components";

let value: Kind = "";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"" | "key_exchange" | "hybrid_key_exchange" | Unrecognized<string>
```