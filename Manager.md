# Manager
[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/0664f10df7f268ee56ab5253f03a7153df5fccd5/src/Manager.sol)

**Inherits:**
[IManager](/src/interfaces/core/IManager.sol/interface.IManager.md), Ownable2Step

**Author:**
Hovooo (@hovooo), Cosmin Grigore (@gcosmintech).

This contract manages various configurations necessary for the functioning of the protocol.

*This contract inherits functionalities from `Ownable2Step`.*

**Note:**
security-contact: support@jigsaw.finance


## State Variables
### isContractWhitelisted
Returns true/false for contracts' whitelist status.


```solidity
mapping(address caller => bool whitelisted) public override isContractWhitelisted;
```


### isTokenWhitelisted
Returns true if token is whitelisted.


```solidity
mapping(address token => bool whitelisted) public override isTokenWhitelisted;
```


### isTokenNonWithdrawable
Returns true if the token cannot be withdrawn from a holding.


```solidity
mapping(address token => bool withdrawable) public override isTokenNonWithdrawable;
```


### allowedInvokers
Returns true if caller is allowed invoker.


```solidity
mapping(address invoker => bool allowed) public override allowedInvokers;
```


### USDC
USDC address.


```solidity
address public immutable override USDC;
```


### WETH
WETH address.


```solidity
address public immutable override WETH;
```


### jUsdOracle
Oracle contract associated with protocol's stablecoin.


```solidity
IOracle public override jUsdOracle;
```


### oracleData
Extra oracle data if needed.


```solidity
bytes public override oracleData;
```


### holdingManager
Returns the address of the HoldingManager Contract.


```solidity
address public override holdingManager;
```


### liquidationManager
Returns the address of the LiquidationManager Contract.


```solidity
address public override liquidationManager;
```


### stablesManager
Returns the address of the StablesManager Contract.


```solidity
address public override stablesManager;
```


### strategyManager
Returns the address of the StrategyManager Contract.


```solidity
address public override strategyManager;
```


### swapManager
Returns the address of the SwapManager Contract.


```solidity
address public override swapManager;
```


### performanceFee
Returns the default performance fee.

*Uses 2 decimal precision, where 1% is represented as 100.*


```solidity
uint256 public override performanceFee = 1500;
```


### withdrawalFee
Fee for withdrawing from a holding.

*Uses 2 decimal precision, where 1% is represented as 100.*


```solidity
uint256 public override withdrawalFee;
```


### liquidatorBonus
The % amount a liquidator gets.

*Uses 3 decimal precision, where 1% is represented as 1000.*

*8% is the default liquidator's bonus.*


```solidity
uint256 public override liquidatorBonus = 8e3;
```


### selfLiquidationFee
The max % amount the protocol gets when a self-liquidation operation happens.

*Uses 3 decimal precision, where 1% is represented as 1000.*

*8% is the default self-liquidation fee.*


```solidity
uint256 public override selfLiquidationFee = 8e3;
```


### feeAddress
Returns the fee address, where all the fees are collected.


```solidity
address public override feeAddress;
```


### receiptTokenFactory
Returns the address of the ReceiptTokenFactory.


```solidity
address public override receiptTokenFactory;
```


### _isActiveChange
Flag indicating whether the Manager Contract is in the active change state.


```solidity
bool private _isActiveChange = false;
```


### PRECISION
Returns the collateral rate precision.

*Should be less than exchange rate precision due to optimization in math.*


```solidity
uint256 public constant override PRECISION = 1e5;
```


### EXCHANGE_RATE_PRECISION
Returns the exchange rate precision.


```solidity
uint256 public constant override EXCHANGE_RATE_PRECISION = 1e18;
```


### timelockAmount
Timelock amount in seconds for changing the oracle data.


```solidity
uint256 public override timelockAmount = 1 hours;
```


### _oldTimelock
Variables required for delayed timelock update.


```solidity
uint256 private _oldTimelock;
```


### _newTimelock

```solidity
uint256 private _newTimelock;
```


### _newTimelockTimestamp

```solidity
uint256 private _newTimelockTimestamp;
```


