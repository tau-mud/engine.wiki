# Interface: ITauConfig

[@tau-mud/core](../wiki/@tau-mud.core).[types](../wiki/@tau-mud.core.types).ITauConfig

Configuration options for the Tau MUD Engine. The configuration is provided in the games `config/<process>.config.ts`
files, where `process` is the name of the process being run. This allows for separate configuration for each process.

## Hierarchy

- `BrokerOptions`

  ↳ **`ITauConfig`**

## Table of contents

### Properties

- [ContextFactory](../wiki/@tau-mud.core.types.ITauConfig#contextfactory)
- [Promise](../wiki/@tau-mud.core.types.ITauConfig#promise)
- [ServiceFactory](../wiki/@tau-mud.core.types.ITauConfig#servicefactory)
- [bulkhead](../wiki/@tau-mud.core.types.ITauConfig#bulkhead)
- [cacher](../wiki/@tau-mud.core.types.ITauConfig#cacher)
- [circuitBreaker](../wiki/@tau-mud.core.types.ITauConfig#circuitbreaker)
- [contextParamsCloning](../wiki/@tau-mud.core.types.ITauConfig#contextparamscloning)
- [created](../wiki/@tau-mud.core.types.ITauConfig#created)
- [dependencyInterval](../wiki/@tau-mud.core.types.ITauConfig#dependencyinterval)
- [dependencyTimeout](../wiki/@tau-mud.core.types.ITauConfig#dependencytimeout)
- [disableBalancer](../wiki/@tau-mud.core.types.ITauConfig#disablebalancer)
- [errorHandler](../wiki/@tau-mud.core.types.ITauConfig#errorhandler)
- [errorRegenerator](../wiki/@tau-mud.core.types.ITauConfig#errorregenerator)
- [heartbeatInterval](../wiki/@tau-mud.core.types.ITauConfig#heartbeatinterval)
- [heartbeatTimeout](../wiki/@tau-mud.core.types.ITauConfig#heartbeattimeout)
- [hotReload](../wiki/@tau-mud.core.types.ITauConfig#hotreload)
- [internalMiddlewares](../wiki/@tau-mud.core.types.ITauConfig#internalmiddlewares)
- [internalServices](../wiki/@tau-mud.core.types.ITauConfig#internalservices)
- [logLevel](../wiki/@tau-mud.core.types.ITauConfig#loglevel)
- [logger](../wiki/@tau-mud.core.types.ITauConfig#logger)
- [maxCallLevel](../wiki/@tau-mud.core.types.ITauConfig#maxcalllevel)
- [maxSafeObjectSize](../wiki/@tau-mud.core.types.ITauConfig#maxsafeobjectsize)
- [metadata](../wiki/@tau-mud.core.types.ITauConfig#metadata)
- [metrics](../wiki/@tau-mud.core.types.ITauConfig#metrics)
- [middlewares](../wiki/@tau-mud.core.types.ITauConfig#middlewares)
- [namespace](../wiki/@tau-mud.core.types.ITauConfig#namespace)
- [nodeID](../wiki/@tau-mud.core.types.ITauConfig#nodeid)
- [plugins](../wiki/@tau-mud.core.types.ITauConfig#plugins)
- [processName](../wiki/@tau-mud.core.types.ITauConfig#processname)
- [registry](../wiki/@tau-mud.core.types.ITauConfig#registry)
- [replCommands](../wiki/@tau-mud.core.types.ITauConfig#replcommands)
- [replDelimiter](../wiki/@tau-mud.core.types.ITauConfig#repldelimiter)
- [requestTimeout](../wiki/@tau-mud.core.types.ITauConfig#requesttimeout)
- [retryPolicy](../wiki/@tau-mud.core.types.ITauConfig#retrypolicy)
- [serializer](../wiki/@tau-mud.core.types.ITauConfig#serializer)
- [settings](../wiki/@tau-mud.core.types.ITauConfig#settings)
- [skipProcessEventRegistration](../wiki/@tau-mud.core.types.ITauConfig#skipprocesseventregistration)
- [started](../wiki/@tau-mud.core.types.ITauConfig#started)
- [stopped](../wiki/@tau-mud.core.types.ITauConfig#stopped)
- [tracing](../wiki/@tau-mud.core.types.ITauConfig#tracing)
- [tracking](../wiki/@tau-mud.core.types.ITauConfig#tracking)
- [transit](../wiki/@tau-mud.core.types.ITauConfig#transit)
- [transporter](../wiki/@tau-mud.core.types.ITauConfig#transporter)
- [uidGenerator](../wiki/@tau-mud.core.types.ITauConfig#uidgenerator)
- [validator](../wiki/@tau-mud.core.types.ITauConfig#validator)

## Properties

### ContextFactory

• `Optional` **ContextFactory**: typeof `Context`

#### Inherited from

BrokerOptions.ContextFactory

#### Defined in

node_modules/moleculer/index.d.ts:1030

___

### Promise

• `Optional` **Promise**: `PromiseConstructorLike`

#### Inherited from

BrokerOptions.Promise

#### Defined in

node_modules/moleculer/index.d.ts:1031

___

### ServiceFactory

• `Optional` **ServiceFactory**: typeof `Service`

#### Inherited from

BrokerOptions.ServiceFactory

#### Defined in

node_modules/moleculer/index.d.ts:1029

___

### bulkhead

• `Optional` **bulkhead**: `BulkheadOptions`

#### Inherited from

BrokerOptions.bulkhead

#### Defined in

node_modules/moleculer/index.d.ts:994

___

### cacher

• `Optional` **cacher**: ``null`` \| `string` \| `boolean` \| `GenericObject` \| `Base`

#### Inherited from

BrokerOptions.cacher

#### Defined in

node_modules/moleculer/index.d.ts:1002

___

### circuitBreaker

• `Optional` **circuitBreaker**: `BrokerCircuitBreakerOptions`

#### Inherited from

BrokerOptions.circuitBreaker

#### Defined in

node_modules/moleculer/index.d.ts:992

___

### contextParamsCloning

• `Optional` **contextParamsCloning**: `boolean`

#### Inherited from

BrokerOptions.contextParamsCloning

#### Defined in

node_modules/moleculer/index.d.ts:981

___

### created

• `Optional` **created**: (`broker`: `ServiceBroker`) => `void`

#### Type declaration

▸ (`broker`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `broker` | `ServiceBroker` |

##### Returns

`void`

#### Inherited from

BrokerOptions.created

#### Defined in

node_modules/moleculer/index.d.ts:1033

___

### dependencyInterval

• `Optional` **dependencyInterval**: `number`

#### Inherited from

BrokerOptions.dependencyInterval

#### Defined in

node_modules/moleculer/index.d.ts:1017

___

### dependencyTimeout

• `Optional` **dependencyTimeout**: `number`

#### Inherited from

BrokerOptions.dependencyTimeout

#### Defined in

node_modules/moleculer/index.d.ts:1018

___

### disableBalancer

• `Optional` **disableBalancer**: `boolean`

#### Inherited from

BrokerOptions.disableBalancer

#### Defined in

node_modules/moleculer/index.d.ts:988

___

### errorHandler

• `Optional` **errorHandler**: ``null`` \| (`err`: `Error`, `info`: `any`) => `void`

#### Inherited from

BrokerOptions.errorHandler

#### Defined in

node_modules/moleculer/index.d.ts:1000

___

### errorRegenerator

• `Optional` **errorRegenerator**: ``null`` \| `Regenerator`

#### Inherited from

BrokerOptions.errorRegenerator

#### Defined in

node_modules/moleculer/index.d.ts:1005

___

### heartbeatInterval

• `Optional` **heartbeatInterval**: `number`

#### Inherited from

BrokerOptions.heartbeatInterval

#### Defined in

node_modules/moleculer/index.d.ts:983

___

### heartbeatTimeout

• `Optional` **heartbeatTimeout**: `number`

#### Inherited from

BrokerOptions.heartbeatTimeout

#### Defined in

node_modules/moleculer/index.d.ts:984

___

### hotReload

• `Optional` **hotReload**: `boolean` \| `HotReloadOptions`

#### Inherited from

BrokerOptions.hotReload

#### Defined in

node_modules/moleculer/index.d.ts:1020

___

### internalMiddlewares

• `Optional` **internalMiddlewares**: `boolean`

#### Inherited from

BrokerOptions.internalMiddlewares

#### Defined in

node_modules/moleculer/index.d.ts:1015

___

### internalServices

• `Optional` **internalServices**: `boolean` \| { `[key: string]`: `Partial`<`ServiceSchema`\>;  }

#### Inherited from

BrokerOptions.internalServices

#### Defined in

node_modules/moleculer/index.d.ts:1010

___

### logLevel

• `Optional` **logLevel**: ``null`` \| `LogLevels` \| `LogLevelConfig`

#### Inherited from

BrokerOptions.logLevel

#### Defined in

node_modules/moleculer/index.d.ts:975

___

### logger

• `Optional` **logger**: ``null`` \| `boolean` \| `Base` \| `LoggerConfig` \| `LoggerConfig`[]

#### Inherited from

BrokerOptions.logger

#### Defined in

node_modules/moleculer/index.d.ts:974

___

### maxCallLevel

• `Optional` **maxCallLevel**: `number`

#### Inherited from

BrokerOptions.maxCallLevel

#### Defined in

node_modules/moleculer/index.d.ts:982

___

### maxSafeObjectSize

• `Optional` **maxSafeObjectSize**: `number`

#### Inherited from

BrokerOptions.maxSafeObjectSize

#### Defined in

node_modules/moleculer/index.d.ts:1043

___

### metadata

• `Optional` **metadata**: `GenericObject`

#### Inherited from

BrokerOptions.metadata

#### Defined in

node_modules/moleculer/index.d.ts:1027

___

### metrics

• `Optional` **metrics**: `boolean` \| `MetricRegistryOptions`

#### Inherited from

BrokerOptions.metrics

#### Defined in

node_modules/moleculer/index.d.ts:1007

___

### middlewares

• `Optional` **middlewares**: (`string` \| `Middleware`)[]

#### Inherited from

BrokerOptions.middlewares

#### Defined in

node_modules/moleculer/index.d.ts:1022

___

### namespace

• `Optional` **namespace**: ``null`` \| `string`

#### Inherited from

BrokerOptions.namespace

#### Defined in

node_modules/moleculer/index.d.ts:971

___

### nodeID

• `Optional` **nodeID**: ``null`` \| `string`

#### Inherited from

BrokerOptions.nodeID

#### Defined in

node_modules/moleculer/index.d.ts:972

___

### plugins

• **plugins**: typeof [`Plugin`](../wiki/@tau-mud.core.Plugin)[]

A list of plugins to load. The plugins will be loaded in the order they are provided.

#### Defined in

[packages/core/src/types/ITauConfig.ts:17](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/types/ITauConfig.ts#L17)

___

### processName

• `Optional` **processName**: `string`

The name of the process that is being run.

#### Defined in

[packages/core/src/types/ITauConfig.ts:12](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/types/ITauConfig.ts#L12)

___

### registry

• `Optional` **registry**: `BrokerRegistryOptions`

#### Inherited from

BrokerOptions.registry

#### Defined in

node_modules/moleculer/index.d.ts:990

___

### replCommands

• `Optional` **replCommands**: ``null`` \| `GenericObject`[]

#### Inherited from

BrokerOptions.replCommands

#### Defined in

node_modules/moleculer/index.d.ts:1024

___

### replDelimiter

• `Optional` **replDelimiter**: `string`

#### Inherited from

BrokerOptions.replDelimiter

#### Defined in

node_modules/moleculer/index.d.ts:1025

___

### requestTimeout

• `Optional` **requestTimeout**: `number`

#### Inherited from

BrokerOptions.requestTimeout

#### Defined in

node_modules/moleculer/index.d.ts:978

___

### retryPolicy

• `Optional` **retryPolicy**: `RetryPolicyOptions`

#### Inherited from

BrokerOptions.retryPolicy

#### Defined in

node_modules/moleculer/index.d.ts:979

___

### serializer

• `Optional` **serializer**: ``null`` \| `string` \| `GenericObject` \| `Serializer`

#### Inherited from

BrokerOptions.serializer

#### Defined in

node_modules/moleculer/index.d.ts:1003

___

### settings

• `Optional` **settings**: `Partial`<[`IMudSettings`](../wiki/@tau-mud.core.types.IMudSettings)\>

#### Defined in

[packages/core/src/types/ITauConfig.ts:19](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/types/ITauConfig.ts#L19)

___

### skipProcessEventRegistration

• `Optional` **skipProcessEventRegistration**: `boolean`

If true, process.on("beforeExit/exit/SIGINT/SIGTERM", ...) handler won't be registered!
You have to register this manually and stop broker in this case!

#### Inherited from

BrokerOptions.skipProcessEventRegistration

#### Defined in

node_modules/moleculer/index.d.ts:1041

___

### started

• `Optional` **started**: (`broker`: `ServiceBroker`) => `void`

#### Type declaration

▸ (`broker`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `broker` | `ServiceBroker` |

##### Returns

`void`

#### Inherited from

BrokerOptions.started

#### Defined in

node_modules/moleculer/index.d.ts:1034

___

### stopped

• `Optional` **stopped**: (`broker`: `ServiceBroker`) => `void`

#### Type declaration

▸ (`broker`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `broker` | `ServiceBroker` |

##### Returns

`void`

#### Inherited from

BrokerOptions.stopped

#### Defined in

node_modules/moleculer/index.d.ts:1035

___

### tracing

• `Optional` **tracing**: `boolean` \| `TracerOptions`

#### Inherited from

BrokerOptions.tracing

#### Defined in

node_modules/moleculer/index.d.ts:1008

___

### tracking

• `Optional` **tracking**: `BrokerTrackingOptions`

#### Inherited from

BrokerOptions.tracking

#### Defined in

node_modules/moleculer/index.d.ts:986

___

### transit

• `Optional` **transit**: `BrokerTransitOptions`

#### Inherited from

BrokerOptions.transit

#### Defined in

node_modules/moleculer/index.d.ts:996

___

### transporter

• `Optional` **transporter**: ``null`` \| `string` \| `GenericObject` \| `Transporter`

#### Inherited from

BrokerOptions.transporter

#### Defined in

node_modules/moleculer/index.d.ts:977

___

### uidGenerator

• `Optional` **uidGenerator**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Inherited from

BrokerOptions.uidGenerator

#### Defined in

node_modules/moleculer/index.d.ts:998

___

### validator

• `Optional` **validator**: ``null`` \| `boolean` \| `BaseValidator` \| ``"Fastest"`` \| `ValidatorOptions`

#### Inherited from

BrokerOptions.validator

#### Defined in

node_modules/moleculer/index.d.ts:1004
