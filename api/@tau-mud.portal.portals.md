# Namespace: portals

[@tau-mud/portal](../wiki/@tau-mud.portal).portals

## Table of contents

### Functions

- [TelnetPortal](../wiki/@tau-mud.portal.portals#telnetportal)

## Functions

### TelnetPortal

▸ **TelnetPortal**(`mudSettings`): `IPortalServiceSchema`

The TelnetPortal is a portal that allows players to connect to the MUD via telnet. The TelnetPortal utilizes the
[moleculer-telnet](https://github.com/fugufish/moleculer-telnet) mixin to provide the telnet functionality.

#### Settings
| Key | Default | MUD Setting | Description |
| --- | ------- | ----------- | ----------- |
| `port` | `2323` | `telnet.port` | The port to listen on. |
| `host` | `127.0.0.1` | `telnet.host` | The host to listen on. |
| `ttype` | `true` | `telnet.ttype` | Whether to send the telnet terminal type. |
| `charset` | `UTF-8` | `telnet.charset` | The charset to send to the client. |

#### Parameters

| Name | Type |
| :------ | :------ |
| `mudSettings` | `Partial`<`IPortalSettings`\> |

#### Returns

`IPortalServiceSchema`

#### Defined in

packages/core/lib/types/TTauServiceConstructor.d.ts:8
