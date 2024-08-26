# Solidity API

## DDHubL2Base

This is the main contract responsible for managing pools on layer 2s.

_Holds bridged ZAI from the L1_

### minted

```solidity
uint256 minted
```

_Keeps track of how much ZAI was artificially minted_

### destinationL1

```solidity
address destinationL1
```

_The destination on the L1_

### _mint

```solidity
function _mint(uint256 amount, address dest) internal virtual
```

### _burn

```solidity
function _burn(uint256 amount, address dest) internal virtual
```

### setDestinationL1

```solidity
function setDestinationL1(address dest) external
```

### withdrawToL1

```solidity
function withdrawToL1(uint256 amt) external
```

Withdraws the pending zai tokens into the L1 contract

### _withdrawToL1

```solidity
function _withdrawToL1(uint256 amt) internal virtual
```

