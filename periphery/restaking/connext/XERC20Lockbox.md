# Solidity API

## XERC20Lockbox

### XERC20

```solidity
contract IXERC20 XERC20
```

The XERC20 token of this contract

### ERC20

```solidity
contract IERC20 ERC20
```

The ERC20 token of this contract

### IS_NATIVE

```solidity
bool IS_NATIVE
```

Whether the ERC20 token is the native gas token of this chain

### initialize

```solidity
function initialize(address _xerc20, address _erc20, bool _isNative) public
```

Constructor

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _xerc20 | address | The address of the XERC20 contract |
| _erc20 | address | The address of the ERC20 contract |
| _isNative | bool | Whether the ERC20 token is the native gas token of this chain or not |

### depositNative

```solidity
function depositNative() public payable
```

### deposit

```solidity
function deposit(uint256 _amount) external
```

Deposit ERC20 tokens into the lockbox

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _amount | uint256 | The amount of tokens to deposit |

### depositTo

```solidity
function depositTo(address _to, uint256 _amount) external
```

Deposit ERC20 tokens into the lockbox, and send the XERC20 to a user

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _to | address |  |
| _amount | uint256 | The amount of tokens to deposit |

### depositNativeTo

```solidity
function depositNativeTo(address _to) public payable
```

Deposit the native asset into the lockbox, and send the XERC20 to a user

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _to | address |  |

### withdraw

```solidity
function withdraw(uint256 _amount) external
```

Withdraw ERC20 tokens from the lockbox

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _amount | uint256 | The amount of tokens to withdraw |

### withdrawTo

```solidity
function withdrawTo(address _to, uint256 _amount) external
```

Withdraw ERC20 tokens from the lockbox

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _to | address |  |
| _amount | uint256 | The amount of tokens to withdraw |

### _withdraw

```solidity
function _withdraw(address _to, uint256 _amount) internal
```

Withdraw tokens from the lockbox

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _to | address | The user to withdraw to |
| _amount | uint256 | The amount of tokens to withdraw |

### _deposit

```solidity
function _deposit(address _to, uint256 _amount) internal
```

Deposit tokens into the lockbox

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _to | address | The address to send the XERC20 to |
| _amount | uint256 | The amount of tokens to deposit |

### receive

```solidity
receive() external payable
```

Fallback function to deposit native tokens

