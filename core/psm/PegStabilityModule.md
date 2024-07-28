# Solidity API

## PegStabilityModule

Used to mint ZAI with collateral at a pre-defined rate

_https://docs.maha.xyz/mechanics/peg-mechanics/peg-stablility-module-psm_

### zai

```solidity
contract IStablecoin zai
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

The mint fee in BPS

### redeemFeeBps

```solidity
uint256 redeemFeeBps
```

The redeem fee in BPS

### feeDestination

```solidity
address feeDestination
```

The address where fees are sent

### MAX_FEE_BPS

```solidity
uint256 MAX_FEE_BPS
```

The maximum fee that can be charged

### initialize

```solidity
function initialize(address _zai, address _collateral, address _governance, uint256 _newRate, uint256 _supplyCap, uint256 _debtCap, uint256 _mintFeeBps, uint256 _redeemFeeBps, address _feeDestination) external
```

Initializes the contract

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _zai | address | The ZAI stablecoin |
| _collateral | address | The collateral token |
| _governance | address | Governance address |
| _newRate | uint256 | The new rate of ZAI/Collateral |
| _supplyCap | uint256 | The supply cap |
| _debtCap | uint256 | The debt cap |
| _mintFeeBps | uint256 | The mint fee in BPS |
| _redeemFeeBps | uint256 | The redeem fee in BPS |
| _feeDestination | address | The address where fees are sent |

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
function sweepFees() external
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

Updates the mint and redeem fees

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _mintFeeBps | uint256 | The new mint fee in BPS |
| _redeemFeeBps | uint256 | The new redeem fee in BPS |

### updateFeeDestination

```solidity
function updateFeeDestination(address _feeDestination) external
```

Updates the fee destination

_Only callable by the admin_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _feeDestination | address | The new fee destination |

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

Converts ZAI amount to collateral with fee added

_Fee is calculated as (amount * (MAX_FEE_BPS + fee)) / MAX_FEE_BPS_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _amount | uint256 | The amount of ZAI |
| _fee | uint256 | The fee to be charged in BPS |

### toCollateralAmountWithFeeInverse

```solidity
function toCollateralAmountWithFeeInverse(uint256 _amount, uint256 _fee) public view returns (uint256)
```

Converts ZAI amount to collateral with fee removed

_Fee is calculated as (amount * (MAX_FEE_BPS - fee)) / MAX_FEE_BPS_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _amount | uint256 | The amount of ZAI |
| _fee | uint256 | The fee to be charged in BPS |

### mintAmountIn

```solidity
function mintAmountIn(uint256 amountAssetsIn) external view returns (uint256 shares)
```

Calculates how much ZAI should be minted for a given amount of collateral

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amountAssetsIn | uint256 | The amount of collateral |

### redeemAmountOut

```solidity
function redeemAmountOut(uint256 amountAssetsOut) external view returns (uint256 shares)
```

Calculates how much ZAI should be redeemed for a given amount of collateral

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amountAssetsOut | uint256 | The amount of collateral |

### feesCollected

```solidity
function feesCollected() public view returns (uint256)
```

How much fees has been collected by the protocol

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 |  |

### _updateCaps

```solidity
function _updateCaps(uint256 _supplyCap, uint256 _debtCap) internal
```

### _updateRate

```solidity
function _updateRate(uint256 _rate) internal
```

Updates the rate of ZAI/Collateral

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _rate | uint256 | the new rate of ZAI/Collateral |

### _updateFeeDestination

```solidity
function _updateFeeDestination(address _feeDestination) internal
```

Updates the fee destination

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _feeDestination | address | the new fee destination |

### _updateFees

```solidity
function _updateFees(uint256 _mintFeeBps, uint256 _redeemFeeBps) internal
```

Updates the mint and redeem fees

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _mintFeeBps | uint256 | the new mint fee in BPS |
| _redeemFeeBps | uint256 | the new redeem fee in BPS |

