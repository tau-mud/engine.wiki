# Interface: ITauServiceSchema

[@tau-mud/core](../wiki/@tau-mud.core).[types](../wiki/@tau-mud.core.types).ITauServiceSchema

## Hierarchy

- `ServiceSchema`

  ↳ **`ITauServiceSchema`**

## Table of contents

### Properties

- [actions](../wiki/@tau-mud.core.types.ITauServiceSchema#actions)
- [created](../wiki/@tau-mud.core.types.ITauServiceSchema#created)
- [dependencies](../wiki/@tau-mud.core.types.ITauServiceSchema#dependencies)
- [events](../wiki/@tau-mud.core.types.ITauServiceSchema#events)
- [hooks](../wiki/@tau-mud.core.types.ITauServiceSchema#hooks)
- [metadata](../wiki/@tau-mud.core.types.ITauServiceSchema#metadata)
- [methods](../wiki/@tau-mud.core.types.ITauServiceSchema#methods)
- [mixins](../wiki/@tau-mud.core.types.ITauServiceSchema#mixins)
- [name](../wiki/@tau-mud.core.types.ITauServiceSchema#name)
- [settings](../wiki/@tau-mud.core.types.ITauServiceSchema#settings)
- [started](../wiki/@tau-mud.core.types.ITauServiceSchema#started)
- [stopped](../wiki/@tau-mud.core.types.ITauServiceSchema#stopped)
- [version](../wiki/@tau-mud.core.types.ITauServiceSchema#version)

## Properties

### actions

• `Optional` **actions**: `ServiceActionsSchema`<`ServiceSettingSchema`\>

#### Inherited from

ServiceSchema.actions

#### Defined in

node_modules/moleculer/index.d.ts:731

___

### created

• `Optional` **created**: () => `void` \| () => `void`[]

#### Inherited from

ServiceSchema.created

#### Defined in

node_modules/moleculer/index.d.ts:737

___

### dependencies

• `Optional` **dependencies**: `string` \| `ServiceDependency` \| (`string` \| `ServiceDependency`)[]

#### Inherited from

ServiceSchema.dependencies

#### Defined in

node_modules/moleculer/index.d.ts:729

___

### events

• `Optional` **events**: `ServiceEvents`<`ServiceSettingSchema`\>

#### Inherited from

ServiceSchema.events

#### Defined in

node_modules/moleculer/index.d.ts:736

___

### hooks

• `Optional` **hooks**: `ServiceHooks`

#### Inherited from

ServiceSchema.hooks

#### Defined in

node_modules/moleculer/index.d.ts:734

___

### metadata

• `Optional` **metadata**: `any`

#### Inherited from

ServiceSchema.metadata

#### Defined in

node_modules/moleculer/index.d.ts:730

___

### methods

• `Optional` **methods**: `ServiceMethods`

#### Inherited from

ServiceSchema.methods

#### Defined in

node_modules/moleculer/index.d.ts:733

___

### mixins

• `Optional` **mixins**: [`TTauServiceMixins`](../wiki/@tau-mud.core.types#ttauservicemixins)

#### Overrides

ServiceSchema.mixins

#### Defined in

[packages/core/src/types/ITauServiceSchema.ts:6](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/types/ITauServiceSchema.ts#L6)

___

### name

• **name**: `string`

#### Inherited from

ServiceSchema.name

#### Defined in

node_modules/moleculer/index.d.ts:726

___

### settings

• `Optional` **settings**: `ServiceSettingSchema`

#### Inherited from

ServiceSchema.settings

#### Defined in

node_modules/moleculer/index.d.ts:728

___

### started

• `Optional` **started**: `StartedStoppedHandler` \| `StartedStoppedHandler`[]

#### Inherited from

ServiceSchema.started

#### Defined in

node_modules/moleculer/index.d.ts:738

___

### stopped

• `Optional` **stopped**: `StartedStoppedHandler` \| `StartedStoppedHandler`[]

#### Inherited from

ServiceSchema.stopped

#### Defined in

node_modules/moleculer/index.d.ts:739

___

### version

• `Optional` **version**: `string` \| `number`

#### Inherited from

ServiceSchema.version

#### Defined in

node_modules/moleculer/index.d.ts:727
