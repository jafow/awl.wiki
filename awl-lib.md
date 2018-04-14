awl lib is module with nested `client` and `server` modules.

## `awl::client`
methods on the client.

### `awl::client::connect`
establish connection to the rendezvous service

*  does a public key exchange:
Sends pk to rendezvous, and expects to get server's pk

### `awl::client::peer_req(u8: peer_ip, u8: peer_port)`
sends request to rendezvous server for connection to `peer_ip` at port `peer_port`.

## `awl::server`
methods on the server