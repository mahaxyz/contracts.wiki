# Solidity API

## L2DepositCollateralConnext

Allows L2 minting of xZAI tokens in exchange for deposited assets

_Tokens are sent to this contract via deposit, xZAI is minted for the user,
         and funds are batched and bridged down to the L1 for depositing into the maha protocol.
         Any ZAI minted on the L1 will be locked in the lockbox for unwrapping at a later time with xZAI._

### rate

```solidity
uint256 rate
```

### xZAI

```solidity
contract IERC20 xZAI
```

The xZAI token address

### depositToken

```solidity
contract IERC20 depositToken
```

The deposit token address - this is what users will deposit to mint xZAI

### collateralToken

```solidity
contract IERC20 collateralToken
```

The collateral token address - this is what the deposit token will be swapped into and bridged to L1

### connext

```solidity
contract IConnext connext
```

The address of the main Connext contract

### swapKey

```solidity
bytes32 swapKey
```

The swap ID for the connext token swap

### bridgeRouterFeeBps

```solidity
uint256 bridgeRouterFeeBps
```

The bridge router fee basis points - 100 basis points = 1%

### bridgeDestinationDomain

```solidity
uint32 bridgeDestinationDomain
```

The bridge destination domain - mainnet ETH connext domain

### bridgeTargetAddress

```solidity
address bridgeTargetAddress
```

The contract address where the bridge call should be sent on mainnet ETH

### allowedBridgeSweepers

```solidity
mapping(address => bool) allowedBridgeSweepers
```

The mapping of allowed addresses that can trigger the bridge function

### EXPECTED_DECIMALS

```solidity
uint8 EXPECTED_DECIMALS
```

_- This contract expects all tokens to have 18 decimals for pricing_

### FEE_BASIS

```solidity
uint32 FEE_BASIS
```

_- Fee basis point, 100 basis point = 1 %_

### bridgeFeeShare

```solidity
uint256 bridgeFeeShare
```

### sweepBatchSize

```solidity
uint256 sweepBatchSize
```

### bridgeFeeCollected

```solidity
uint256 bridgeFeeCollected
```

### initialize

```solidity
function initialize(contract IERC20 _xZAI, contract IERC20 _depositToken, contract IERC20 _collateralToken, contract IConnext _connext, bytes32 _swapKey, uint32 _bridgeDestinationDomain, address _bridgeTargetAddress, address _owner, uint256 _rate, uint256 _sweepBatchSize) public
```

Initializes the contract with initial vars

_All tokens are expected to have 18 decimals_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _xZAI | contract IERC20 | L2 ZAI token |
| _depositToken | contract IERC20 | WETH on L2 |
| _collateralToken | contract IERC20 | nextUSDC on L2 |
| _connext | contract IConnext | Connext contract |
| _swapKey | bytes32 | Swap key for the connext contract swap from WETH to nextUSDC |
| _bridgeDestinationDomain | uint32 |  |
| _bridgeTargetAddress | address |  |
| _owner | address |  |
| _rate | uint256 |  |
| _sweepBatchSize | uint256 |  |

### deposit

```solidity
function deposit(uint256 _amountIn, uint256 _minOut, uint256 _deadline) external returns (uint256)
```

Accepts deposit for the user in depositToken and mints xZAI

_This funcion allows anyone to call and deposit collateral for xZAI
         ZAI will be immediately minted based on the current price
         Funds will be held until sweep() is called.
         User calling this function should first approve the tokens to be pulled via transferFrom_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _amountIn | uint256 | Amount of tokens to deposit |
| _minOut | uint256 | Minimum number of xZAI to accept to ensure slippage minimums |
| _deadline | uint256 | latest timestamp to accept this transaction |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | uint256  Amount of xZAI minted to calling account |

### getBridgeFeeShare

```solidity
function getBridgeFeeShare(uint256 _amountIn) public view returns (uint256)
```

Function returns bridge fee share for deposit

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _amountIn | uint256 | deposit amount in terms of ETH |

### sweep

```solidity
function sweep() public payable
```

This function will take the balance of nextUSDC in the contract and bridge it down to the L1

_The L1 contract will unwrap, deposit in maha, and lock up the ZAI in the lockbox on L1
         This function should only be callable by permissioned accounts
         The caller will estimate and pay the gas for the bridge call_

### setAllowedBridgeSweeper

```solidity
function setAllowedBridgeSweeper(address _sweeper, bool _allowed) external
```

Allows the owner to set addresses that are allowed to call the bridge() function

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _sweeper | address | Address of the proposed sweeping account |
| _allowed | bool | bool to allow or disallow the address |

### recoverNative

```solidity
function recoverNative(uint256 _amount, address _to) external
```

Sweeps accidental ETH value sent to the contract

_Restricted to be called by the Owner only._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _amount | uint256 | amount of native asset |
| _to | address | destination address |

### recoverERC20

```solidity
function recoverERC20(address _token, uint256 _amount, address _to) external
```

Sweeps accidental ERC20 value sent to the contract

_Restricted to be called by the Owner only._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _token | address | address of the ERC20 token |
| _amount | uint256 | amount of ERC20 token |
| _to | address | destination address |

### setRate

```solidity
function setRate(uint256 _rate) external
```

This function updates the rate for the deposit

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _rate | uint256 | The new rate for the deposit |

### updateBridgeFeeShare

```solidity
function updateBridgeFeeShare(uint256 _newShare) external
```

This function updates the BridgeFeeShare for depositors (must be <= 1% i.e. 100 bps)

_This should be a permissioned call (onlyOnwer)_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _newShare | uint256 | new Bridge fee share in basis points where 100 basis points = 1% |

### updateSweepBatchSize

```solidity
function updateSweepBatchSize(uint256 _newBatchSize) external
```

This function updates the Sweep Batch Size

_This should be a permissioned call (onlyOwner)_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _newBatchSize | uint256 | new batch size for sweeping |

### _deposit

```solidity
function _deposit(uint256 _amountIn, uint256 _minOut, uint256 _deadline) internal returns (uint256)
```

Internal function to trade deposit tokens for nextUSDC and mint xZAI

_Deposit Tokens should be available in the contract before calling this function_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _amountIn | uint256 | Amount of tokens deposited |
| _minOut | uint256 | Minimum number of xZAI to accept to ensure slippage minimums |
| _deadline | uint256 | latest timestamp to accept this transaction |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | uint256  Amount of xZAI minted to calling account |

### _trade

```solidity
function _trade(uint256 _amountIn, uint256 _deadline) internal returns (uint256)
```

Trades deposit asset for nextUSDC

_Note that min out is not enforced here since the asset will be priced to ZAI by the calling function_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _amountIn | uint256 | Amount of deposit tokens to trade for collateral asset |
| _deadline | uint256 |  |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | _deadline Deadline for the trade to prevent stale requests |

### _recoverBridgeFee

```solidity
function _recoverBridgeFee() internal
```

This function transfer the bridge fee to the owner

