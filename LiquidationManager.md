# LiquidationManager
[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/0664f10df7f268ee56ab5253f03a7153df5fccd5/src/LiquidationManager.sol)

**Inherits:**
[ILiquidationManager](/src/interfaces/core/ILiquidationManager.sol/interface.ILiquidationManager.md), Ownable2Step, Pausable, ReentrancyGuard

**Author:**
Hovooo (@hovooo), Cosmin Grigore (@gcosmintech).

Manages the liquidation and self-liquidation processes.

*Self-liquidation enables solvent user to repay their stablecoin debt using their own collateral, freeing up
remaining collateral without attracting additional funds.*

*Liquidation is a process is initiated by a third party (liquidator) to liquidate  an insolvent user's
stablecoin debt. The liquidator uses their funds (stablecoin) in exchange for the user's collateral, plus a
liquidator's bonus.*

*This contract inherits functionalities from `Ownable2Step`, `Pausable`, `ReentrancyGuard.*

**Note:**
security-contact: support@jigsaw.finance


## State Variables
### managerContainer
contract that contains the address of the Manager Container.


```solidity
IManagerContainer public immutable override managerContainer;
```


### liquidatorBonus
returns the liquidator's bonus amount.


```solidity
uint256 public liquidatorBonus;
```


### selfLiquidationFee
returns the self-liquidation fee.


```solidity
uint256 public selfLiquidationFee;
```


### LIQUIDATION_PRECISION
utility variable used for preciser computations.


```solidity
uint256 public constant LIQUIDATION_PRECISION = 1e5;
```


## Functions
### constructor

Creates a new LiquidationManager contract.


```solidity
constructor(address _initialOwner, address _managerContainer) Ownable(_initialOwner);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The initial owner of the contract.|
|`_managerContainer`|`address`|Contract that contains the address of the manager contract.|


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

If there is insufficient collateral for the `_jUsdAmount` specified by the liquidator, the function
calculates the maximum possible jUsd amount to repay based on the user's available collateral.

Requirements:
- `_user` must have holding.
- `_user` must be insolvent.
- `msg.sender` must have jUSD.
- `_jUsdAmount` must be <= user's borrowed amount

Effects:
- Retrieves collateral from specified strategies if needed.
- Adjusts the liquidator bonus and ensures it is less than the total required collateral.
- Repays user's debt in the amount of `jUsdAmountRepaid`.
- Removes used `collateralUsed` from `holding`.
- Sends liquidator their bonus.
- Sends fees to `feeAddress`.

Emits:
- `Liquidated` event indicating liquidation.


```solidity
function liquidate(
    address _user,
    address _collateral,
    uint256 _jUsdAmount,
    LiquidateCalldata calldata _data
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
|`_user`|`address`|address whose holding is to be liquidated.|
|`_collateral`|`address`|token used for borrowing.|
|`_jUsdAmount`|`uint256`|to repay.|
|`_data`|`LiquidateCalldata`| for strategies to retrieve collateral from in case the Holding balance is not enough.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`collateralUsed`|`uint256`|The amount of collateral used for liquidation.|
|`jUsdAmountRepaid`|`uint256`|The amount of jUsd repaid.|


### setLiquidatorBonus

Sets a new value for the liquidator bonus.

*The value must be less than LIQUIDATION_PRECISION.*


```solidity
function setLiquidatorBonus(
    uint256 _val
) external override onlyAllowed;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_val`|`uint256`|The new value for the liquidator bonus.|


### setSelfLiquidationFee

Sets a new value for the self-liquidation fee.

*The value must be less than LIQUIDATION_PRECISION.*


```solidity
function setSelfLiquidationFee(
    uint256 _val
) external override onlyAllowed;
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


### _getManager

Utility function do get available Manager Contract.


```solidity
function _getManager() private view returns (IManager);
```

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

### onlyAllowed

Modifier to only allow access to a function by the contract manager.


```solidity
modifier onlyAllowed();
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


