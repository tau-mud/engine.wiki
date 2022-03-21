# Class: Context

[Services](../wiki/@tau.world.Services).[Sessions](../wiki/@tau.world.Services.Sessions).Context

## Table of contents

### Constructors

- [constructor](../wiki/@tau.world.Services.Sessions.Context#constructor)

### Properties

- [logger](../wiki/@tau.world.Services.Sessions.Context#logger)
- [session](../wiki/@tau.world.Services.Sessions.Context#session)
- [sessionID](../wiki/@tau.world.Services.Sessions.Context#sessionid)

### Methods

- [call](../wiki/@tau.world.Services.Sessions.Context#call)
- [getFromFlash](../wiki/@tau.world.Services.Sessions.Context#getfromflash)
- [getFromStore](../wiki/@tau.world.Services.Sessions.Context#getfromstore)
- [puts](../wiki/@tau.world.Services.Sessions.Context#puts)
- [render](../wiki/@tau.world.Services.Sessions.Context#render)
- [setController](../wiki/@tau.world.Services.Sessions.Context#setcontroller)
- [setInFlash](../wiki/@tau.world.Services.Sessions.Context#setinflash)
- [setInStore](../wiki/@tau.world.Services.Sessions.Context#setinstore)

## Constructors

### constructor

• **new Context**(`session`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `session` | `Service`<`ServiceSettingSchema`\> |

#### Defined in

[taumud/tau/packages/world/src/services/Sessions/Context.ts:12](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/services/Sessions/Context.ts#L12)

## Properties

### logger

• `Readonly` **logger**: `LoggerInstance`

#### Defined in

[taumud/tau/packages/world/src/services/Sessions/Context.ts:10](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/services/Sessions/Context.ts#L10)

___

### session

• `Private` `Readonly` **session**: `Service`<`ServiceSettingSchema`\>

#### Defined in

[taumud/tau/packages/world/src/services/Sessions/Context.ts:8](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/services/Sessions/Context.ts#L8)

___

### sessionID

• `Readonly` **sessionID**: `string`

#### Defined in

[taumud/tau/packages/world/src/services/Sessions/Context.ts:9](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/services/Sessions/Context.ts#L9)

## Methods

### call

▸ **call**(`endpoint`, `args`): `Promise`<`unknown`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `endpoint` | `string` |
| `args` | `GenericObject` |

#### Returns

`Promise`<`unknown`\>

#### Defined in

[taumud/tau/packages/world/src/services/Sessions/Context.ts:47](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/services/Sessions/Context.ts#L47)

___

### getFromFlash

▸ **getFromFlash**(`key`, `defaultValue?`): `Promise`<`any`\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `key` | `string` | `undefined` |
| `defaultValue` | `any` | `null` |

#### Returns

`Promise`<`any`\>

#### Defined in

[taumud/tau/packages/world/src/services/Sessions/Context.ts:30](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/services/Sessions/Context.ts#L30)

___

### getFromStore

▸ **getFromStore**(`key`, `defaultValue?`): `Promise`<`any`\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `key` | `string` | `undefined` |
| `defaultValue` | `any` | `null` |

#### Returns

`Promise`<`any`\>

#### Defined in

[taumud/tau/packages/world/src/services/Sessions/Context.ts:38](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/services/Sessions/Context.ts#L38)

___

### puts

▸ **puts**(`message`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |

#### Returns

`Promise`<`any`\>

#### Defined in

[taumud/tau/packages/world/src/services/Sessions/Context.ts:18](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/services/Sessions/Context.ts#L18)

___

### render

▸ **render**(`template`, `context?`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `template` | `string` |
| `context` | [`IRenderContext`](../wiki/@tau.world.Services.Sessions.IRenderContext) |

#### Returns

`Promise`<`any`\>

#### Defined in

[taumud/tau/packages/world/src/services/Sessions/Context.ts:22](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/services/Sessions/Context.ts#L22)

___

### setController

▸ **setController**(`controller`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `controller` | `string` |

#### Returns

`Promise`<`any`\>

#### Defined in

[taumud/tau/packages/world/src/services/Sessions/Context.ts:41](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/services/Sessions/Context.ts#L41)

___

### setInFlash

▸ **setInFlash**(`key`, `value`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |
| `value` | `string` |

#### Returns

`Promise`<`any`\>

#### Defined in

[taumud/tau/packages/world/src/services/Sessions/Context.ts:26](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/services/Sessions/Context.ts#L26)

___

### setInStore

▸ **setInStore**(`key`, `value`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |
| `value` | `string` |

#### Returns

`Promise`<`any`\>

#### Defined in

[taumud/tau/packages/world/src/services/Sessions/Context.ts:34](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/services/Sessions/Context.ts#L34)
