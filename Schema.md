# Overview

Schema is a class used for defining and validating object in your code.

When you use `Schema`, you will get as a result of validation.
If everything went alright, then you will get [`SuccessfulValidation`](https://github.com/CatOfJupit3r/just-enough-schemas/wiki/SuccessfulValidation-and-FailedValidation#successfulvalidation) with `value` field, which is shaped like your
schema. Else, you will get [`FailedValidation`](https://github.com/CatOfJupit3r/just-enough-schemas/wiki/SuccessfulValidation-and-FailedValidation#failedvalidation) with `type` field, describing what went wrong.

If you are using TypeScript, then you do not need to give `Schema` implied type. Schemas automatically figure out what
your objects type will be. However, you do need to check if validation result is success or failure, as they have
different shaped data.

However, `Schema` class does not support complex validation. If you need to check if array element are of some type or
you want to check nested objects, then you have to use `ExtendedSchema`.

# Methods

## constructor(schema: `Schema shape`, rules?: `Schema rules`)

### Schema shape

Type: `object`

This is a "shape" of your desired object. It should be an object where each key is a property name, and each value is a
type.

Supported types:

- `'string'`
- `'number'`
- `'boolean'`
- `'object'`
- `'array'`
- `'any'`
- `'null'`

#### example:


```ts
const schemaShape = {
    name: 'string',
    age: 'number',
    isStudent: 'boolean',
    address: 'object',
    hobbies: 'array',
    extra: 'any',
};
```

### Schema Rules

1. excess (`type: string`):
    - `'keep'` - allow excess keys AND keeps them in the result
    - `'clean'` - allow excess keys BUT removes them from the result
    - `'forbid'` - forbid excess keys, failing validation if any are present


## toJson()

Returns a user-friendly representation of schema. This way, you can provide expected data in case of bad request.

## Schema.check(input: `object`)

### input

Type: `object`
Any object you want to validate against the schema. (If it is not an object, it will fail validation)