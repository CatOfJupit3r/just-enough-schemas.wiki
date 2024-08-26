# Overview

`ExtendedSchemas` are an extension of `Schemas` (duh), which allows you to define more complex validation rules.

Need to check if a field is follows email regex? Or maybe your array has to have only numbers? Or maybe you want to
check
if your object has a nested object with specific properties? Then `ExtendedSchemas` are for you!

However, as funny as it sounds, `ExtendedSchemas` do not support `Schema`'s.
"But what if I want to check if the field is an object with specific properties?" you may ask.
Then... you need to add `ExtendedSchema` to your `ExtendedSchema`. More details in
the [addExtendedSchemaField method](#addextendedschemafield--).

# Methods

## constructor(rules?)

### Extended Schema Rules

1. excess (`type: string`):
    - `'keep'` - allow excess keys AND keeps them in the result
    - `'clean'` - allow excess keys BUT removes them from the result
    - `'forbid'` - forbid excess keys, failing validation if any are present

## toJson()

Returns a user-friendly representation of schema. This way, you can provide expected data in case of bad request.

## addField(key: string, type: SchemaFieldDefinition)

### SchemaFieldDefinition

Type: object

Structure:

- typesToCheck: Array<'string' | 'number' | 'boolean' | 'object' | 'array'>
- callback: ((value: any) => boolean) | undefined
- undefined: 'allow' | 'forbid'

_P.S._
_I do not recommend to use this method directly. Use one of the predefined methods instead._

## addExtendedSchemaField({ ... })

If you want to add nested objects to your schema, you can have to use this method.

### Parameters

1. key (`type: string`):
    - The key of the field you want to add to the schema.
2. schema (`type: ExtendedSchema`):
    - The schema you want to add as a field.
3. callback (`type: (value: any) => boolean`):
    - A function that will be called to validate the field.
4. allowUndefined (`type: boolean`):
    - If set to true, the field can be undefined.

## add{{Type}}Field(key: string, ...)

Extended Schema has a lot of predefined methods for adding fields with specific types. Including:

- `addStringField(...)`;
- `addNumberField(...)`;
- `addBooleanField(...)`;
- `addObjectField(...)`;
- `addArrayField(...)`;
- `addEmailField(...)`;
- `addRegexField(...)`;
- `addNullField(...)`;
- `addNullableField(...)`;
- `addArrayOfElementsField(...)`.

## check(input)

### input

Type: `object`
Any object you want to validate against the schema. (If it is not an object, it will fail validation)

# Recommended Usage

I recommend defining ExtendedSchemas in a separate file (similar to how you would define interfaces and types in
TypeScript repo).

This way, you save up resources and time, as you do not need to redefine your schema every time you need to validate an
object.

# Example Usage

## UserSchema.ts

```ts    
import { ExtendedSchema } from 'just-enough-schemas'

const schema = new ExtendedSchema<TestSchemaInterface>()

schema.addStringField('name')
schema.addNumberField('age')
schema.addEmailField('email')
schema.addRegexField('phone', /^(\([0-9]{3}\) |[0-9]{3}-)[0-9]{3}-[0-9]{4}$/gm)

const addressSchema = new ExtendedSchema<{ notifications: boolean; theme: string }>()
addressSchema.addBooleanField('notifications')
addressSchema.addStringField('theme')
schema.addExtendedSchemaField('address', addressSchema)

schema.addArrayField('groups', {
    callback: value => {
        return value.every((v: any) => typeof v === 'string')
    },
})


const friendsSchema = new ExtendedSchema<{ name: string; age: number }>()
friendsSchema.addStringField('name')
friendsSchema.addNumberField('age')
schema.addArrayOfElementsField('friends', friendsSchema)


export default schema
```

## index.ts

```ts
import UserSchema from './UserSchema'

const valid = UserSchema.check({
    name: 'John Doe',
    age: 42,
    email: 'mockupemail@gmail.com',
    phone: '(123) 456-7890',
    address: {
        notifications: true,
        theme: 'dark',
    },
    groups: ['Philosophy and Arts', 'Walenholde Combat System Fans'],
    friends: [
        {
            name: 'Jane Doe',
            age: 42,
        },
    ],
})

```



