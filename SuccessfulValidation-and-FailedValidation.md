# SuccessfulValidation

Type: `object`

This object is returned when the validation is successful. It contains the following properties:

- `success` - `true`
- `value` - the value that was validated. The type of this value is the same as the schema that was used to validate
  it. (no matter if this is ExtendedSchema or a regular Schema)

## example

```js
const schema = new Schema({
    name: 'string',
    age: 'number',
})

const result = schema.check({
    name: 'John',
    age: 25,
})

console.log(result)
// {
//     success: true,
//     value: {
//         name: 'John',
//         age: 25
//     }
```

# FailedValidation

Type: `object`

This object is returned when the validation has failed for some reason (should it be excess keys, missing keys, or
invalid values). It contains the following properties:
'WRONG_TYPE' | 'MISSING_KEYS' | 'EXCESS_KEYS' | 'INTERNAL_ERROR'

- `success` - `false`
- `type` - `string` that describes the type of the error. It can be one of the following:
    - `WRONG_TYPE` - the value of the key is of the wrong type
    - `MISSING_KEYS` - the object is missing some keys that are required by the schema
    - `EXCESS_KEYS` - the object has some keys that are not allowed by the schema (this can be controlled by the
      `excess` rules in schemas)
    - `CALLBACK_FAILED` - is returned if callback has returned false value (e.g. email regex mismatch).
    - `INTERNAL_ERROR` - an internal error occurred during the validation process. This should not happen in normal
      circumstances and should be reported as a bug.
- `message` - `string` that provides some more details about how exactly some of your key failed during validation.

## example

```js
const schema = new Schema({
    name: 'string',
    age: 'number',
})

const result = schema.check({
    name: 'John',
    age: '25',
})

console.log(result)
// {
//     success: false,
//     type: 'WRONG_TYPE',
//     message: 'Type mismatch. Expected number, got string'
// }
```