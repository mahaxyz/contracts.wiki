# Solidity API

## PegStabilityModuleYield

### initialize

```solidity
function initialize(address _zai, address _collateral, address _governance, uint256 _supplyCap, uint256 _debtCap, uint256 _mintFeeBps, uint256 _redeemFeeBps, address _feeDestination) external
```

### rate

```solidity
function rate() public view returns (uint256)
```

Calculates the value of assets per share in the collateral pool.

_Uses total assets and total supply from the collateral to compute the ratio._

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | The asset value per share in 18 decimal precision. |

### feesCollected

```solidity
function feesCollected() public view returns (uint256 yield)
```

Transfers yield from the collateral to the fee distributor if yield exceeds debt.

_Computes yield based on the collateral balance and transfers it to the fee distributor if
     the current value of collateral exceeds the outstanding debt.
     Uses `safeTransfer` to ensure secure transfer of assets._

