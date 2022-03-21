# Module: @tau/world

## Table of contents

### Namespaces

- [Controllers](../wiki/@tau.world.Controllers)
- [DataSources](../wiki/@tau.world.DataSources)
- [Services](../wiki/@tau.world.Services)

### Interfaces

- [IEntity](../wiki/@tau.world.IEntity)
- [ITemplate](../wiki/@tau.world.ITemplate)

### Type aliases

- [TTemplateContext](../wiki/@tau.world#ttemplatecontext)
- [TTemplateFunction](../wiki/@tau.world#ttemplatefunction)

### Functions

- [WorldPlugin](../wiki/@tau.world#worldplugin)

## Type aliases

### TTemplateContext

Ƭ **TTemplateContext**: `any`

The Template Context is any arguments passed to the template for its use.

#### Defined in

[taumud/tau/packages/world/src/Template.ts:4](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/Template.ts#L4)

___

### TTemplateFunction

Ƭ **TTemplateFunction**: (`context`: [`TTemplateContext`](../wiki/@tau.world#ttemplatecontext)) => `JSX.Element`

#### Type declaration

▸ (`context`): `JSX.Element`

 A function that returns a `ink` based React element.

##### Parameters

| Name | Type |
| :------ | :------ |
| `context` | [`TTemplateContext`](../wiki/@tau.world#ttemplatecontext) |

##### Returns

`JSX.Element`

#### Defined in

[taumud/tau/packages/world/src/Template.ts:9](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/Template.ts#L9)

## Functions

### WorldPlugin

▸ **WorldPlugin**(`_config`): `IPlugin`

The World plugin is one of the two primary plugins that make up a Tau based game. It handles all interactions between
the player and the game world. This plugin should be loaded after `@tau/core` and before any other plugins
excepting `@tau/portal`.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_config` | `IWorldConfiguration` |

#### Returns

`IPlugin`

#### Defined in

[taumud/tau/packages/world/src/WorldPlugin.ts:20](https://github.com/tau-mud/tau/blob/0a6de30/packages/world/src/WorldPlugin.ts#L20)
