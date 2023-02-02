# Class: Plugin

This class is used to define a Plugin for the Tau MUD Engine. Plugins are the primary way to extend the engine
with new functionality. Plugins are loaded when the game starts and their `created`, `started` and `stopped` methods
are called at by the broker using at the related points within the [Moleculer broker's lifecycle](https://moleculer.services/docs/0.14/broker.html#Broker-lifecycle).

## Hierarchy

- **`Plugin`**

  ↳ [`CorePlugin`](../wiki/CorePlugin)

## Table of contents

### Constructors

- [constructor](../wiki/Plugin#constructor)

### Properties

- [broker](../wiki/Plugin#broker)
- [created](../wiki/Plugin#created)
- [name](../wiki/Plugin#name)
- [services](../wiki/Plugin#services)
- [started](../wiki/Plugin#started)
- [stopped](../wiki/Plugin#stopped)

### Methods

- [getSetting](../wiki/Plugin#getsetting)

## Constructors

### constructor

• **new Plugin**(`broker`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `broker` | `ServiceBroker` |

#### Defined in

[Plugin.ts:17](https://github.com/tau-mud/engine/blob/89c38d4/packages/core/src/Plugin.ts#L17)

## Properties

### broker

• `Readonly` **broker**: `ServiceBroker`

The Moleculer Service Broker.

#### Defined in

[Plugin.ts:15](https://github.com/tau-mud/engine/blob/89c38d4/packages/core/src/Plugin.ts#L15)

___

### created

• `Optional` **created**: () => `void`

#### Type declaration

▸ (): `void`

The created callback is called when the broker is created. It is called before the broker starts.

##### Returns

`void`

#### Defined in

[Plugin.ts:44](https://github.com/tau-mud/engine/blob/89c38d4/packages/core/src/Plugin.ts#L44)

___

### name

• `Readonly` **name**: `string` = `"plugin"`

#### Defined in

[Plugin.ts:11](https://github.com/tau-mud/engine/blob/89c38d4/packages/core/src/Plugin.ts#L11)

___

### services

• `Readonly` **services**: `TTauPluginProcessServiceList` = `{}`

The list of services to load when the plugin is loaded. This is a key value pair list where the key is the name of
the process the service should be loaded on, and the value is an array of services to load. The key `all` is used
to denote services that should be loaded on all processes.

**`Example`**

```typescript
import { Plugin } from "@tau-mud/core";
import { MyService } from "./MyService";
import { MyOtherService } from "./MyOtherService";

export class MyPlugin extends Plugin {
  readonly services = {
      all:    [MyOtherService],
      portal: [MyService],
  }
```

#### Defined in

[Plugin.ts:39](https://github.com/tau-mud/engine/blob/89c38d4/packages/core/src/Plugin.ts#L39)

___

### started

• `Optional` **started**: () => `void`

#### Type declaration

▸ (): `void`

The started callback is called when the broker is started. It is called after the broker has started.

##### Returns

`void`

#### Defined in

[Plugin.ts:49](https://github.com/tau-mud/engine/blob/89c38d4/packages/core/src/Plugin.ts#L49)

___

### stopped

• `Optional` **stopped**: () => `void`

#### Type declaration

▸ (): `void`

The stopped callback is called when the broker is stopped. It is called after the broker has stopped.

##### Returns

`void`

#### Defined in

[Plugin.ts:54](https://github.com/tau-mud/engine/blob/89c38d4/packages/core/src/Plugin.ts#L54)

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

#### Defined in

[Plugin.ts:62](https://github.com/tau-mud/engine/blob/89c38d4/packages/core/src/Plugin.ts#L62)
