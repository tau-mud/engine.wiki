# Namespace: controllers

[@tau-mud/world](../wiki/@tau-mud.world).controllers

## Table of contents

### Variables

- [LoginController](../wiki/@tau-mud.world.controllers#logincontroller)
- [MOTDController](../wiki/@tau-mud.world.controllers#motdcontroller)

## Variables

### LoginController

• `Const` **LoginController**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `actions` | { `receive`: (`this`: `Service`<`ServiceSettingSchema`\>, `ctx`: [`IControllerContext`](../wiki/@tau-mud.world.types.IControllerContext)<[`IControllerActionParams`](../wiki/@tau-mud.world.types.IControllerActionParams)\>) => `void` ; `start`: (`this`: `Service`<`ServiceSettingSchema`\>, `ctx`: [`IControllerContext`](../wiki/@tau-mud.world.types.IControllerContext)<[`IControllerActionParams`](../wiki/@tau-mud.world.types.IControllerActionParams)\>) => `void`  } |
| `actions.receive` | [object Object] |
| `actions.start` | [object Object] |
| `mixins` | `ITauServiceSchema`[] |
| `name` | `string` |
| `templates` | { `loginPrompt`: () => `Element`  } |
| `templates.loginPrompt` | [object Object] |

#### Defined in

[packages/world/src/controllers/LoginController.tsx:8](https://github.com/tau-mud/engine/blob/965ef34/packages/world/src/controllers/LoginController.tsx#L8)

___

### MOTDController

• `Const` **MOTDController**: `types.ITauServiceSchema`

#### Defined in

[packages/world/src/controllers/MOTDController.tsx:8](https://github.com/tau-mud/engine/blob/965ef34/packages/world/src/controllers/MOTDController.tsx#L8)
