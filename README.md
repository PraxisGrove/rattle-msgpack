# rattle-msgpack

Pure-Rattle **MessagePack** binary serialization and deserialization library with canonical minimal-width integer encoding, **Timestamp extension (`ext -1`, 32/64/96-bit)**, bounded recursion depth protection, and bidirectional `rattle-json` (`JsonValue`) conversion.

## Features

- **Complete MessagePack Wire Types**: `Nil`, `Bool`, minimal-width signed/unsigned integers (`fixint`, `u8..u64`, `i8..i64`), `f32`/`f64`, UTF-8 `Str`, raw `Bin`, `Array`, `Map`, and `Ext` (`fixext 1/2/4/8/16`, `ext 8/16/32`).
- **Official Timestamp Extension (`ext -1`)**: Automatic 32-bit, 64-bit, and 96-bit nanosecond UTC `MsgPackTimestamp` encoding and decoding.
- **`rattle-json` Interoperability**: Direct `from_json_value` / `to_json_value` conversion for high-throughput `application/x-msgpack` HTTP and RPC payloads.

## License

Apache-2.0