### _newOracle
Variables required for delayed oracle update.


```solidity
address private _newOracle;
```


### _newOracleTimestamp

```solidity
uint256 private _newOracleTimestamp;
```


## Functions
### constructor

Creates a new Manager Contract.


```solidity
constructor(
    address _initialOwner,
    address _usdc,
    address _weth,
    address _oracle,
    bytes memory _oracleData
) Ownable(_initialOwner) validAddress(_usdc) validAddress(_weth) validAddress(_oracle);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The initial owner of the contract.|
|`_usdc`|`address`|The USDC address.|
|`_weth`|`address`|The WETH address.|
|`_oracle`|`address`|The jUSD oracle address.|
|`_oracleData`|`bytes`|The jUSD initial oracle data.|


### whitelistContract

Whitelists a contract.

Requirements:
- `_contract` must not be whitelisted.

Effects:
- Updates the `isContractWhitelisted` mapping.

Emits:
- `ContractWhitelisted` event indicating successful contract whitelist operation.


```solidity
function whitelistContract(
    address _contract
) external override onlyOwner validAddress(_contract);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_contract`|`address`|The address of the contract to be whitelisted.|


### blacklistContract

Blacklists a contract.

Requirements:
- `_contract` must be whitelisted.

Effects:
- Updates the `isContractWhitelisted` mapping.

Emits:
- `ContractBlacklisted` event indicating successful contract blacklist operation.


```solidity
function blacklistContract(
    address _contract
) external override onlyOwner validAddress(_contract);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_contract`|`address`|The address of the contract to be blacklisted.|


### whitelistToken

Whitelists a token.

Requirements:
- `_token` must not be whitelisted.

Effects:
- Updates the `isTokenWhitelisted` mapping.

Emits:
- `TokenWhitelisted` event indicating successful token whitelist operation.


```solidity
function whitelistToken(
    address _token
) external override onlyOwner validAddress(_token);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|The address of the token to be whitelisted.|


### removeToken

Removes a token from whitelist.

Requirements:
- `_token` must be whitelisted.

Effects:
- Updates the `isTokenWhitelisted` mapping.

Emits:
- `TokenRemoved` event indicating successful token removal operation.


```solidity
function removeToken(
    address _token
) external override onlyOwner validAddress(_token);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|The address of the token to be whitelisted.|


### addNonWithdrawableToken

Registers the `_token` as non-withdrawable.

Requirements:
- `msg.sender` must be owner or `strategyManager`.
- `_token` must not be non-withdrawable.

Effects:
- Updates the `isTokenNonWithdrawable` mapping.

Emits:
- `NonWithdrawableTokenAdded` event indicating successful non-withdrawable token addition operation.


```solidity
function addNonWithdrawableToken(
    address _token
) external override validAddress(_token);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|The address of the token to be added as non-withdrawable.|


### removeNonWithdrawableToken

Unregisters the `_token` as non-withdrawable.

Requirements:
- `_token` must be non-withdrawable.

Effects:
- Updates the `isTokenNonWithdrawable` mapping.

Emits:
- `NonWithdrawableTokenRemoved` event indicating successful non-withdrawable token removal operation.


