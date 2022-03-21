# Class: GameController

[@tau/world](../wiki/@tau.world).[Controllers](../wiki/@tau.world.Controllers).GameController

This is the primary game controller. It take incoming input and passes it to the command
handler.

## Hierarchy

- `Controller`

  ↳ **`GameController`**

## Table of contents

### Constructors

- [constructor](../wiki/@tau.world.Controllers.GameController#constructor)

### Properties

- [name](../wiki/@tau.world.Controllers.GameController#name)

### Methods

- [handleInput](../wiki/@tau.world.Controllers.GameController#handleinput)
- [resume](../wiki/@tau.world.Controllers.GameController#resume)
- [start](../wiki/@tau.world.Controllers.GameController#start)

## Constructors

### constructor

• **new GameController**()

#### Inherited from

Controller.constructor

## Properties

### name

• **name**: ``"game"``

#### Overrides

Controller.name

#### Defined in

[taumud/tau/packages/world/src/controllers/GameController.ts:11](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/controllers/GameController.ts#L11)

## Methods

### handleInput

▸ `Private` **handleInput**(`context`, `input`): `Promise`<`unknown`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `context` | [`Context`](../wiki/@tau.world.Services.Sessions.Context) |
| `input` | `IMessageContext` |

#### Returns

`Promise`<`unknown`\>

#### Overrides

Controller.handleInput

#### Defined in

[taumud/tau/packages/world/src/controllers/GameController.ts:16](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/controllers/GameController.ts#L16)

___

### resume

▸ **resume**(`_context`): `Promise`<`any`\>

Called when the controller is resumed.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_context` | [`Context`](../wiki/@tau.world.Services.Sessions.Context) |

#### Returns

`Promise`<`any`\>

#### Inherited from

Controller.resume

#### Defined in

[taumud/tau/packages/world/src/Controller.ts:26](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/Controller.ts#L26)

___

### start

▸ **start**(`_context`): `Promise`<`any`\>

called when the controller is started.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_context` | [`Context`](../wiki/@tau.world.Services.Sessions.Context) |

#### Returns

`Promise`<`any`\>

#### Inherited from

Controller.start

#### Defined in

[taumud/tau/packages/world/src/Controller.ts:19](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/Controller.ts#L19)
