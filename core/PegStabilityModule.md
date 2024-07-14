# Solidity API

## PegStabilityModule

Used to mint ZAI with collateral at a pre-defined rate

### zai

```solidity
contract IZaiStablecoin zai
```

Returns the Zai stablecoin

### collateral

```solidity
contract IERC20 collateral
```

Returns the collateral token

### supplyCap

```solidity
uint256 supplyCap
```

Returns the supply cap

### debtCap

```solidity
uint256 debtCap
```

Returns the debt cap

### debt

```solidity
uint256 debt
```

Returns the current debt held in this vault

### rate

```solidity
uint256 rate
```

Returns the current rate of ZAI/Collateral

### mintFeeBps

```solidity
uint256 mintFeeBps
```

### redeemFeeBps

```solidity
uint256 redeemFeeBps
```

### MAX_FEE_BPS

```solidity
uint256 MAX_FEE_BPS
```

### constructor

```solidity
constructor(address _zai, address _collateral, address _governance, uint256 _newRate, uint256 _supplyCap, uint256 _debtCap, uint256 _mintFeeBps, uint256 _redeemFeeBps) public
```

### mint

```solidity
function mint(address dest, uint256 shares) external
```

Mints ZAI with collateral

_This contract calculates how much collateral should be taken_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dest | address |  |
| shares | uint256 | The amount of zai to mint |

### redeem

```solidity
function redeem(address dest, uint256 shares) external
```

Redeems ZAI for collateral

_This contract calculates how much collateral should be given_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dest | address |  |
| shares | uint256 | The amount of zai to redeem |

### sweepFees

```solidity
function sweepFees(address _to) external
```

### updateCaps

```solidity
function updateCaps(uint256 _supplyCap, uint256 _debtCap) external
```

Updates the supply and debt caps

_Only callable by the admin_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _supplyCap | uint256 | How much collateral can be taken |
| _debtCap | uint256 | How much debt can be held |

### updateRate

```solidity
function updateRate(uint256 _newRate) external
```

Updates the rate of ZAI/Collateral

_Only callable by the admin_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _newRate | uint256 | The new rate of ZAI/Collateral |

### updateFees

```solidity
function updateFees(uint256 _mintFeeBps, uint256 _redeemFeeBps) external
```

### toCollateralAmount

```solidity
function toCollateralAmount(uint256 _amount) public view returns (uint256)
```

Converts ZAI amount to collateral

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _amount | uint256 | The amount of ZAI |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 |  |

### toCollateralAmountWithFee

```solidity
function toCollateralAmountWithFee(uint256 _amount, uint256 _fee) public view returns (uint256)
```

### toCollateralAmountWithFeeInverse

```solidity
function toCollateralAmountWithFeeInverse(uint256 _amount, uint256 _fee) public view returns (uint256)
```

### feesCollected

```solidity
function feesCollected() public view returns (uint256)
```

### _updateCaps

```solidity
function _updateCaps(uint256 _supplyCap, uint256 _debtCap) internal
```

### _updateRate

```solidity
function _updateRate(uint256 _rate) internal
```

### _updateFees

```solidity
function _updateFees(uint256 _mintFeeBps, uint256 _redeemFeeBps) internal
```

