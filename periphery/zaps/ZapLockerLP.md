# Solidity API

## ZapUSDCZAICuve

_This contract allows users to perform a Zap operation by swapping ETH for Zero tokens, adding liquidity to Nile
LP, and locking LP
tokens._

### odos

```solidity
address odos
```

### locker

```solidity
contract ILocker locker
```

### zero

```solidity
contract IERC20 zero
```

### usdc

```solidity
contract IERC20 usdc
```

### psm

```solidity
contract IPegStabilityModule psm
```

### lp

```solidity
contract IERC20 lp
```

### OdosSwapFailed

```solidity
error OdosSwapFailed()
```

### EthSendFailed

```solidity
error EthSendFailed()
```

### ZeroTransferFailed

```solidity
error ZeroTransferFailed()
```

