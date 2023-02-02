# Namespace: config

[@tau-mud/core](../wiki/@tau-mud.core).config

## Table of contents

### Functions

- [Configure](../wiki/@tau-mud.core.config#configure)

## Functions

### Configure

▸ **Configure**(`config`, `baseConfig?`): [`ITauConfig`](../wiki/@tau-mud.core.types.ITauConfig)

Configure a Tau MUD Engine process. If `baseConfig` is provided, it is merged with the config using
[defaultsDeep](https://lodash.com/docs/#defaultsDeep). The `created`, `started, and `stopped` functions of the
`baseConfig` is composed together with the functions provided to the `config` parameter. If either the `baseConfig`
or `config` parameter does not have a `created` function, an empty function is used instead.

The Tau MUD engine supports the following environment variables:
| Variable | Default Value | Description |
|----------|---------------|-------------|
| `TAU_LOG_LEVEL` | `trace` | The log level to use. |
| `TAU_TRANSPORTER` | `tcp` | The [Moleculer transporter](https://moleculer.services/docs/0.14/networking.html) to use. |
| `TAU_ENV` | `development` | The environment to run in. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `config` | `Partial`<[`ITauConfig`](../wiki/@tau-mud.core.types.ITauConfig)\> | The configuration to use. See [BrokerOptions](https://moleculer.services/docs/0.14/broker.html#BrokerOptions) for more information. |
| `baseConfig` | `Partial`<[`ITauConfig`](../wiki/@tau-mud.core.types.ITauConfig)\> | The base configuration to use. See [BrokerOptions](https://moleculer.services/docs/0.14/broker.html#BrokerOptions) for more information. |

#### Returns

[`ITauConfig`](../wiki/@tau-mud.core.types.ITauConfig)

#### Defined in

[packages/core/src/config/Configure.ts:33](https://github.com/tau-mud/engine/blob/965ef34/packages/core/src/config/Configure.ts#L33)
