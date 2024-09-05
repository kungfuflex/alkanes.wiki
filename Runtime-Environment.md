The execution environment for an alkane has the following set of host functions, which can be imported by languages which support a WASM build target, including AssemblyScript, Rust, or C.

## Exports

### __execute(): i32

Entrypoint function invoked either by a cellpack or by an internal call. Returns 0 on success and non-zero on failure. A failure should result in all assets supplied as inputs to be returned to the calling protomessage. If the execution frame is at the top-level cellpack context, failure results in input assets being transferred to the refund_pointer of the enclosing Protostone.

## Imports

### __request_context(): i32

Returns the size in bytes of the read-only `context` object representing the current execution context. The `context` data structure is described below.

### __load_context(ptr: i32): void

Writes the read-only `context` object for the current execution context to the region of memory starting at `ptr`.

The `context` object does not have the requirements for space efficiency that we have on OP_RETURN, but is interpreted as a flat u128[] array, right zero padded, parsed in little endian.

The elements of the u128[] array representing the context, shown below before flattening to a 1-D array:

```js
[ self, caller, fuel_left, incoming_asset[] ]
```

`self` `caller` and `incoming_asset` all have the AlkaneRuneId type and are thereby represented as a u128[2]
fuel_left is parsed as a single u128 but cast in the indexer to u64, since values for fuel do not need more than 8 bytes to represent.

### __request_storage(ptr: i32): i32

Requests the value stored at the key referenced by `ptr`. Alkane storage is isolated from other alkanes and can only be exposed via their API.

The first four bytes of `ptr` should refer to a bytesize in little-endian. The encoded bytesize is used as the amount of bytes to parse starting at `ptr + 4` by the indexer to construct the complete key to query the bytesize of the associated value.

### __load_storage(ptr: i32, result: i32): void

Loads a bytearray at the key referenced by `ptr`, accepting the first 4 bytes starting at `ptr` as a little-endian u32, and parsing that amount of bytes after as the complete key to query for an associated value. The value is written to the region of memory pointed to by `result`.

### __commit(ptr: i32): void

### __call(cellpack: i32, fuel: u64): i32

### __delegatecall(cellpack: i32, fuel: u64): i32

### __staticcall(cellpack: i32, fuel: u64): i32