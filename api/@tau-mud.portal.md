# Module: @tau-mud/portal

## Table of contents

### Namespaces

- [portals](../wiki/@tau-mud.portal.portals)

### Classes

- [PortalPlugin](../wiki/@tau-mud.portal.PortalPlugin)

### Functions

- [Portal](../wiki/@tau-mud.portal#portal)

## Functions

### Portal

▸ **Portal**(`mudSettings`): `ITauServiceSchema`

The PortalMixin is a mixin that can be used to create a portal service. A portal service is a service that provides
the ability for a client to connect to the MUD. The portal service is responsible for maintaining the connection to
the client and providing the ability for the client to send and receive data from the game world. It also is
responsible for maintaining the state of the client via the `metadata` property. The `PortalMixin` already mixes in
the Tau `ServiceMixin` so it is not necessary to mix in both. The Portal settings can be set within the game
configuration under the `portal` key. Example:

```typescript
import { config } from "@tau-mud/core";

import base from "./base.config";

export default config.Configure(
  {
    processName: "portal",
    settings: {
      portal: {
         defaultController: "motd",
      }
    },
  },
  base
);
```

#### Settings
| Setting | Type | Default | Description |
| ------- | ---- | ------- | ----------- |
| `defaultController` | string | `motd` | The name of the controller to use when a client connects. |

#### Actions
| Action | Parameters | Description |
| ------ | ---------- | ----------- |
| `write` | types.IWriteActionParams | Writes data to the client. Does not append a newline. This action must be overridden by the service that mixes the PortalMixin. |
| `writeLine` | types.IWriteActionParams | Writes data to the client and appends a newline. |
| `writeLines` | types.IWriteActionParams | Accepts a message and breaks it up by line, writing each line to the client. |
| `onData` | types.IConnectionActionParams | Called when a client sends data to the portal. This action should be called by service that mixes the PortalMixin when a client sends data. |
| `onConnect` | types.IConnectionActionParams | Called when a client connects to the portal. This action should be called by service that mixes the PortalMixin when a client connects. |
| `onDisconnect` | types.IConnectionActionParams | Called when a client disconnects from the portal. This action should be called by service that mixes the PortalMixin when a client disconnects.  |
| `onTimeout` | types.IConnectionActionParams | Called when a client times out from the portal. This action should be called by service that mixes the PortalMixin when a client timeout occurs. |
| `getMetadata` | types.IGetMetadataActionParams | Gets the metadata for the connection. The developer is responsible for implementing the method by which a connections metadata is stored and retrieved. |
| `getAllMetadata` | types.IConnectionActionParams | Gets all metadata for the connection. The developer is responsible for implementing the method by which a connections metadata is stored and retrieved. |
| `setMetadata` | types.ISetMetadataActionParams | Sets the metadata for the connection. The developer is responsible for implementing the method by which a connections metadata is stored and retrieved. |
| `deleteMetadata` | types.IDeleteMetadataActionParams | Deletes the metadata for the connection. The developer is responsible for implementing the method by which a connections metadata is stored and retrieved. |
| `setController` | types.ISetMetadataActionParams | Sets the controller for the connection. This will emit the `portal.controller.set` event. |

#### Events
| Event | Parameters | Description |
| ----- | ---------- | ----------- |
| `portal.connected` | types.IConnectionActionParams | Emitted when a client connects to the portal. |
| `portal.disconnected` | types.IConnectionActionParams | Emitted when a client disconnects from the portal. |
| `portal.timeout` | types.IConnectionActionParams | Emitted when a client times out from the portal. |
| `portal.metadata.set` | types.IGetMetadataActionParams | Emitted when a client's metadata is set. |
| `portal.metadata.deleted` | types.IDeleteMetadataActionParams | Emitted when a client's metadata is deleted. |
| `portal.controller.set` | types.ISetMetadataActionParams | Emitted when a client's controller is set. |

#### Parameters

| Name | Type |
| :------ | :------ |
| `mudSettings` | `Partial`<`IMudSettings`\> |

#### Returns

`ITauServiceSchema`

#### Defined in

packages/core/lib/types/TTauServiceConstructor.d.ts:8
