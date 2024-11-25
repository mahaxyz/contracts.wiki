# Solidity API

## BuyBackBurnMaha

_This contract facilitates the buy-back and burning of MAHA tokens using USDC.
     It leverages a specified ODOS router for token swaps and allows only authorized
     distributors to perform buy-back and burn operations._

### DISTRIBUTOR_ROLE

```solidity
bytes32 DISTRIBUTOR_ROLE
```

Role identifier for accounts authorized to initiate buy-back and burn operations.

### DEAD_ADDRESS

```solidity
address DEAD_ADDRESS
```

Address representing the burn address (tokens sent here are considered burned).

### odos

```solidity
address odos
```

Address of the ODOS router used for swapping USDC to MAHA.

### maha

```solidity
contract IERC20 maha
```

The MAHA token contract.

### usdc

```solidity
contract IERC20 usdc
```

The USDC token contract.

### initialize

```solidity
function initialize(address _maha, address _usdc, address _odos, address _distributor) external
```

Initializes the contract with MAHA and USDC token addresses, ODOS router address, and distributor role.

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _maha | address | Address of the MAHA token contract. |
| _usdc | address | Address of the USDC token contract. |
| _odos | address | Address of the ODOS router used for swaps. |
| _distributor | address | Address to be assigned the DISTRIBUTOR_ROLE. |

### setOdos

```solidity
function setOdos(address _newOdos) public
```

Updates the address of the ODOS router.

_Only callable by an account with the DEFAULT_ADMIN_ROLE._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _newOdos | address | New address of the ODOS router. |

### buyMahaBurn

```solidity
function buyMahaBurn(bytes odosData, uint256 amount) external payable
```

Executes the buy-back and burn operation.

_Only callable by an account with the DISTRIBUTOR_ROLE.
     Swaps USDC for MAHA through the ODOS router and sends the MAHA to the burn address._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| odosData | bytes | Encoded data for the ODOS router call to perform the swap. |
| amount | uint256 | How much USDC you want ODOS router to swap |

### refund

```solidity
function refund(contract IERC20 token) external
```

Refunds the specified token balance held by the contract to the caller.

_Only callable by an account with the DEFAULT_ADMIN_ROLE._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | contract IERC20 | The ERC20 token to be refunded. |

