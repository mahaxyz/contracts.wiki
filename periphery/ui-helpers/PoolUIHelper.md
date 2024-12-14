# Solidity API

## PoolUIHelper

### maha

```solidity
contract IERC20 maha
```

### zai

```solidity
contract IERC20 zai
```

### szai

```solidity
contract IERC20 szai
```

### usdc

```solidity
contract IERC20 usdc
```

### PoolInfoResponse

```solidity
struct PoolInfoResponse {
  uint256 mahaAprE8;
  uint256 mahaRewardsPerYearE18;
  uint256 mahaTotalSupply;
  uint256 mahaUserBalance;
  uint256 poolUsdTVLE8;
  uint256 szaiTotalSupply;
  uint256 szaiUserBalance;
  uint256 usdcAprE8;
  uint256 usdcRewardsPerYearE6;
  uint256 usdcTotalSupply;
  uint256 usdcUserBalance;
  uint256 userShareE18;
  uint256 withdrawalAmount;
  uint256 withdrawalTimestamp;
  uint256 zaiTotalSupply;
  uint256 zaiUserBalance;
  uint256 poolTotalSupply;
  uint256 lpTotalSupply;
  uint256 lpPriceE8;
  uint256 userUsdBalanceStaked;
}
```

### constructor

```solidity
constructor(address _maha, address _zai, address _szai, address _usdc) public
```

### getPoolInfo

```solidity
function getPoolInfo(address _stakingPool, uint256 _mahaPriceE8, address _who) public view returns (struct PoolUIHelper.PoolInfoResponse res)
```

### getPoolInfoMultiple

```solidity
function getPoolInfoMultiple(address[] _stakingPools, uint256 _mahaPricesE8, address _who) external view returns (struct PoolUIHelper.PoolInfoResponse[] res)
```

