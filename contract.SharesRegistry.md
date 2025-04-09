# SharesRegistry
[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/7f86623c3d5145784ac85eac21c562ebde49c891/src/SharesRegistry.sol)

**Inherits:**
[ISharesRegistry](/src/interfaces/core/ISharesRegistry.sol/interface.ISharesRegistry.md), Ownable2Step

**Author:**
Hovooo (@hovooo), Cosmin Grigore (@gcosmintech).

Registers, manages and tracks assets used as collaterals within the Jigsaw Protocol.

**Note:**
security-contact: support@jigsaw.finance


## State Variables
### token
Returns the token address for which this registry was created.


```solidity
address public immutable override token;
```


### borrowed
Returns holding's borrowed amount.


```solidity
mapping(address holding => uint256 amount) public override borrowed;
```


### collateral
Returns holding's available collateral amount.


```solidity
mapping(address holding => uint256 amount) public override collateral;
```


### manager
/**

Contract that contains the address of the Manager Contract.


```solidity
IManager public override manager;
```


### config
Configuration parameters for the registry.

*Stores collateralization rate, liquidation threshold, and liquidator bonus.*


```solidity
RegistryConfig private config;
```


### minCR
Minimal collateralization rate acceptable for registry to avoid computational errors.

*20e3 means 20% LTV.*


```solidity
uint16 private immutable minCR = 20e3;
```


### maxLiquidationBuffer
Maximum liquidation buffer acceptable for registry to avoid computational errors.

*20e3 means 20% buffer.*


```solidity
uint16 private immutable maxLiquidationBuffer = 20e3;
```


### oracle
Oracle contract associated with this share registry.


```solidity
IOracle public override oracle;
```


### _newOracle

```solidity
address private _newOracle;
```


### _newOracleTimestamp

```solidity
uint256 private _newOracleTimestamp;
```


### oracleData
Extra oracle data if needed.


```solidity
bytes public override oracleData;
```


### _newOracleData

```solidity
bytes private _newOracleData;
```


### _newOracleDataTimestamp

```solidity
uint256 private _newOracleDataTimestamp;
```


### timelockAmount
Timelock amount in seconds for changing the oracle data.


```solidity
uint256 public override timelockAmount = 1 hours;
```


### _oldTimelock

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


### _isOracleActiveChange

```solidity
bool private _isOracleActiveChange = false;
```


### _isOracleDataActiveChange

```solidity
bool private _isOracleDataActiveChange = false;
```


### _isTimelockActiveChange

```solidity
bool private _isTimelockActiveChange = false;
```


## Functions
### constructor

Creates a SharesRegistry for a specific token.


```solidity
constructor(
    address _initialOwner,
    address _manager,
    address _token,
    address _oracle,
    bytes memory _oracleData,
    RegistryConfig memory _config
) Ownable(_initialOwner);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The initial owner of the contract.|
|`_manager`|`address`|Contract that holds all the necessary configs of the protocol.|
|`_token`|`address`|The address of the token contract, used as a collateral within this contract.|
|`_oracle`|`address`|The oracle used to retrieve price data for the `_token`.|
|`_oracleData`|`bytes`|Extra data for the oracle.|
|`_config`|`RegistryConfig`|Configuration parameters for the registry.|


### setBorrowed

Updates `_holding`'s borrowed amount.

Requirements:
- `msg.sender` must be the Stables Manager Contract.
- `_newVal` must be greater than or equal to the minimum debt amount.

Effects:
- Updates `borrowed` mapping.

Emits:
- `BorrowedSet` indicating holding's borrowed amount update operation.


```solidity
function setBorrowed(address _holding, uint256 _newVal) external override onlyStableManager;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|The address of the user's holding.|
|`_newVal`|`uint256`|The new borrowed amount.|


### registerCollateral

Registers collateral for user's `_holding`.

Requirements:
- `msg.sender` must be the Stables Manager Contract.

Effects:
- Updates `collateral` mapping.

Emits:
- `CollateralAdded` event indicating collateral addition operation.


```solidity
function registerCollateral(address _holding, uint256 _share) external override onlyStableManager;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|The address of the user's holding.|
|`_share`|`uint256`|The new collateral shares.|


### unregisterCollateral

Registers a collateral removal operation for user's `_holding`.

Requirements:
- `msg.sender` must be the Stables Manager Contract.

Effects:
- Updates `collateral` mapping.

Emits:
- `CollateralRemoved` event indicating collateral removal operation.


```solidity
function unregisterCollateral(address _holding, uint256 _share) external override onlyStableManager;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|The address of the user's holding.|
|`_share`|`uint256`|The new collateral shares.|


### updateConfig

Updates the registry configuration parameters.

Effects:
- Updates `config` state variable.

Emits:
- `ConfigUpdated` event indicating config update operation.


```solidity
function updateConfig(
    RegistryConfig memory _newConfig
) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newConfig`|`RegistryConfig`|The new configuration parameters.|


### requestNewOracle

Requests a change for the oracle address.

Requirements:
- Previous oracle change request must have expired or been accepted.
- No timelock or oracle data change requests should be active.
- `_oracle` must not be the zero address.

Effects:
- Updates `_isOracleActiveChange` state variable.
- Updates `_newOracle` state variable.
- Updates `_newOracleTimestamp` state variable.

Emits:
- `NewOracleRequested` event indicating new oracle request.


```solidity
function requestNewOracle(
    address _oracle
) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_oracle`|`address`|The new oracle address.|


### setOracle

Updates the oracle.

Requirements:
- Oracle change must have been requested and the timelock must have passed.

Effects:
- Updates `oracle` state variable.
- Updates `_isOracleActiveChange` state variable.
- Updates `_newOracle` state variable.
- Updates `_newOracleTimestamp` state variable.

Emits:
- `OracleUpdated` event indicating oracle update.


```solidity
function setOracle() external override onlyOwner;
```

### requestNewOracleData

Requests a change for oracle data.

Requirements:
- Previous oracle data change request must have expired or been accepted.
- No timelock or oracle change requests should be active.

Effects:
- Updates `_isOracleDataActiveChange` state variable.
- Updates `_newOracleData` state variable.
- Updates `_newOracleDataTimestamp` state variable.

Emits:
- `NewOracleDataRequested` event indicating new oracle data request.


```solidity
function requestNewOracleData(
    bytes calldata _data
) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_data`|`bytes`|The new oracle data.|


### setOracleData

Updates the oracle data.

Requirements:
- Oracle data change must have been requested and the timelock must have passed.

Effects:
- Updates `oracleData` state variable.
- Updates `_isOracleDataActiveChange` state variable.
- Updates `_newOracleData` state variable.
- Updates `_newOracleDataTimestamp` state variable.

Emits:
- `OracleDataUpdated` event indicating oracle data update.


```solidity
function setOracleData() external override onlyOwner;
```

### requestTimelockAmountChange

Requests a timelock update.

Requirements:
- `_newVal` must not be zero.
- Previous timelock change request must have expired or been accepted.
- No oracle or oracle data change requests should be active.

Effects:
- Updates `_isTimelockActiveChange` state variable.
- Updates `_oldTimelock` state variable.
- Updates `_newTimelock` state variable.
- Updates `_newTimelockTimestamp` state variable.

Emits:
- `TimelockAmountUpdateRequested` event indicating timelock change request.


```solidity
function requestTimelockAmountChange(
    uint256 _newVal
) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newVal`|`uint256`|The new value in seconds.|


### acceptTimelockAmountChange

Updates the timelock amount.

Requirements:
- Timelock change must have been requested and the timelock must have passed.
- The timelock for timelock change must have already expired.

Effects:
- Updates `timelockAmount` state variable.
- Updates `_oldTimelock` state variable.
- Updates `_newTimelock` state variable.
- Updates `_newTimelockTimestamp` state variable.

Emits:
- `TimelockAmountUpdated` event indicating timelock amount change operation.


```solidity
function acceptTimelockAmountChange() external override onlyOwner;
```

### getExchangeRate

Returns the up to date exchange rate of the `token`.

Requirements:
- Oracle must provide an updated rate.


```solidity
function getExchangeRate() external view override returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The updated exchange rate.|


### getConfig

Returns the configuration parameters for the registry.


```solidity
function getConfig() external view override returns (RegistryConfig memory);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`RegistryConfig`|The RegistryConfig struct containing the parameters.|


### _updateConfig

Updates the configuration parameters for the registry.


```solidity
function _updateConfig(
    RegistryConfig memory _config
) private;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_config`|`RegistryConfig`|The new configuration parameters.|


### onlyStableManager

Modifier to only allow access to a function by the Stables Manager Contract.


```solidity
modifier onlyStableManager();
```