```solidity
function removeNonWithdrawableToken(
    address _token
) external override onlyOwner validAddress(_token);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|The address of the token to be removed as non-withdrawable.|


### updateInvoker

Sets invoker as allowed or forbidden.

Effects:
- Updates the `allowedInvokers` mapping.

Emits:
- `InvokerUpdated` event indicating successful invoker update operation.


```solidity
function updateInvoker(address _component, bool _allowed) external override onlyOwner validAddress(_component);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_component`|`address`|Invoker's address.|
|`_allowed`|`bool`|True/false.|


### setHoldingManager

Sets the Holding Manager Contract's address.

Requirements:
- `_val` must be different from previous `holdingManager` address.

Effects:
- Updates the `holdingManager` state variable.

Emits:
- `HoldingManagerUpdated` event indicating the successful setting of the Holding Manager's address.


```solidity
function setHoldingManager(
    address _val
) external override onlyOwner validAddress(_val);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_val`|`address`|The holding manager's address.|


### setLiquidationManager

Sets the Liquidation Manager Contract's address.

Requirements:
- `_val` must be different from previous `liquidationManager` address.

Effects:
- Updates the `liquidationManager` state variable.

Emits:
- `LiquidationManagerUpdated` event indicating the successful setting of the Liquidation Manager's address.


```solidity
function setLiquidationManager(
    address _val
) external override onlyOwner validAddress(_val);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_val`|`address`|The liquidation manager's address.|


### setStablecoinManager

Sets the Stablecoin Manager Contract's address.

Requirements:
- `_val` must be different from previous `stablesManager` address.

Effects:
- Updates the `stablesManager` state variable.

Emits:
- `StablecoinManagerUpdated` event indicating the successful setting of the Stablecoin Manager's address.


```solidity
function setStablecoinManager(
    address _val
) external override onlyOwner validAddress(_val);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_val`|`address`|The Stablecoin manager's address.|


### setStrategyManager

Sets the Strategy Manager Contract's address.

Requirements:
- `_val` must be different from previous `strategyManager` address.

Effects:
- Updates the `strategyManager` state variable.

Emits:
- `StrategyManagerUpdated` event indicating the successful setting of the Strategy Manager's address.


```solidity
function setStrategyManager(
    address _val
) external override onlyOwner validAddress(_val);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_val`|`address`|The Strategy manager's address.|


### setSwapManager

Sets the Swap Manager Contract's address.

Requirements:
- `_val` must be different from previous `swapManager` address.

Effects:
- Updates the `swapManager` state variable.

Emits:
- `SwapManagerUpdated` event indicating the successful setting of the Swap Manager's address.


```solidity
function setSwapManager(
    address _val
) external override onlyOwner validAddress(_val);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_val`|`address`|The Swap manager's address.|


### setPerformanceFee

Sets the performance fee.

Requirements:
- `_val` must be smaller than `FEE_FACTOR` to avoid wrong computations.

Effects:
- Updates the `performanceFee` state variable.

Emits:
- `PerformanceFeeUpdated` event indicating successful performance fee update operation.

*`_val` uses 2 decimal precision, where 1% is represented as 100.*


```solidity
function setPerformanceFee(
    uint256 _val
) external override onlyOwner validAmount(_val);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_val`|`uint256`|The new performance fee value.|


### setWithdrawalFee

Sets the withdrawal fee.

Requirements:
- `_val` must be smaller than `FEE_FACTOR` to avoid wrong computations.

Effects:
- Updates the `withdrawalFee` state variable.

Emits:
- `WithdrawalFeeUpdated` event indicating successful withdrawal fee update operation.

*`_val` uses 2 decimal precision, where 1% is represented as 100.*


```solidity
function setWithdrawalFee(
    uint256 _val
) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_val`|`uint256`|The new withdrawal fee value.|


### setLiquidatorBonus

Sets the liquidator bonus.

Requirements:
- `_val` must be smaller than `PRECISION` to avoid wrong computations.

Effects:
- Updates the `liquidatorBonus` state variable.
- Updates the `liquidatorBonus` state variable in the LiquidationManager Contract.

Emits:
- `SwapRouteLiquidatorBonusUpdated` event indicating successful liquidator bonus update operation.

*`_val` uses 3 decimals precision, where 1000 == 1%.*


```solidity
function setLiquidatorBonus(
    uint256 _val
) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_val`|`uint256`|The new value.|


### setSelfLiquidationFee

Sets the self-liquidation fee.

Requirements:
- `_val` must be smaller than `PRECISION` to avoid wrong computations.

Effects:
- Updates the `selfLiquidationFee` state variable.
- Updates the `selfLiquidationFee` state variable in the LiquidationManager Contract.

Emits:
- `SelfLiquidationFeeUpdated` event indicating successful self-liquidation fee update operation.

*`_val` uses 3 decimals precision, where 1000 == 1%.*


```solidity
function setSelfLiquidationFee(
    uint256 _val
) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_val`|`uint256`|The new value.|


### setFeeAddress

Sets the global fee address.

Requirements:
- `_val` must be different from previous `holdingManager` address.

Effects:
- Updates the `feeAddress` state variable.

Emits:
- `FeeAddressUpdated` event indicating successful setting of the global fee address.


```solidity
function setFeeAddress(
    address _val
) external override onlyOwner validAddress(_val);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_val`|`address`|The new fee address.|


### setReceiptTokenFactory

Sets the receipt token factory's address.

Requirements:
- `_val` must be different from previous `receiptTokenFactory` address.

Effects:
- Updates the `receiptTokenFactory` state variable.

Emits:
- `ReceiptTokenFactoryUpdated` event indicating successful setting of the `receiptTokenFactory` address.


```solidity
function setReceiptTokenFactory(
    address _factory
) external override onlyOwner validAddress(_factory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_factory`|`address`|Receipt token factory's address.|


### requestNewJUsdOracle

Registers jUSD's oracle change request.

Requirements:
- Contract must not be in active change.

Effects:
- Updates the the `_isActiveChange` state variable.
- Updates the the `_newOracle` state variable.
- Updates the the `_newOracleTimestamp` state variable.

Emits:
- `NewOracleRequested` event indicating successful jUSD's oracle change request.


```solidity
function requestNewJUsdOracle(
    address _oracle
) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oracle`|`address`|Liquidity gauge factory's address.|


### setJUsdOracle

Updates jUSD's oracle.

Requirements:
- Contract must be in active change.
- Timelock must expire.

Effects:
- Updates the the `jUsdOracle` state variable.
- Updates the the `_isActiveChange` state variable.
- Updates the the `_newOracle` state variable.
- Updates the the `_newOracleTimestamp` state variable.

Emits:
- `OracleUpdated` event indicating successful jUSD's oracle change.


```solidity
function setJUsdOracle() external override onlyOwner;
```

### setJUsdOracleData

Updates the jUSD's oracle data.

Requirements:
- `_newOracleData` must be different from previous `oracleData`.

Effects:
- Updates the `oracleData` state variable.

Emits:
- `OracleDataUpdated` event indicating successful update of the oracle Data.


```solidity
function setJUsdOracleData(
    bytes calldata _newOracleData
) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newOracleData`|`bytes`|New data used for jUSD's oracle data.|


### requestTimelockAmountChange

Registers timelock change request.

Requirements:
- Contract must not be in active change.
- `_oldTimelock` must be set zero.
- `_newVal` must be greater than zero.

Effects:
- Updates the the `_isActiveChange` state variable.
- Updates the the `_oldTimelock` state variable.
- Updates the the `_newTimelock` state variable.
- Updates the the `_newTimelockTimestamp` state variable.

Emits:
- `TimelockAmountUpdateRequested` event indicating successful timelock change request.


```solidity
function requestTimelockAmountChange(
    uint256 _newVal
) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newVal`|`uint256`|The new timelock value in seconds.|


### acceptTimelockAmountChange

Updates the timelock amount.

Requirements:
- Contract must be in active change.
- `_newTimelock` must be greater than zero.
- The old timelock must expire.

Effects:
- Updates the the `timelockAmount` state variable.
- Updates the the `_oldTimelock` state variable.
- Updates the the `_newTimelock` state variable.
- Updates the the `_newTimelockTimestamp` state variable.

Emits:
- `TimelockAmountUpdated` event indicating successful timelock amount change.


```solidity
function acceptTimelockAmountChange() external override onlyOwner;
```

### renounceOwnership

Override to avoid losing contract ownership.


```solidity
function renounceOwnership() public pure override;
```

### getJUsdExchangeRate

Returns the up to date exchange rate of the protocol's stablecoin jUSD.

Requirements:
- Oracle must have updated rate.
- Rate must be a non zero positive value.


```solidity
function getJUsdExchangeRate() external view override returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The current exchange rate.|


### validAddress

*Modifier to check if the address is valid (not zero address).*


```solidity
modifier validAddress(
    address _address
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_address`|`address`|being checked.|


### validAmount

*Modifier to check if the amount is valid (greater than zero).*


```solidity
modifier validAmount(
    uint256 _amount
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_amount`|`uint256`|being checked.|


