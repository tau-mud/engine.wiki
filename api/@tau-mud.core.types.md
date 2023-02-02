# Namespace: types

[@tau-mud/core](../wiki/@tau-mud.core).types

## Table of contents

### Interfaces

- [IMudSettings](../wiki/@tau-mud.core.types.IMudSettings)
- [ITauConfig](../wiki/@tau-mud.core.types.ITauConfig)
- [ITauServiceSchema](../wiki/@tau-mud.core.types.ITauServiceSchema)

### Type Aliases

- [TTauPluginProcessServiceList](../wiki/@tau-mud.core.types#ttaupluginprocessservicelist)
- [TTauPluginServiceList](../wiki/@tau-mud.core.types#ttaupluginservicelist)
- [TTauServiceConstructor](../wiki/@tau-mud.core.types#ttauserviceconstructor)
- [TTauServiceMixins](../wiki/@tau-mud.core.types#ttauservicemixins)

## Type Aliases

### TTauPluginProcessServiceList

Ƭ **TTauPluginProcessServiceList**: `Record`<`string`, [`TTauPluginServiceList`](../wiki/@tau-mud.core.types#ttaupluginservicelist)\>

#### Defined in

[packages/core/src/types/TTauPluginProcessServiceList.ts:3](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/types/TTauPluginProcessServiceList.ts#L3)

___

### TTauPluginServiceList

Ƭ **TTauPluginServiceList**: `Record`<`string`, [`ITauServiceSchema`](../wiki/@tau-mud.core.types.ITauServiceSchema) \| [`TTauServiceConstructor`](../wiki/@tau-mud.core.types#ttauserviceconstructor)\>

#### Defined in

[packages/core/src/types/TTauPluginServiceList.ts:4](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/types/TTauPluginServiceList.ts#L4)

___

### TTauServiceConstructor

Ƭ **TTauServiceConstructor**<`S`, `M`\>: (`mudSettings`: `Partial`<`M`\>) => `S`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | [`ITauServiceSchema`](../wiki/@tau-mud.core.types.ITauServiceSchema) |
| `M` | [`IMudSettings`](../wiki/@tau-mud.core.types.IMudSettings) |

#### Type declaration

▸ (`mudSettings`): `S`

The TTauServiceConstructor type is a function that returns a [Moleculer ServiceSchema](https://moleculer.services/docs/0.14/services.html#Service-schema).
This is used by a custom ServiceFactory to create a service by passing in the MUD settings. This allows services to
be configured using the MUD settings.

##### Parameters

| Name | Type |
| :------ | :------ |
| `mudSettings` | `Partial`<`M`\> |

##### Returns

`S`

#### Defined in

[packages/core/src/types/TTauServiceConstructor.ts:9](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/types/TTauServiceConstructor.ts#L9)

___

### TTauServiceMixins

Ƭ **TTauServiceMixins**: (`Partial`<[`ITauServiceSchema`](../wiki/@tau-mud.core.types.ITauServiceSchema)\> \| [`TTauServiceConstructor`](../wiki/@tau-mud.core.types#ttauserviceconstructor))[]

#### Defined in

[packages/core/src/types/TTauServiceMixins.ts:5](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/types/TTauServiceMixins.ts#L5)
