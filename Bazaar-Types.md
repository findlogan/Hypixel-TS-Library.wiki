# Bazaar Types Documentation

## Interfaces

### BazaarDataBase

The `BazaarDataBase` interface represents the basic "base" structure of the data received from the Bazaar.

```ts
export interface BazaarDataBase {
    success: boolean;
    lastUpdated?: number;
    products?: Record<string, BazaarDataItem>;
    cause?: string;
}
```

- **Success** - Indicates a successful operation.
- **lastUpdated** - Indicates when it was last updated.
- **products** - This is where most information is stored (in the form of a map; refer to the file for specifics).
- **cause** - In the case of an error, this field contains the error message.

Other types that may be of use in relation to this:

- BazaarDataItem