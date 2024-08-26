# Solidity API

## DDPrivateMorphoLoan

Uses

### collateral

```solidity
contract IERC20 collateral
```

### morphoMarketId

```solidity
bytes32 morphoMarketId
```

### borrowed

```solidity
uint256 borrowed
```

### supplied

```solidity
uint256 supplied
```

### morpho

```solidity
address morpho
```

### BORROWER_ROLE

```solidity
bytes32 BORROWER_ROLE
```

### initialize

```solidity
function initialize(address _hub, address _admin, address _zai, address _collateral) external
```

### deposit

```solidity
function deposit(uint256 wad) external
```

Deposit assets (ZAI) in the external pool.

_If the external pool requires a different amount to be passed in, the
conversion should occur here as the Hub passes ZAI amounts.
msg.sender must be the hub._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| wad | uint256 |  |

### withdraw

```solidity
function withdraw(uint256 wad) external
```

https://github.com/morpho-org/metamorpho/blob/fcf3c41d9c113514c9af0bbf6298e88a1060b220/src/MetaMorpho.sol#L557

_If the external pool requires a different amount to be passed in
the conversion should occur here as the Hub passes ZAI amounts.
msg.sender must be the hub._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| wad | uint256 |  |

### preDebtChange

```solidity
function preDebtChange() external
```

Some external pools require actions before debt changes

### postDebtChange

```solidity
function postDebtChange() external
```

Some external pools require actions after debt changes

### setMorphoId

```solidity
function setMorphoId(bytes32 id) external
```

_Once a morpho market is created with the loan as collateral, we execute this function_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | bytes32 | The morpho market |

### supplyCollateral

```solidity
function supplyCollateral(uint256 collateralAmount) external
```

### withdrawCollateral

```solidity
function withdrawCollateral(uint256 collateralAmount) external
```

### assetBalance

```solidity
function assetBalance() external view returns (uint256)
```

Balance of assets this pool "owns".

_This could be greater than the amount the pool can withdraw due to lack of liquidity._

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | uint256 number of assets in ZAI |

### maxDeposit

```solidity
function maxDeposit() external pure returns (uint256)
```

Maximum number of assets the pool could deposit at present.

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | uint256 number of assets in ZAI |

### maxWithdraw

```solidity
function maxWithdraw() external view returns (uint256)
```

Maximum number of assets the pool could withdraw at present.

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | uint256 number of assets in ZAI |

### redeemable

```solidity
function redeemable() external view returns (address)
```

returns address of redeemable tokens (if any)

### _update

```solidity
function _update(address from, address to, uint256 value) internal
```

_Transfers a `value` amount of tokens from `from` to `to`, or alternatively mints (or burns) if `from`
(or `to`) is the zero address. All customizations to transfers, mints, and burns should be done by overriding
this function.

Emits a {Transfer} event._

