# Namespace: types

## Table of contents

### Type Aliases

- [TTauServiceConstructor](../wiki/types#ttauserviceconstructor)

## Type Aliases

### TTauServiceConstructor

Ƭ **TTauServiceConstructor**: (`mudSettings`: `Partial`<`IMudSettings`\>) => `ServiceSchema`

#### Type declaration

▸ (`mudSettings`): `ServiceSchema`

The TTauServiceConstructor type is a function that returns a [Moleculer ServiceSchema](https://moleculer.services/docs/0.14/services.html#Service-schema).
This is used by a custom ServiceFactory to create a service by passing in the MUD settings. This allows services to
be configured using the MUD settings.

##### Parameters

| Name | Type |
| :------ | :------ |
| `mudSettings` | `Partial`<`IMudSettings`\> |

##### Returns

`ServiceSchema`

#### Defined in

[types/TTauServiceConstructor.ts:9](https://github.com/tau-mud/engine/blob/89c38d4/packages/core/src/types/TTauServiceConstructor.ts#L9)
