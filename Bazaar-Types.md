# Bazaar Types Documentation

This section of the wiki provides detailed documentation for the `Bazaar` data structures used within the application. These interfaces are crucial for handling the diverse data we receive from the Bazaar API.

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

- **Success** - Indicates successful operation
- **lastUpdated** - When it was last updated
- **products** - Where most information is stored (in the form of a map, refer to the file for specifics)
- **cause** - In the case of an error, this is the message