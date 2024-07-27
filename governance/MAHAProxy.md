# Solidity API

## IMAHAProxy

_Interface for {MAHAProxy}. In order to implement transparency, {MAHAProxy}
does not implement this interface directly, and its upgradeability mechanism is implemented by an internal dispatch
mechanism. The compiler is unaware that these functions are implemented by {MAHAProxy} and will not
include them in the ABI so this interface must be used to interact with it._

### upgradeToAndCall

```solidity
function upgradeToAndCall(address, bytes) external payable
```

## MAHAProxy

### ProxyDeniedAdminAccess

```solidity
error ProxyDeniedAdminAccess()
```

_The proxy caller is the current admin, and can't fallback to the proxy target._

### constructor

```solidity
constructor(address logic_, address admin_, bytes data_) public payable
```

### proxyAdmin

```solidity
function proxyAdmin() public view virtual returns (address)
```

_Returns the admin of this proxy._

### implementation

```solidity
function implementation() public view virtual returns (address)
```

_Returns the implementation address of the proxy._

### _fallback

```solidity
function _fallback() internal virtual
```

_If caller is the admin process the call internally, otherwise transparently fallback to the proxy behavior._

