# StrategyManager
[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/7f86623c3d5145784ac85eac21c562ebde49c891/src/StrategyManager.sol)

**Inherits:**
[IStrategyManager](/src/interfaces/core/IStrategyManager.sol/interface.IStrategyManager.md), Ownable2Step, ReentrancyGuard, Pausable

**Author:**
Hovooo (@hovooo), Cosmin Grigore (@gcosmintech).

Manages investments of the user's assets into the whitelisted strategies to generate applicable revenue.

*This contract inherits functionalities from  `Ownable2Step`, `ReentrancyGuard`, and `Pausable`.*

**Note:**
security-contact: support@jigsaw.finance


## State Variables
### strategyInfo
Returns whitelisted Strategies' info.


```solidity
mapping(address strategy => StrategyInfo info) public override strategyInfo;
```


### holdingToStrategy
Stores the strategies holding has invested in.


```solidity
mapping(address holding => EnumerableSet.AddressSet strategies) private holdingToStrategy;
```


### manager
Contract that contains all the necessary configs of the protocol.


```solidity
IManager public immutable override manager;
```


## Functions
### constructor

Creates a new StrategyManager contract.


```solidity
constructor(address _initialOwner, address _manager) Ownable(_initialOwner);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The initial owner of the contract.|
|`_manager`|`address`|Contract that holds all the necessary configs of the protocol.|


### invest

Invests `_token` into `_strategy`.

Requirements:
- Strategy must be whitelisted.
- Amount must be non-zero.
- Token specified for investment must be whitelisted.
- Msg.sender must have holding.

Effects:
- Performs investment to the specified `_strategy`.
- Deposits holding's collateral to the specified `_strategy`.
- Adds `_strategy` used for investment to the holdingToStrategy data structure.

Emits:
- Invested event indicating successful investment operation.


```solidity
function invest(
    address _token,
    address _strategy,
    uint256 _amount,
    uint256 _minSharesAmountOut,
    bytes calldata _data
)
    external
    override
    validStrategy(_strategy)
    validAmount(_amount)
    validToken(_token)
    whenNotPaused
    nonReentrant
    returns (uint256 tokenOutAmount, uint256 tokenInAmount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|address.|
|`_strategy`|`address`|address.|
|`_amount`|`uint256`|to be invested.|
|`_minSharesAmountOut`|`uint256`|minimum amount of shares to receive.|
|`_data`|`bytes`|needed by each individual strategy.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tokenOutAmount`|`uint256`|receipt tokens amount.|
|`tokenInAmount`|`uint256`|tokenIn amount.|


### moveInvestment

Claims investment from one strategy and invests it into another.

Requirements:
- The `strategyTo` must be valid and active.
- The `strategyFrom` and `strategyTo` must be different.
- Msg.sender must have a holding.

Effects:
- Claims the investment from `strategyFrom`.
- Invests the claimed amount into `strategyTo`.

Emits:
- InvestmentMoved event indicating successful investment movement operation.

*Some strategies won't give back any receipt tokens; in this case 'tokenOutAmount' will be 0.*

*'tokenInAmount' will be equal to '_amount' in case the '_asset' is the same as strategy 'tokenIn()'.*


```solidity
function moveInvestment(
    address _token,
    MoveInvestmentData calldata _data
)
    external
    override
    validStrategy(_data.strategyFrom)
    validStrategy(_data.strategyTo)
    nonReentrant
    whenNotPaused
    returns (uint256 tokenOutAmount, uint256 tokenInAmount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|The address of the token.|
|`_data`|`MoveInvestmentData`|The MoveInvestmentData object containing strategy and amount details.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tokenOutAmount`|`uint256`|The amount of receipt tokens returned.|
|`tokenInAmount`|`uint256`|The amount of tokens invested in the new strategy.|


### claimInvestment

Claims a strategy investment.

Requirements:
- The `_strategy` must be valid.
- Msg.sender must be allowed to execute the call.
- `_shares` must be of valid amount.
- Specified `_holding` must exist within protocol.

Effects:
- Withdraws investment from `_strategy`.
- Updates `holdingToStrategy` if needed.

Emits:
- StrategyClaim event indicating successful claim operation.

*Withdraws investment from a strategy.*

*Some strategies will allow only the tokenIn to be withdrawn.*

*'AssetAmount' will be equal to 'tokenInAmount' in case the '_asset' is the same as strategy 'tokenIn()'.*


```solidity
function claimInvestment(
    address _holding,
    address _token,
    address _strategy,
    uint256 _shares,
    bytes calldata _data
)
    external
    override
    validStrategy(_strategy)
    onlyAllowed(_holding)
    validAmount(_shares)
    nonReentrant
    whenNotPaused
    returns (uint256 withdrawnAmount, uint256 initialInvestment, int256 yield, uint256 fee);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|holding's address.|
|`_token`|`address`|address to be received.|
|`_strategy`|`address`|strategy to invest into.|
|`_shares`|`uint256`|shares amount.|
|`_data`|`bytes`|extra data.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`withdrawnAmount`|`uint256`|returned asset amount obtained from the operation.|
|`initialInvestment`|`uint256`|returned token in amount.|
|`yield`|`int256`|The yield amount (positive for profit, negative for loss)|
|`fee`|`uint256`|The amount of fee charged by the strategy|


### claimRewards

Claims rewards from strategy.

Requirements:
- The `_strategy` must be valid.
- Msg.sender must have valid holding within protocol.

Effects:
- Claims rewards from strategies.
- Adds accrued rewards as a collateral for holding.


```solidity
function claimRewards(
    address _strategy,
    bytes calldata _data
)
    external
    override
    validStrategy(_strategy)
    nonReentrant
    whenNotPaused
    returns (uint256[] memory rewards, address[] memory tokens);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_strategy`|`address`|strategy to invest into.|
|`_data`|`bytes`|extra data.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rewards`|`uint256[]`|reward amounts.|
|`tokens`|`address[]`|reward tokens.|


### addStrategy

Adds a new strategy to the whitelist.


```solidity
function addStrategy(
    address _strategy
) public override onlyOwner validAddress(_strategy);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_strategy`|`address`|strategy's address.|


### updateStrategy

Updates an existing strategy info.


```solidity
function updateStrategy(
    address _strategy,
    StrategyInfo calldata _info
) external override onlyOwner validStrategy(_strategy);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_strategy`|`address`|strategy's address.|
|`_info`|`StrategyInfo`|info.|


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

### getHoldingToStrategy

Returns all the strategies holding has invested in.

*Should be only called off-chain as can be high gas consuming.*


```solidity
function getHoldingToStrategy(
    address _holding
) external view returns (address[] memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|address for which the strategies are requested.|


### getHoldingToStrategyLength

Returns the number of strategies the holding has invested in.


```solidity
function getHoldingToStrategyLength(
    address _holding
) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|address for which the strategy count is requested.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|uint256 The number of strategies the holding has invested in.|


### _accrueRewards

Accrues rewards for a specific token and amount to a holding address.

Effects:
- Adds collateral to the holding if the amount is greater than 0 and the share registry address is not zero.

Emits:
- CollateralAdjusted event indicating successful collateral adjustment operation.


```solidity
function _accrueRewards(address _token, uint256 _amount, address _holding) private;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|address for which rewards are being accrued.|
|`_amount`|`uint256`|of the token to accrue as rewards.|
|`_holding`|`address`|address to which the rewards are accrued.|


### _invest

Invests a specified amount of a token from a holding into a strategy.

Effects:
- Deposits the specified amount of the token into the given strategy.
- Updates the holding's invested strategies set.


```solidity
function _invest(
    address _holding,
    address _token,
    address _strategy,
    uint256 _amount,
    uint256 _minSharesAmountOut,
    bytes calldata _data
) private returns (uint256 tokenOutAmount, uint256 tokenInAmount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|address from which the investment is made.|
|`_token`|`address`|address to be invested.|
|`_strategy`|`address`|address into which the token is invested.|
|`_amount`|`uint256`|token to invest.|
|`_minSharesAmountOut`|`uint256`|minimum amount of shares to receive.|
|`_data`|`bytes`|required by the strategy's deposit function.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tokenOutAmount`|`uint256`|The amount of tokens received from the strategy.|
|`tokenInAmount`|`uint256`|The amount of tokens invested into the strategy.|


### _claimInvestment

Withdraws invested amount from a strategy.

Effects:
- Withdraws investment from `_strategy`.
- Removes strategy from holding's invested strategies set if `remainingShares` == 0.


```solidity
function _claimInvestment(
    address _holding,
    address _token,
    address _strategy,
    uint256 _shares,
    bytes calldata _data
) private returns (uint256, uint256, int256, uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|address from which the investment is being claimed.|
|`_token`|`address`|address to be withdrawn from the strategy.|
|`_strategy`|`address`|address from which the investment is being claimed.|
|`_shares`|`uint256`|number to be withdrawn from the strategy.|
|`_data`|`bytes`|data required by the strategy's withdraw function.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|assetResult The amount of the asset withdrawn from the strategy.|
|`<none>`|`uint256`|tokenInResult The amount of tokens received in exchange for the withdrawn asset.|
|`<none>`|`int256`||
|`<none>`|`uint256`||


### _checkReceiptTokenAvailability

Checks the availability of receipt tokens in the holding.

Requirements:
- Holding must have enough receipt tokens for the specified number of shares.


```solidity
function _checkReceiptTokenAvailability(IStrategy _strategy, uint256 _shares, address _holding) private view;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_strategy`|`IStrategy`|contract's instance.|
|`_shares`|`uint256`|number being checked for receipt token availability.|
|`_holding`|`address`|address for which the receipt token availability is being checked.|


### _getHoldingManager

Retrieves the instance of the Holding Manager contract.


```solidity
function _getHoldingManager() private view returns (IHoldingManager);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IHoldingManager`|IHoldingManager contract's instance.|


### _getStablesManager

Retrieves the instance of the Stables Manager contract.


```solidity
function _getStablesManager() private view returns (IStablesManager);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IStablesManager`|IStablesManager contract's instance.|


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


### validStrategy

*Modifier to check if the strategy address is valid (whitelisted).*


```solidity
modifier validStrategy(
    address _strategy
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_strategy`|`address`|address being checked.|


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


### onlyAllowed

*Modifier to check if the sender is allowed to perform the action.*


```solidity
modifier onlyAllowed(
    address _holding
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|address being accessed.|


### validToken

*Modifier to check if the token is valid (whitelisted).*


```solidity
modifier validToken(
    address _token
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|address being checked.|


