# LiquidationManager
[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/7f86623c3d5145784ac85eac21c562ebde49c891/src/LiquidationManager.sol)

**Inherits:**
[ILiquidationManager](/src/interfaces/core/ILiquidationManager.sol/interface.ILiquidationManager.md), Ownable2Step, Pausable, ReentrancyGuard

**Author:**
Hovooo (@hovooo), Cosmin Grigore (@gcosmintech).

Manages the liquidation and self-liquidation processes.

*Self-liquidation enables solvent user to repay their stablecoin debt using their own collateral, freeing up
remaining collateral without attracting additional funds.*

*Liquidation is a process initiated by a third party (liquidator) to liquidate  an insolvent user's
stablecoin debt. The liquidator uses their funds (stablecoin) in exchange for the user's collateral, plus a
liquidator's bonus.*

*This contract inherits functionalities from `Ownable2Step`, `Pausable`, `ReentrancyGuard.*

**Note:**
security-contact: support@jigsaw.finance


## State Variables
### selfLiquidationFee
The self-liquidation fee.

*Uses 3 decimal precision, where 1% is represented as 1000.*

*8% is the default self-liquidation fee.*


```solidity
uint256 public override selfLiquidationFee = 8e3;
```


### MAX_SELF_LIQUIDATION_FEE
The max % amount the protocol gets when a self-liquidation operation happens.

*Uses 3 decimal precision, where 1% is represented as 1000.*

*10% is the max self-liquidation fee.*


```solidity
uint256 public constant override MAX_SELF_LIQUIDATION_FEE = 10e3;
```


### LIQUIDATION_PRECISION
utility variable used for preciser computations.


```solidity
uint256 public constant override LIQUIDATION_PRECISION = 1e5;
```


### manager
Contract that contains all the necessary configs of the protocol.


```solidity
IManager public override manager;
```


## Functions
### constructor

Creates a new LiquidationManager contract.


```solidity
constructor(address _initialOwner, address _manager) Ownable(_initialOwner);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The initial owner of the contract.|
|`_manager`|`address`|Contract that holds all the necessary configs of the protocol.|


### selfLiquidate

This function allows a user to self-liquidate by repaying their jUSD debt using their own collateral. The
function ensures the user is solvent, calculates the required collateral, handles collateral retrieval from
strategies if needed, and performs the necessary swaps and transfers.

Requirements:
- `msg.sender` must have holding.
- `msg.sender` must be solvent.
- There should be enough liquidity in jUSD pool.
- `_jUsdAmount` must be <= user's borrowed amount.

Effects:
- Retrieves collateral from specified strategies if needed.
- Swaps user's collateral to required `_jUsdAmount`.
- Sends fees to `feeAddress`.
- Repays user's debt in the amount of `jUsdAmountRepaid`.
- Removes used `collateralUsed` from `holding`.

Emits:
- `SelfLiquidated` event indicating self-liquidation.


```solidity
function selfLiquidate(
    address _collateral,
    uint256 _jUsdAmount,
    SwapParamsCalldata calldata _swapParams,
    StrategiesParamsCalldata calldata _strategiesParams
)
    external
    override
    nonReentrant
    whenNotPaused
    validAddress(_collateral)
    validAmount(_jUsdAmount)
    returns (uint256 collateralUsed, uint256 jUsdAmountRepaid);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_collateral`|`address`|address of the token used as collateral for borrowing.|
|`_jUsdAmount`|`uint256`|to repay.|
|`_swapParams`|`SwapParamsCalldata`|used for the swap operation: swap path, maximum input amount, and slippage percentage.|
|`_strategiesParams`|`StrategiesParamsCalldata`|data for strategies to retrieve collateral from.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`collateralUsed`|`uint256`|for self-liquidation.|
|`jUsdAmountRepaid`|`uint256`|amount repaid.|


### liquidate

Method used to liquidate stablecoin debt if a user is no longer solvent.

Requirements:
- `_user` must have holding.
- `_user` must be insolvent.
- `msg.sender` must have jUSD.
- `_jUsdAmount` must be <= user's borrowed amount

Effects:
- Retrieves collateral from specified strategies if needed.
- Sends the liquidator their bonus and underlying collateral.
- Repays user's debt in the amount of `_jUsdAmount`.
- Removes used `collateralUsed` from `holding`.

Emits:
- `Liquidated` event indicating liquidation.


