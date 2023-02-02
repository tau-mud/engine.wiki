# Class: Plugin

[@tau-mud/core](../wiki/@tau-mud.core).Plugin

This class is used to define a Plugin for the Tau MUD Engine. Plugins are the primary way to extend the engine
with new functionality. Plugins are loaded when the game starts and their `created`, `started` and `stopped` methods
are called at by the broker using at the related points within the [Moleculer broker's lifecycle](https://moleculer.services/docs/0.14/broker.html#Broker-lifecycle).

## Hierarchy

- **`Plugin`**

  ↳ [`CorePlugin`](../wiki/@tau-mud.core.CorePlugin)

## Table of contents

### Constructors

- [constructor](../wiki/@tau-mud.core.Plugin#constructor)

### Properties

- [broker](../wiki/@tau-mud.core.Plugin#broker)
- [created](../wiki/@tau-mud.core.Plugin#created)
- [name](../wiki/@tau-mud.core.Plugin#name)
- [services](../wiki/@tau-mud.core.Plugin#services)
- [started](../wiki/@tau-mud.core.Plugin#started)
- [stopped](../wiki/@tau-mud.core.Plugin#stopped)

### Methods

- [getSetting](../wiki/@tau-mud.core.Plugin#getsetting)

## Constructors

### constructor

• **new Plugin**(`broker`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `broker` | `ServiceBroker` |

#### Defined in

[packages/core/src/Plugin.ts:17](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/Plugin.ts#L17)

## Properties

### broker

• `Readonly` **broker**: `ServiceBroker`

The Moleculer Service Broker.

#### Defined in

[packages/core/src/Plugin.ts:15](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/Plugin.ts#L15)

___

### created

• `Optional` **created**: () => `void`

#### Type declaration

▸ (): `void`

The created callback is called when the broker is created. It is called before the broker starts.

##### Returns

`void`

#### Defined in

[packages/core/src/Plugin.ts:44](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/Plugin.ts#L44)

___

### name

• `Readonly` **name**: `string` = `"plugin"`

#### Defined in

[packages/core/src/Plugin.ts:11](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/Plugin.ts#L11)

___

### services

• `Readonly` **services**: [`TTauPluginProcessServiceList`](../wiki/@tau-mud.core.types#ttaupluginprocessservicelist) = `{}`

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

[packages/core/src/Plugin.ts:39](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/Plugin.ts#L39)

___

### started

• `Optional` **started**: () => `void`

#### Type declaration

▸ (): `void`

The started callback is called when the broker is started. It is called after the broker has started.

##### Returns

`void`

#### Defined in

[packages/core/src/Plugin.ts:49](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/Plugin.ts#L49)

___

### stopped

• `Optional` **stopped**: () => `void`

#### Type declaration

▸ (): `void`

The stopped callback is called when the broker is stopped. It is called after the broker has stopped.

##### Returns

`void`

#### Defined in

[packages/core/src/Plugin.ts:54](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/Plugin.ts#L54)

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

[packages/core/src/Plugin.ts:62](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/Plugin.ts#L62)
