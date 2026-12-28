# Changelog

## Unreleased (fork by knutale)
Fork of [`node-red-contrib-dirigera-plus`](https://github.com/xbln/node-red-contrib-dirigera-plus)
1.0.0 by xbln.

### Why this fork
The IKEA GRILLPLATS smart plug measures power and energy, and the DIRIGERA hub
delivers these values, but the original module did not show them for the plug.
The hub exposes the plug as two separate devices that share the same
`relationId`: an `outlet` (switching) and an `electricalSensor` (readings).
This fork brings the two together.

### Added
- Reading a plug (`specific device`, no `msg.topic`) now adds the readings as
  `msg.payload.energy`: `currentActivePower`, `currentAmps`, `currentVoltage`,
  `totalEnergyConsumed`, `energyConsumedAtLastReset` and their timestamps.
- New message properties when reading a device: `msg.energyAvailable`,
  `msg.energySensorId` and `msg.availableReadings`.
- The node status shows the current power and total energy of the plug.

### Changed
- An `electricalSensor` that belongs to an outlet is no longer listed as a
  separate device in the dropdown.
- Messages arriving while Node-RED starts now wait for the login to the hub
  instead of failing.
- Reading a specific device always fetches fresh data from the hub.
- The type dropdown and device names use `deviceType` (fallback: `type`).
- Error messages for a missing config node or hub connection are more specific.

### Known issues
- Room control can fail with `getRoom cant find room name or id` for devices
  whose `deviceType` differs from their `type`, because the underlying library
  filters rooms by `type`.
- The existing test for an empty config still expects the old error message.

## 1.0.0
First release of `node-red-contrib-dirigera-plus`, forked from
`node-red-contrib-dirigera` 1.3.0 by zinen.

### Added
- New `dirigera events` node emitting live hub events over the websocket
  interface (`wss://<hub>:8443/v1`).
- One shared websocket per hub config node, reused by all event nodes.
- Automatic reconnect with exponential backoff (1 s → max 60 s).
- Optional filters: event type, specific device, device type.
- Connection status shown on the event node (connecting / connected /
  disconnected).

### Notes
- All original control functionality (device/room/scene set & get) is retained
  and unchanged.
