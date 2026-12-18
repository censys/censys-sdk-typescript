# SchemeServiceAccount

Your Censys service account client ID and secret. These are managed in your [Organization Settings](https://accounts.censys.io/settings/organization/service-accounts). See [Service Accounts](https://docs.censys.com/docs/platform-service-accounts) for details.

## Example Usage

```typescript
import { SchemeServiceAccount } from "@censys/platform-sdk/models/components";

let value: SchemeServiceAccount = {
  clientID: "<id>",
  clientSecret: "<value>",
};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `clientID`         | *string*           | :heavy_check_mark: | N/A                |
| `clientSecret`     | *string*           | :heavy_check_mark: | N/A                |
| `tokenURL`         | *string*           | :heavy_check_mark: | N/A                |