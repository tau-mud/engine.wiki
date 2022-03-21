# Module: @tau/core

## Table of contents

### Interfaces

- [IConfiguration](../wiki/@tau.core.IConfiguration)
- [IPlugin](../wiki/@tau.core.IPlugin)
- [IServiceMap](../wiki/@tau.core.IServiceMap)

### Type aliases

- [TPlugin](../wiki/@tau.core#tplugin)

### Functions

- [Configure](../wiki/@tau.core#configure)
- [CorePlugin](../wiki/@tau.core#coreplugin)

## Type aliases

### TPlugin

Ƭ **TPlugin**: (`configuration`: [`IConfiguration`](../wiki/@tau.core.IConfiguration)) => [`IPlugin`](../wiki/@tau.core.IPlugin)

#### Type declaration

▸ (`configuration`): [`IPlugin`](../wiki/@tau.core.IPlugin)

##### Parameters

| Name | Type |
| :------ | :------ |
| `configuration` | [`IConfiguration`](../wiki/@tau.core.IConfiguration) |

##### Returns

[`IPlugin`](../wiki/@tau.core.IPlugin)

#### Defined in

[taumud/tau/packages/core/src/Plugin.ts:4](https://github.com/tau-mud/tau/blob/0a6de30/packages/core/src/Plugin.ts#L4)

## Functions

### Configure

▸ **Configure**(`processName`, `config`): `ITauBrokerOptions`

#### Parameters

| Name | Type |
| :------ | :------ |
| `processName` | `string` |
| `config` | [`IConfiguration`](../wiki/@tau.core.IConfiguration) |

#### Returns

`ITauBrokerOptions`

#### Defined in

[taumud/tau/packages/core/src/Configure.ts:29](https://github.com/tau-mud/tau/blob/0a6de30/packages/core/src/Configure.ts#L29)

___

### CorePlugin

▸ **CorePlugin**(`_config`): [`IPlugin`](../wiki/@tau.core.IPlugin)

#### Parameters

| Name | Type |
| :------ | :------ |
| `_config` | [`IConfiguration`](../wiki/@tau.core.IConfiguration) |

#### Returns

[`IPlugin`](../wiki/@tau.core.IPlugin)

#### Defined in

[taumud/tau/packages/core/src/CorePlugin.ts:5](https://github.com/tau-mud/tau/blob/0a6de30/packages/core/src/CorePlugin.ts#L5)
