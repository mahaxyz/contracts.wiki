# Solidity API

## MockConnext

### bridgeMapping

```solidity
mapping(address => address) bridgeMapping
```

### setBridgeMapping

```solidity
function setBridgeMapping(address from, address to) external
```

### xcall

```solidity
function xcall(uint32, address _to, address _asset, address, uint256 _amount, uint256, bytes _callData) external payable returns (bytes32)
```

### xcall

```solidity
function xcall(uint32, address, address, address, uint256, uint256, bytes, uint256) external pure returns (bytes32)
```

### xcallIntoLocal

```solidity
function xcallIntoLocal(uint32, address, address, address, uint256, uint256, bytes) external payable returns (bytes32)
```

### swapExact

```solidity
function swapExact(bytes32, uint256 amountIn, address assetIn, address assetOut, uint256 minAmountOut, uint256 deadline) external payable returns (uint256)
```

