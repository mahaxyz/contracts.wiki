# Solidity API

## ZaiStablecoin

Represents the ZAI stablecoin. It is minted either by governance or by troves.

_This is a OFT compatible token._

### MANAGER_ROLE

```solidity
bytes32 MANAGER_ROLE
```

Role for minting/burning ZAI

### constructor

```solidity
constructor(address _layerZeroEndpoint, address _delegate) public
```

Initializes the stablecoin and sets the LZ endpoint

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _layerZeroEndpoint | address | the layerzero endpoint |
| _delegate | address | the layerzero delegate |

### grantManagerRole

```solidity
function grantManagerRole(address _account) external
```

Grants the manager role to an account

_Can only be called by governance_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _account | address | The account to grant the role to |

### revokeManagerRole

```solidity
function revokeManagerRole(address _account) external
```

Revokes the manager role to an account

_Can only be called by governance_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _account | address | The account to revoke the role from |

### isManager

```solidity
function isManager(address _account) external view returns (bool what)
```

Checks if an address is an approved manager

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _account | address | The address to check |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| what | bool | True iff the address is a manager |

### mint

```solidity
function mint(address _account, uint256 _amount) external
```

Used to mint ZAI

_This is only callable by verified minters approved by governance_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _account | address | The address to mint to |
| _amount | uint256 | The amount to mint |

### burn

```solidity
function burn(address _account, uint256 _amount) external
```

Used to burn ZAI

_This is only callable by verified minters approved by governance_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _account | address | The address to burn from |
| _amount | uint256 | The amount to burn |

