# Interface: IControllerContext<P\>

[@tau-mud/world](../wiki/@tau-mud.world).[types](../wiki/@tau-mud.world.types).IControllerContext

## Type parameters

| Name |
| :------ |
| `P` |

## Hierarchy

- `Context`<`P`\>

  ↳ **`IControllerContext`**

## Table of contents

### Properties

- [ackID](../wiki/@tau-mud.world.types.IControllerContext#ackid)
- [action](../wiki/@tau-mud.world.types.IControllerContext#action)
- [broker](../wiki/@tau-mud.world.types.IControllerContext#broker)
- [cachedResult](../wiki/@tau-mud.world.types.IControllerContext#cachedresult)
- [caller](../wiki/@tau-mud.world.types.IControllerContext#caller)
- [connection](../wiki/@tau-mud.world.types.IControllerContext#connection)
- [endpoint](../wiki/@tau-mud.world.types.IControllerContext#endpoint)
- [event](../wiki/@tau-mud.world.types.IControllerContext#event)
- [eventGroups](../wiki/@tau-mud.world.types.IControllerContext#eventgroups)
- [eventName](../wiki/@tau-mud.world.types.IControllerContext#eventname)
- [eventType](../wiki/@tau-mud.world.types.IControllerContext#eventtype)
- [id](../wiki/@tau-mud.world.types.IControllerContext#id)
- [level](../wiki/@tau-mud.world.types.IControllerContext#level)
- [locals](../wiki/@tau-mud.world.types.IControllerContext#locals)
- [meta](../wiki/@tau-mud.world.types.IControllerContext#meta)
- [needAck](../wiki/@tau-mud.world.types.IControllerContext#needack)
- [nodeID](../wiki/@tau-mud.world.types.IControllerContext#nodeid)
- [options](../wiki/@tau-mud.world.types.IControllerContext#options)
- [params](../wiki/@tau-mud.world.types.IControllerContext#params)
- [parentID](../wiki/@tau-mud.world.types.IControllerContext#parentid)
- [requestID](../wiki/@tau-mud.world.types.IControllerContext#requestid)
- [service](../wiki/@tau-mud.world.types.IControllerContext#service)
- [span](../wiki/@tau-mud.world.types.IControllerContext#span)
- [tracing](../wiki/@tau-mud.world.types.IControllerContext#tracing)

### Methods

- [broadcast](../wiki/@tau-mud.world.types.IControllerContext#broadcast)
- [call](../wiki/@tau-mud.world.types.IControllerContext#call)
- [copy](../wiki/@tau-mud.world.types.IControllerContext#copy)
- [emit](../wiki/@tau-mud.world.types.IControllerContext#emit)
- [finishSpan](../wiki/@tau-mud.world.types.IControllerContext#finishspan)
- [mcall](../wiki/@tau-mud.world.types.IControllerContext#mcall)
- [setEndpoint](../wiki/@tau-mud.world.types.IControllerContext#setendpoint)
- [setParams](../wiki/@tau-mud.world.types.IControllerContext#setparams)
- [startSpan](../wiki/@tau-mud.world.types.IControllerContext#startspan)
- [toJSON](../wiki/@tau-mud.world.types.IControllerContext#tojson)

## Properties

### ackID

• **ackID**: ``null`` \| `string`

#### Inherited from

Context.ackID

#### Defined in

node_modules/moleculer/index.d.ts:568

___

### action

• **action**: ``null`` \| `ActionSchema`

#### Inherited from

Context.action

#### Defined in

node_modules/moleculer/index.d.ts:550

___

### broker

• **broker**: `ServiceBroker`

#### Inherited from

Context.broker

#### Defined in

node_modules/moleculer/index.d.ts:548

___

### cachedResult

• **cachedResult**: `boolean`

#### Inherited from

Context.cachedResult

#### Defined in

node_modules/moleculer/index.d.ts:579

___

### caller

• **caller**: ``null`` \| `string`

#### Inherited from

Context.caller

#### Defined in

node_modules/moleculer/index.d.ts:562

___

### connection

• `Optional` **connection**: [`IControllerConnectionData`](../wiki/@tau-mud.world.types.IControllerConnectionData)

#### Defined in

[packages/world/src/types/IControllerContext.ts:5](https://github.com/tau-mud/engine/blob/965ef34/packages/world/src/types/IControllerContext.ts#L5)

___

### endpoint

• **endpoint**: ``null`` \| `Endpoint`

#### Inherited from

Context.endpoint

#### Defined in

node_modules/moleculer/index.d.ts:549

___

### event

• **event**: ``null`` \| `EventSchema`

#### Inherited from

Context.event

#### Defined in

node_modules/moleculer/index.d.ts:551

___

### eventGroups

• **eventGroups**: ``null`` \| `string`[]

#### Inherited from

Context.eventGroups

#### Defined in

node_modules/moleculer/index.d.ts:557

___

### eventName

• **eventName**: ``null`` \| `string`

#### Inherited from

Context.eventName

#### Defined in

node_modules/moleculer/index.d.ts:555

___

### eventType

• **eventType**: ``null`` \| `string`

#### Inherited from

Context.eventType

#### Defined in

node_modules/moleculer/index.d.ts:556

___

### id

• **id**: `string`

#### Inherited from

Context.id

#### Defined in

node_modules/moleculer/index.d.ts:547

___

### level

• **level**: `number`

#### Inherited from

Context.level

#### Defined in

node_modules/moleculer/index.d.ts:572

___

### locals

• **locals**: `GenericObject`

#### Inherited from

Context.locals

#### Defined in

node_modules/moleculer/index.d.ts:570

___

### meta

• **meta**: `Object`

#### Inherited from

Context.meta

#### Defined in

node_modules/moleculer/index.d.ts:575

___

### needAck

• **needAck**: ``null`` \| `boolean`

#### Inherited from

Context.needAck

#### Defined in

node_modules/moleculer/index.d.ts:567

___

### nodeID

• **nodeID**: ``null`` \| `string`

#### Inherited from

Context.nodeID

#### Defined in

node_modules/moleculer/index.d.ts:553

___

### options

• **options**: `CallingOptions`

#### Inherited from

Context.options

#### Defined in

node_modules/moleculer/index.d.ts:559

___

### params

• **params**: `P`

#### Inherited from

Context.params

#### Defined in

node_modules/moleculer/index.d.ts:574

___

### parentID

• **parentID**: ``null`` \| `string`

#### Inherited from

Context.parentID

#### Defined in

node_modules/moleculer/index.d.ts:561

___

### requestID

• **requestID**: ``null`` \| `string`

#### Inherited from

Context.requestID

#### Defined in

node_modules/moleculer/index.d.ts:577

___

### service

• **service**: ``null`` \| `Service`<`ServiceSettingSchema`\>

#### Inherited from

Context.service

#### Defined in

node_modules/moleculer/index.d.ts:552

___

### span

• **span**: ``null`` \| `Span`

#### Inherited from

Context.span

#### Defined in

node_modules/moleculer/index.d.ts:565

___

### tracing

• **tracing**: ``null`` \| `boolean`

#### Inherited from

Context.tracing

#### Defined in

node_modules/moleculer/index.d.ts:564

## Methods

### broadcast

▸ **broadcast**<`D`\>(`eventName`, `data`, `opts`): `Promise`<`void`\>

#### Type parameters

| Name |
| :------ |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` |
| `data` | `D` |
| `opts` | `GenericObject` |

#### Returns

`Promise`<`void`\>

#### Inherited from

Context.broadcast

#### Defined in

node_modules/moleculer/index.d.ts:602

▸ **broadcast**<`D`\>(`eventName`, `data`, `groups`): `Promise`<`void`\>

#### Type parameters

| Name |
| :------ |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` |
| `data` | `D` |
| `groups` | `string`[] |

#### Returns

`Promise`<`void`\>

#### Inherited from

Context.broadcast

#### Defined in

node_modules/moleculer/index.d.ts:603

▸ **broadcast**<`D`\>(`eventName`, `data`, `groups`): `Promise`<`void`\>

#### Type parameters

| Name |
| :------ |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` |
| `data` | `D` |
| `groups` | `string` |

#### Returns

`Promise`<`void`\>

#### Inherited from

Context.broadcast

#### Defined in

node_modules/moleculer/index.d.ts:604

▸ **broadcast**<`D`\>(`eventName`, `data`): `Promise`<`void`\>

#### Type parameters

| Name |
| :------ |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` |
| `data` | `D` |

#### Returns

`Promise`<`void`\>

#### Inherited from

Context.broadcast

#### Defined in

node_modules/moleculer/index.d.ts:605

▸ **broadcast**(`eventName`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` |

#### Returns

`Promise`<`void`\>

#### Inherited from

Context.broadcast

#### Defined in

node_modules/moleculer/index.d.ts:606

___

### call

▸ **call**<`TResult`\>(`actionName`): `Promise`<`TResult`\>

#### Type parameters

| Name |
| :------ |
| `TResult` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `actionName` | `string` |

#### Returns

`Promise`<`TResult`\>

#### Inherited from

Context.call

#### Defined in

node_modules/moleculer/index.d.ts:583

▸ **call**<`TResult`, `TParams`\>(`actionName`, `params`, `opts?`): `Promise`<`TResult`\>

#### Type parameters

| Name |
| :------ |
| `TResult` |
| `TParams` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `actionName` | `string` |
| `params` | `TParams` |
| `opts?` | `CallingOptions` |

#### Returns

`Promise`<`TResult`\>

#### Inherited from

Context.call

#### Defined in

node_modules/moleculer/index.d.ts:584

___

### copy

▸ **copy**(`endpoint`): [`IControllerContext`](../wiki/@tau-mud.world.types.IControllerContext)<`P`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `endpoint` | `Endpoint` |

#### Returns

[`IControllerContext`](../wiki/@tau-mud.world.types.IControllerContext)<`P`\>

#### Inherited from

Context.copy

#### Defined in

node_modules/moleculer/index.d.ts:608

▸ **copy**(): [`IControllerContext`](../wiki/@tau-mud.world.types.IControllerContext)<`P`\>

#### Returns

[`IControllerContext`](../wiki/@tau-mud.world.types.IControllerContext)<`P`\>

#### Inherited from

Context.copy

#### Defined in

node_modules/moleculer/index.d.ts:609

___

### emit

▸ **emit**<`D`\>(`eventName`, `data`, `opts`): `Promise`<`void`\>

#### Type parameters

| Name |
| :------ |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` |
| `data` | `D` |
| `opts` | `GenericObject` |

#### Returns

`Promise`<`void`\>

#### Inherited from

Context.emit

#### Defined in

node_modules/moleculer/index.d.ts:596

▸ **emit**<`D`\>(`eventName`, `data`, `groups`): `Promise`<`void`\>

#### Type parameters

| Name |
| :------ |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` |
| `data` | `D` |
| `groups` | `string`[] |

#### Returns

`Promise`<`void`\>

#### Inherited from

Context.emit

#### Defined in

node_modules/moleculer/index.d.ts:597

▸ **emit**<`D`\>(`eventName`, `data`, `groups`): `Promise`<`void`\>

#### Type parameters

| Name |
| :------ |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` |
| `data` | `D` |
| `groups` | `string` |

#### Returns

`Promise`<`void`\>

#### Inherited from

Context.emit

#### Defined in

node_modules/moleculer/index.d.ts:598

▸ **emit**<`D`\>(`eventName`, `data`): `Promise`<`void`\>

#### Type parameters

| Name |
| :------ |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` |
| `data` | `D` |

#### Returns

`Promise`<`void`\>

#### Inherited from

Context.emit

#### Defined in

node_modules/moleculer/index.d.ts:599

▸ **emit**(`eventName`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` |

#### Returns

`Promise`<`void`\>

#### Inherited from

Context.emit

#### Defined in

node_modules/moleculer/index.d.ts:600

___

### finishSpan

▸ **finishSpan**(`span`, `time?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `span` | `Span` |
| `time?` | `number` |

#### Returns

`void`

#### Inherited from

Context.finishSpan

#### Defined in

node_modules/moleculer/index.d.ts:612

___

### mcall

▸ **mcall**<`T`\>(`def`, `opts?`): `Promise`<`Record`<`string`, `T`\>\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `def` | `Record`<`string`, `MCallDefinition`<`GenericObject`\>\> |
| `opts?` | `MCallCallingOptions` |

#### Returns

`Promise`<`Record`<`string`, `T`\>\>

#### Inherited from

Context.mcall

#### Defined in

node_modules/moleculer/index.d.ts:590

▸ **mcall**<`T`\>(`def`, `opts?`): `Promise`<`T`[]\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `def` | `MCallDefinition`<`GenericObject`\>[] |
| `opts?` | `MCallCallingOptions` |

#### Returns

`Promise`<`T`[]\>

#### Inherited from

Context.mcall

#### Defined in

node_modules/moleculer/index.d.ts:594

___

### setEndpoint

▸ **setEndpoint**(`endpoint`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `endpoint` | `Endpoint` |

#### Returns

`void`

#### Inherited from

Context.setEndpoint

#### Defined in

node_modules/moleculer/index.d.ts:581

___

### setParams

▸ **setParams**(`newParams`, `cloning?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `newParams` | `P` |
| `cloning?` | `boolean` |

#### Returns

`void`

#### Inherited from

Context.setParams

#### Defined in

node_modules/moleculer/index.d.ts:582

___

### startSpan

▸ **startSpan**(`name`, `opts?`): `Span`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `opts?` | `GenericObject` |

#### Returns

`Span`

#### Inherited from

Context.startSpan

#### Defined in

node_modules/moleculer/index.d.ts:611

___

### toJSON

▸ **toJSON**(): `GenericObject`

#### Returns

`GenericObject`

#### Inherited from

Context.toJSON

#### Defined in

node_modules/moleculer/index.d.ts:614
