<!-- Copyright (c) Microsoft Corporation. Licensed under the MIT license. -->

## Use exhaustive match and destructuring (M-EXHAUSTIVE-MATCH) { #M-EXHAUSTIVE-MATCH }

<why>guard against missed changes in evolving code</why>

When matching enums for different cases, be explicit in handling all states and
do not use catch-all wildcards unless the enum is `non_exhaustive`.

What to avoid:

```rust
enum Status {
    Ok,
    NotFound,
    InternalError,
    ServiceUnavailable,
}

// ...

match status {
    Status::Ok => Ok(true),
    Status::NotFound => Ok(false),
    // InternalError or ServiceUnavailable
    _ => Err("Dependency failure"),
}
```

When someone comes later and extends `Status` to cover other cases, all of those
will fall to the same general error branch. Instead with

```rust
match status {
    Status::Ok => Ok(true),
    Status::NotFound => Ok(false),
    Status::InernalError | Status::ServiceUnavailable => Err("Dependency failure"),
}
```

when someone changes the enum, this site will fail to compile and whoever made
the change must explicitly decide, how the new case is to be handled.

Similarly, for destructuring in cases, where all new fields should be explicitly
handled:

```rust
struct Operation {
    user_id: user::Id,
    operation_id: operation::Id,
    secret_key: Key,
}

fn validate(operation: Operation) -> Result<(), Error> {
    operation.user_id.validate()?;
    operation.operation_id.validate()
    // Do not validate operation.secret_key!
}
```

This way, when we add new fields to the struct, someone must remember to add
them to the `validate` function. Instead we can destructure the parameter and
any change to the struct will force an explicit decision to either validate or
not:

```rust
fn validate(operation: Operation) -> Result<(), Error> {
    let Operation {
        user_id,
        operation_id,
        secret_key: _,
    };
    user_id.validate()?;
    operation_id.validate()
}
```
