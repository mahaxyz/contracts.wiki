# Solidity API

## LayerZeroCustomOFT

### blacklist

```solidity
mapping(address => bool) blacklist
```

### paused

```solidity
bool paused
```

### constructor

```solidity
constructor(string name, string symbol, address _lzEndpoint) public
```

### toggleBlacklist

```solidity
function toggleBlacklist(address who, bool what) external
```

### togglePause

```solidity
function togglePause(bool what) external
```

### _update

```solidity
function _update(address from, address to, uint256 value) internal virtual
```

_Transfers a `value` amount of tokens from `from` to `to`, or alternatively mints (or burns) if `from`
(or `to`) is the zero address. All customizations to transfers, mints, and burns should be done by overriding
this function.

Emits a {Transfer} event._

