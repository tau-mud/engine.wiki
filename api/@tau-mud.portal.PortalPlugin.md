# Class: PortalPlugin

[@tau-mud/portal](../wiki/@tau-mud.portal).PortalPlugin

The PortalPlugin is a plugin that provides a method by which players can connect to the MUD. It provides a base mixin
that can be used to create new portal types, as well as a few portal types that can be used out of the box.

## Hierarchy

- `Plugin`

  ↳ **`PortalPlugin`**

## Table of contents

### Constructors

- [constructor](../wiki/@tau-mud.portal.PortalPlugin#constructor)

### Properties

- [broker](../wiki/@tau-mud.portal.PortalPlugin#broker)
- [created](../wiki/@tau-mud.portal.PortalPlugin#created)
- [name](../wiki/@tau-mud.portal.PortalPlugin#name)
- [services](../wiki/@tau-mud.portal.PortalPlugin#services)
- [started](../wiki/@tau-mud.portal.PortalPlugin#started)
- [stopped](../wiki/@tau-mud.portal.PortalPlugin#stopped)

### Methods

- [getSetting](../wiki/@tau-mud.portal.PortalPlugin#getsetting)

## Constructors

### constructor

• **new PortalPlugin**(`broker`)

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

• `Readonly` **name**: ``"portal"``

#### Overrides

Plugin.name

#### Defined in

[packages/portal/src/PortalPlugin.ts:10](https://github.com/tau-mud/engine/blob/965ef34/packages/portal/src/PortalPlugin.ts#L10)

___

### services

• `Readonly` **services**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `portal` | { `Connections`: `ITauServiceSchema` ; `TelnetPortal`: `TPortalServiceConstructor`  } |
| `portal.Connections` | `ITauServiceSchema` |
| `portal.TelnetPortal` | `TPortalServiceConstructor` |

#### Overrides

Plugin.services

#### Defined in

[packages/portal/src/PortalPlugin.ts:11](https://github.com/tau-mud/engine/blob/965ef34/packages/portal/src/PortalPlugin.ts#L11)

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
