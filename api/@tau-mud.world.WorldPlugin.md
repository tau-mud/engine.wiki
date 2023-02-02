# Class: WorldPlugin

[@tau-mud/world](../wiki/@tau-mud.world).WorldPlugin

## Hierarchy

- `Plugin`

  ↳ **`WorldPlugin`**

## Table of contents

### Constructors

- [constructor](../wiki/@tau-mud.world.WorldPlugin#constructor)

### Properties

- [broker](../wiki/@tau-mud.world.WorldPlugin#broker)
- [created](../wiki/@tau-mud.world.WorldPlugin#created)
- [name](../wiki/@tau-mud.world.WorldPlugin#name)
- [services](../wiki/@tau-mud.world.WorldPlugin#services)
- [started](../wiki/@tau-mud.world.WorldPlugin#started)
- [stopped](../wiki/@tau-mud.world.WorldPlugin#stopped)

### Methods

- [getSetting](../wiki/@tau-mud.world.WorldPlugin#getsetting)

## Constructors

### constructor

• **new WorldPlugin**(`broker`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `broker` | `ServiceBroker` |

#### Inherited from

Plugin.constructor

#### Defined in

packages/core/lib/Plugin.d.ts:14

## Properties

### broker

• `Readonly` **broker**: `ServiceBroker`

The Moleculer Service Broker.

#### Inherited from

Plugin.broker

#### Defined in

packages/core/lib/Plugin.d.ts:13

___

### created

• `Optional` **created**: () => `void`

#### Type declaration

▸ (): `void`

The created callback is called when the broker is created. It is called before the broker starts.

##### Returns

`void`

#### Inherited from

Plugin.created

#### Defined in

packages/core/lib/Plugin.d.ts:37

___

### name

• `Readonly` **name**: `string`

#### Inherited from

Plugin.name

#### Defined in

packages/core/lib/Plugin.d.ts:9

___

### services

• `Readonly` **services**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `world` | { `LoginController`: { `actions`: { `receive`: (`this`: `Service`<`ServiceSettingSchema`\>, `ctx`: [`IControllerContext`](../wiki/@tau-mud.world.types.IControllerContext)<[`IControllerActionParams`](../wiki/@tau-mud.world.types.IControllerActionParams)\>) => `void` ; `start`: (`this`: `Service`<`ServiceSettingSchema`\>, `ctx`: [`IControllerContext`](../wiki/@tau-mud.world.types.IControllerContext)<[`IControllerActionParams`](../wiki/@tau-mud.world.types.IControllerActionParams)\>) => `void`  } ; `mixins`: `ITauServiceSchema`[] ; `name`: `string` = "controllers.login"; `templates`: { `loginPrompt`: () => `Element`  }  } ; `MOTDController`: `ITauServiceSchema`  } |
| `world.LoginController` | { `actions`: { `receive`: (`this`: `Service`<`ServiceSettingSchema`\>, `ctx`: [`IControllerContext`](../wiki/@tau-mud.world.types.IControllerContext)<[`IControllerActionParams`](../wiki/@tau-mud.world.types.IControllerActionParams)\>) => `void` ; `start`: (`this`: `Service`<`ServiceSettingSchema`\>, `ctx`: [`IControllerContext`](../wiki/@tau-mud.world.types.IControllerContext)<[`IControllerActionParams`](../wiki/@tau-mud.world.types.IControllerActionParams)\>) => `void`  } ; `mixins`: `ITauServiceSchema`[] ; `name`: `string` = "controllers.login"; `templates`: { `loginPrompt`: () => `Element`  }  } |
| `world.LoginController.actions` | { `receive`: (`this`: `Service`<`ServiceSettingSchema`\>, `ctx`: [`IControllerContext`](../wiki/@tau-mud.world.types.IControllerContext)<[`IControllerActionParams`](../wiki/@tau-mud.world.types.IControllerActionParams)\>) => `void` ; `start`: (`this`: `Service`<`ServiceSettingSchema`\>, `ctx`: [`IControllerContext`](../wiki/@tau-mud.world.types.IControllerContext)<[`IControllerActionParams`](../wiki/@tau-mud.world.types.IControllerActionParams)\>) => `void`  } |
| `world.LoginController.actions.receive` | [object Object] |
| `world.LoginController.actions.start` | [object Object] |
| `world.LoginController.mixins` | `ITauServiceSchema`[] |
| `world.LoginController.name` | `string` |
| `world.LoginController.templates` | { `loginPrompt`: () => `Element`  } |
| `world.LoginController.templates.loginPrompt` | [object Object] |
| `world.MOTDController` | `ITauServiceSchema` |

#### Overrides

Plugin.services

#### Defined in

[packages/world/src/WorldPlugin.ts:5](https://github.com/tau-mud/engine/blob/965ef34/packages/world/src/WorldPlugin.ts#L5)

___

### started

• `Optional` **started**: () => `void`

#### Type declaration

▸ (): `void`

The started callback is called when the broker is started. It is called after the broker has started.

##### Returns

`void`

#### Inherited from

Plugin.started

#### Defined in

packages/core/lib/Plugin.d.ts:41

___

### stopped

• `Optional` **stopped**: () => `void`

#### Type declaration

▸ (): `void`

The stopped callback is called when the broker is stopped. It is called after the broker has stopped.

##### Returns

`void`

#### Inherited from

Plugin.stopped

#### Defined in

packages/core/lib/Plugin.d.ts:45

## Methods

### getSetting

▸ **getSetting**(`key`, `defaultValue?`): `any`

getSetting is a helper function to get a setting from the MUD's settings.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `key` | `string` | The dot separated key to the setting. |
| `defaultValue?` | `any` | The default value to return if the setting is not found. |

#### Returns

`any`

#### Inherited from

Plugin.getSetting

#### Defined in

packages/core/lib/Plugin.d.ts:52
