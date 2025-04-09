# StablesManager
[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/7f86623c3d5145784ac85eac21c562ebde49c891/src/StablesManager.sol)

**Inherits:**
[IStablesManager](/src/interfaces/core/IStablesManager.sol/interface.IStablesManager.md), Ownable2Step, Pausable

**Author:**
Hovooo (@hovooo), Cosmin Grigore (@gcosmintech).

Manages operations with protocol's stablecoin and user's collateral.

*This contract inherits functionalities from `Ownable2Step`, `Pausable`.*

**Note:**
security-contact: support@jigsaw.finance


## State Variables
### totalBorrowed
Returns total borrowed jUSD amount using `token`.


```solidity
mapping(address token => uint256 borrowedAmount) public override totalBorrowed;
```


### shareRegistryInfo
Returns config info for each token.


```solidity
mapping(address token => ShareRegistryInfo info) public override shareRegistryInfo;
```


### jUSD
Returns protocol's stablecoin address.


```solidity
IJigsawUSD public immutable override jUSD;
```


### manager
Contract that contains all the necessary configs of the protocol.


```solidity
IManager public immutable override manager;
```


## Functions
### constructor

Creates a new StablesManager contract.


```solidity
constructor(address _initialOwner, address _manager, address _jUSD) Ownable(_initialOwner);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The initial owner of the contract.|
|`_manager`|`address`|Contract that holds all the necessary configs of the protocol.|
|`_jUSD`|`address`|The protocol's stablecoin address.|


### addCollateral

Registers new collateral.

Requirements:
- The caller must be allowed to perform this action directly. If user - use Holding Manager Contract.
- The `_token` must be whitelisted.
- The `_token`'s registry must be active.

Effects:
- Adds collateral for the holding.

Emits:
- `AddedCollateral` event indicating successful collateral addition operation.

*The amount will be transformed to shares.*


```solidity
function addCollateral(address _holding, address _token, uint256 _amount) external override whenNotPaused onlyAllowed;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|The holding for which collateral is added.|
|`_token`|`address`|Collateral token.|
|`_amount`|`uint256`|Amount of tokens to be added as collateral.|


### removeCollateral

Unregisters collateral.

Requirements:
- The contract must not be paused.
- The caller must be allowed to perform this action directly. If user - use Holding Manager Contract.
- The token's registry must be active.
- `_holding` must stay solvent after collateral removal.

Effects:
- Removes collateral for the holding.

Emits:
- `RemovedCollateral` event indicating successful collateral removal operation.


```solidity
function removeCollateral(
    address _holding,
    address _token,
    uint256 _amount
) external override onlyAllowed whenNotPaused;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|The holding for which collateral is removed.|
|`_token`|`address`|Collateral token.|
|`_amount`|`uint256`|Amount of collateral.|


### forceRemoveCollateral

Unregisters collateral.

Requirements:
- The caller must be the LiquidationManager.
- The token's registry must be active.

Effects:
- Force removes collateral from the `_holding` in case of liquidation, without checking if user is solvent after
collateral removal.

Emits:
- `RemovedCollateral` event indicating successful collateral removal operation.


```solidity
function forceRemoveCollateral(address _holding, address _token, uint256 _amount) external override whenNotPaused;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|The holding for which collateral is added.|
|`_token`|`address`|Collateral token.|
|`_amount`|`uint256`|Amount of collateral.|


### borrow

Mints stablecoin to the user.

Requirements:
- The caller must be allowed to perform this action directly. If user - use Holding Manager Contract.
- The token's registry must be active.
- `_amount` must be greater than zero.

Effects:
- Mints stablecoin based on the collateral amount.
- Updates the total borrowed jUSD amount for `_token`, used for borrowing.
- Updates `_holdings`'s borrowed amount in `token`'s registry contract.
- Ensures the holding remains solvent.

Emits:
- `Borrowed`.


