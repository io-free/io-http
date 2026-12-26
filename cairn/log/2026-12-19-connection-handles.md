---
cairn: log
change: connection-handles
landed: 2026-12-19
---

# The layer lists the handles of its connections

Driven by io-pim's change endpoints-by-delegation (io-pim cairn/changes/endpoints-by-delegation, after the-account-layer): a binding's session lists its handles (`PimSession::handles`) so that a call abandoned mid-way can have its streams closed by whoever holds the session, and an HTTP binding's session holds an `HttpLayer`. No change folder here: the change is recorded in io-pim.

- 9f49620: `HttpLayer::handles` gives the handles of every connection the layer holds, idle ones, those carrying a stream, those lent to an exchange and those left to close, in that order, asking nothing of the host. io-msgraph's `MsgraphSession` answers `PimSession::handles` with it.
- Test: `handles_lists_every_connection_held` (src/layer.rs) builds a layer holding one connection in each state and reads the four handles back.

Capabilities moved: layer gained "The layer lists the connections it holds".
