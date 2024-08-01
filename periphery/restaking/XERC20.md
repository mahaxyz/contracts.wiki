# Solidity API

## XERC20

### FACTORY

```solidity
address FACTORY
```

The address of the factory which deployed this contract

### lockbox

```solidity
address lockbox
```

The address of the lockbox contract

### bridges

```solidity
mapping(address => struct IXERC20.Bridge) bridges
```

Maps bridge address to bridge configurations

### initialize

```solidity
function initialize(string _name, string _symbol, address _factory) public
```

Constructs the initial config of the XERC20

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _name | string | The name of the token |
| _symbol | string | The symbol of the token |
| _factory | address | The factory which deployed this contract |

### __XERC20_init

```solidity
function __XERC20_init(string _name, string _symbol, address _factory) internal
```

Constructs the initial config of the XERC20

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _name | string | The name of the token |
| _symbol | string | The symbol of the token |
| _factory | address | The factory which deployed this contract |

### mint

```solidity
function mint(address _user, uint256 _amount) public
```

Mints tokens for a user

_Can only be called by a bridge_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _user | address | The address of the user who needs tokens minted |
| _amount | uint256 | The amount of tokens being minted |

### burn

```solidity
function burn(address _user, uint256 _amount) public
```

Burns tokens for a user

_Can only be called by a bridge_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _user | address | The address of the user who needs tokens burned |
| _amount | uint256 | The amount of tokens being burned |

### setLockbox

```solidity
function setLockbox(address _lockbox) public
```

Sets the lockbox address

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _lockbox | address | The address of the lockbox |

### setLimits

```solidity
function setLimits(address _bridge, uint256 _mintingLimit, uint256 _burningLimit) external
```

Updates the limits of any bridge

_Can only be called by the owner_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _bridge | address | The address of the bridge we are setting the limits too |
| _mintingLimit | uint256 | The updated minting limit we are setting to the bridge |
| _burningLimit | uint256 | The updated burning limit we are setting to the bridge |

### mintingMaxLimitOf

```solidity
function mintingMaxLimitOf(address _bridge) public view returns (uint256 _limit)
```

Returns the max limit of a bridge

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _bridge | address | the bridge we are viewing the limits of |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| _limit | uint256 | The limit the bridge has |

### burningMaxLimitOf

```solidity
function burningMaxLimitOf(address _bridge) public view returns (uint256 _limit)
```

Returns the max limit of a bridge

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _bridge | address | the bridge we are viewing the limits of |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| _limit | uint256 | The limit the bridge has |

### mintingCurrentLimitOf

```solidity
function mintingCurrentLimitOf(address _bridge) public view returns (uint256 _limit)
```

Returns the current limit of a bridge

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _bridge | address | the bridge we are viewing the limits of |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| _limit | uint256 | The limit the bridge has |

### burningCurrentLimitOf

```solidity
function burningCurrentLimitOf(address _bridge) public view returns (uint256 _limit)
```

Returns the current limit of a bridge

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _bridge | address | the bridge we are viewing the limits of |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| _limit | uint256 | The limit the bridge has |

### _useMinterLimits

```solidity
function _useMinterLimits(address _bridge, uint256 _change) internal
```

Uses the limit of any bridge

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _bridge | address | The address of the bridge who is being changed |
| _change | uint256 | The change in the limit |

### _useBurnerLimits

```solidity
function _useBurnerLimits(address _bridge, uint256 _change) internal
```

Uses the limit of any bridge

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _bridge | address | The address of the bridge who is being changed |
| _change | uint256 | The change in the limit |

### _changeMinterLimit

```solidity
function _changeMinterLimit(address _bridge, uint256 _limit) internal
```

Updates the limit of any bridge

_Can only be called by the owner_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _bridge | address | The address of the bridge we are setting the limit too |
| _limit | uint256 | The updated limit we are setting to the bridge |

### _changeBurnerLimit

```solidity
function _changeBurnerLimit(address _bridge, uint256 _limit) internal
```

Updates the limit of any bridge

_Can only be called by the owner_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _bridge | address | The address of the bridge we are setting the limit too |
| _limit | uint256 | The updated limit we are setting to the bridge |

### _calculateNewCurrentLimit

```solidity
function _calculateNewCurrentLimit(uint256 _limit, uint256 _oldLimit, uint256 _currentLimit) internal pure returns (uint256 _newCurrentLimit)
```

Updates the current limit

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _limit | uint256 | The new limit |
| _oldLimit | uint256 | The old limit |
| _currentLimit | uint256 | The current limit |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| _newCurrentLimit | uint256 | The new current limit |

### _getCurrentLimit

```solidity
function _getCurrentLimit(uint256 _currentLimit, uint256 _maxLimit, uint256 _timestamp, uint256 _ratePerSecond) internal view returns (uint256 _limit)
```

Gets the current limit

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _currentLimit | uint256 | The current limit |
| _maxLimit | uint256 | The max limit |
| _timestamp | uint256 | The timestamp of the last update |
| _ratePerSecond | uint256 | The rate per second |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| _limit | uint256 | The current limit |

### _burnWithCaller

```solidity
function _burnWithCaller(address _caller, address _user, uint256 _amount) internal
```

Internal function for burning tokens

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _caller | address | The caller address |
| _user | address | The user address |
| _amount | uint256 | The amount to burn |

### _mintWithCaller

```solidity
function _mintWithCaller(address _caller, address _user, uint256 _amount) internal
```

Internal function for minting tokens

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _caller | address | The caller address |
| _user | address | The user address |
| _amount | uint256 | The amount to mint |