```solidity
function borrow(
    address _holding,
    address _token,
    uint256 _amount,
    uint256 _minJUsdAmountOut,
    bool _mintDirectlyToUser
) external override onlyAllowed whenNotPaused returns (uint256 jUsdMintAmount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|The holding for which collateral is added.|
|`_token`|`address`|Collateral token.|
|`_amount`|`uint256`|The collateral amount equivalent for borrowed jUSD.|
|`_minJUsdAmountOut`|`uint256`|The minimum amount of jUSD that is expected to be received.|
|`_mintDirectlyToUser`|`bool`|If true, mints to user instead of holding.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`jUsdMintAmount`|`uint256`|The amount of jUSD minted.|


### repay

Repays debt.

Requirements:
- The caller must be allowed to perform this action directly. If user - use Holding Manager Contract.
- The token's registry must be active.
- The holding must have a positive borrowed amount.
- `_amount` must not exceed `holding`'s borrowed amount.
- `_amount` must be greater than zero.
- `_burnFrom` must not be the zero address.

Effects:
- Updates the total borrowed jUSD amount for `_token`, used for borrowing.
- Updates `_holdings`'s borrowed amount in `token`'s registry contract.
- Burns `_amount` jUSD tokens from `_burnFrom` address

Emits:
- `Repaid` event indicating successful repay operation.


```solidity
function repay(
    address _holding,
    address _token,
    uint256 _amount,
    address _burnFrom
) external override onlyAllowed whenNotPaused;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|The holding for which repay is performed.|
|`_token`|`address`|Collateral token.|
|`_amount`|`uint256`|The repaid jUSD amount.|
|`_burnFrom`|`address`|The address to burn from.|


### registerOrUpdateShareRegistry

Registers a share registry contract for a token.

Requirements:
- `_token` must not be the zero address.
- `_token` must match the token in the registry.

Effects:
- Adds or updates the share registry info for the token.

Emits:
- `RegistryAdded` if a new registry is added.
- `RegistryUpdated` if an existing registry is updated.


```solidity
function registerOrUpdateShareRegistry(address _registry, address _token, bool _active) external onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_registry`|`address`|Registry contract address.|
|`_token`|`address`|Token address.|
|`_active`|`bool`|Set it as active or inactive.|


### pause

Triggers stopped state.


```solidity
function pause() external override onlyOwner whenNotPaused;
```

### unpause

Returns to normal state.


```solidity
function unpause() external override onlyOwner whenPaused;
```

### renounceOwnership

Override to avoid losing contract ownership.


```solidity
function renounceOwnership() public pure override;
```

### isSolvent

Returns true if user is solvent for the specified token.

Requirements:
- `_holding` must not be the zero address.
- There must be registry for `_token`.

*The method reverts if block.timestamp - _maxTimeRange > exchangeRateUpdatedAt.*


```solidity
function isSolvent(address _token, address _holding) public view override returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|The token for which the check is done.|
|`_holding`|`address`|The user address.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|flag indicating whether `holding` is solvent.|


### isLiquidatable

Checks if a holding can be liquidated for a specific token.

Requirements:
- `_holding` must not be the zero address.
- There must be registry for `_token`.


```solidity
function isLiquidatable(address _token, address _holding) public view override returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|The token for which the check is done.|
|`_holding`|`address`|The user address.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|flag indicating whether `holding` is liquidatable.|


### getRatio

Computes the solvency ratio.

*Solvency ratio is calculated based on the used collateral type, its collateralization and exchange rates,
and `_holding`'s borrowed amount.*


```solidity
function getRatio(address _holding, ISharesRegistry registry, uint256 rate) public view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|The holding address to check for.|
|`registry`|`ISharesRegistry`|The Shares Registry Contract for the token.|
|`rate`|`uint256`|The rate to compute ratio for (either collateralization rate for `isSolvent` or liquidation threshold for `isLiquidatable`).|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The calculated solvency ratio.|


### _transformTo18Decimals

Transforms the provided amount based on its original decimals to fit into 18 decimals.


```solidity
function _transformTo18Decimals(uint256 _amount, uint256 _decimals) private pure returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_amount`|`uint256`|The amount to transform.|
|`_decimals`|`uint256`|The original number of decimals.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount adjusted to 18 decimals.|


### _getRegistry

Gets the Shares registry for a specific token.


```solidity
function _getRegistry(
    address _token
) private view returns (ISharesRegistry);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|address for which the registry is being fetched.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`ISharesRegistry`|The Shares Registry Contract.|


### _getHoldingManager

Gets the Holding Manager Contract.

*Returns the address of the Holding Manager Contract from the Manager Contract.*


```solidity
function _getHoldingManager() private view returns (IHoldingManager);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IHoldingManager`|The Holding Manager Contract.|


### onlyAllowed

Ensures the caller is allowed to perform the call.

The caller must either be:
- Holding Manager Contract, or
- Liquidation Manager Contract, or
- Strategy Manager Contract.


```solidity
modifier onlyAllowed();
```

