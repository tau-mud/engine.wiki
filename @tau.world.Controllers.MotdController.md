# Class: MotdController

[@tau/world](../wiki/@tau.world).[Controllers](../wiki/@tau.world.Controllers).MotdController

The `MotdController` displays the game `MOTD`.

## Hierarchy

- `Controller`

  ↳ **`MotdController`**

## Table of contents

### Constructors

- [constructor](../wiki/@tau.world.Controllers.MotdController#constructor)

### Properties

- [name](../wiki/@tau.world.Controllers.MotdController#name)

### Methods

- [handleInput](../wiki/@tau.world.Controllers.MotdController#handleinput)
- [resume](../wiki/@tau.world.Controllers.MotdController#resume)
- [start](../wiki/@tau.world.Controllers.MotdController#start)

## Constructors

### constructor

• **new MotdController**()

#### Inherited from

Controller.constructor

## Properties

### name

• `Readonly` **name**: ``"motd"``

#### Overrides

Controller.name

#### Defined in

[taumud/tau/packages/world/src/controllers/MotdController.ts:8](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/controllers/MotdController.ts#L8)

## Methods

### handleInput

▸ **handleInput**(`_context`, `_messageContext`): `Promise`<`any`\>

Handles input from the player connection.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_context` | [`Context`](../wiki/@tau.world.Services.Sessions.Context) |
| `_messageContext` | `IMessageContext` |

#### Returns

`Promise`<`any`\>

#### Inherited from

Controller.handleInput

#### Defined in

[taumud/tau/packages/world/src/Controller.ts:33](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/Controller.ts#L33)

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

▸ `Private` **start**(`context`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `context` | [`Context`](../wiki/@tau.world.Services.Sessions.Context) |

#### Returns

`Promise`<`any`\>

#### Overrides

Controller.start

#### Defined in

[taumud/tau/packages/world/src/controllers/MotdController.ts:13](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/controllers/MotdController.ts#L13)