```solidity
function liquidate(
    address _user,
    address _collateral,
    uint256 _jUsdAmount,
    uint256 _minCollateralReceive,
    LiquidateCalldata calldata _data
)
    external
    override
    nonReentrant
    whenNotPaused
    validAddress(_collateral)
    validAmount(_jUsdAmount)
    returns (uint256 collateralUsed);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_user`|`address`|address whose holding is to be liquidated.|
|`_collateral`|`address`|token used for borrowing.|
|`_jUsdAmount`|`uint256`|to repay.|
|`_minCollateralReceive`|`uint256`|amount of collateral the liquidator wants to get.|
|`_data`|`LiquidateCalldata`|for strategies to retrieve collateral from in case the Holding balance is not enough.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`collateralUsed`|`uint256`|The amount of collateral used for liquidation.|


### liquidateBadDebt

Method used to liquidate positions with bad debt (where collateral value is less than borrowed amount).

Requirements:
- Only owner can call this function.
- `_user` must have holding.
- Holding must have bad debt (collateral value < borrowed amount).
- All strategies associated with the holding must be provided.

Effects:
- Retrieves collateral from specified strategies.
- Repays user's total debt with jUSD from msg.sender.
- Removes all remaining collateral from holding.
- Transfers all remaining collateral to msg.sender.

Emits:
- `CollateralRetrieved` event for each strategy collateral is retrieved from.


```solidity
function liquidateBadDebt(
    address _user,
    address _collateral,
    LiquidateCalldata calldata _data
) external override nonReentrant whenNotPaused onlyOwner validAddress(_collateral);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_user`|`address`|Address whose holding is to be liquidated.|
|`_collateral`|`address`|Token used for borrowing.|
|`_data`|`LiquidateCalldata`|Struct containing arrays of strategies and their associated data for retrieving collateral.|


### setSelfLiquidationFee

Sets a new value for the self-liquidation fee.

*The value must be less than MAX_SELF_LIQUIDATION_FEE.*


```solidity
function setSelfLiquidationFee(
    uint256 _val
) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_val`|`uint256`|The new value for the self-liquidation fee.|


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

Renounce ownership override to avoid losing contract's ownership.


```solidity
function renounceOwnership() public pure override;
```

### _getCollateralForJUsd

This function calculates the amount of collateral needed to match a given jUSD amount based on the
provided exchange rate.


```solidity
function _getCollateralForJUsd(
    address _collateral,
    uint256 _jUsdAmount,
    uint256 _exchangeRate
) private view returns (uint256 totalCollateral);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_collateral`|`address`|address of the collateral token.|
|`_jUsdAmount`|`uint256`|amount of jUSD.|
|`_exchangeRate`|`uint256`|collateral to jUSD.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`totalCollateral`|`uint256`|The total amount of collateral required.|


### _retrieveCollateral

Method used to force withdraw from strategies. If `useHoldingBalance` is set to true
and the holding has enough balance, strategies are ignored.


```solidity
function _retrieveCollateral(
    address _token,
    address _holding,
    uint256 _amount,
    address[] memory _strategies,
    bytes[] memory _strategiesData,
    bool useHoldingBalance
) private returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|address to retrieve.|
|`_holding`|`address`|address from which to retrieve collateral.|
|`_amount`|`uint256`|of collateral to retrieve.|
|`_strategies`|`address[]`|array from which to retrieve collateral.|
|`_strategiesData`|`bytes[]`|array of data associated with each strategy.|
|`useHoldingBalance`|`bool`|boolean indicating whether to use the holding balance.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of collateral retrieved.|


### _getStablesManager

Utility function do get available StablesManager Contract.


```solidity
function _getStablesManager() private view returns (IStablesManager);
```

### _getHoldingManager

Utility function do get available HoldingManager Contract.


```solidity
function _getHoldingManager() private view returns (IHoldingManager);
```

### _getSwapManager

Utility function do get available SwapManager Contract.


```solidity
function _getSwapManager() private view returns (ISwapManager);
```

### _getStrategyManager

Utility function do get available StrategyManager Contract.


```solidity
function _getStrategyManager() private view returns (IStrategyManager);
```

### validAddress

Modifier to ensure that the provided address is valid (not the zero address).


```solidity
modifier validAddress(
    address _address
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_address`|`address`|The address to validate|


### validAmount

Modifier to ensure that the provided amount is valid (greater than zero).


```solidity
modifier validAmount(
    uint256 _amount
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_amount`|`uint256`|The amount to validate|


