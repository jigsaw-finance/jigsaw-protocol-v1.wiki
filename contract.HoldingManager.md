# HoldingManager
[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/7f86623c3d5145784ac85eac21c562ebde49c891/src/HoldingManager.sol)

**Inherits:**
[IHoldingManager](/src/interfaces/core/IHoldingManager.sol/interface.IHoldingManager.md), Ownable2Step, Pausable, ReentrancyGuard

**Author:**
Hovooo (@hovooo), Cosmin Grigore (@gcosmintech).

Manages holding creation, management, and interaction for a more secure and dynamic flow.

*This contract inherits functionalities from `Ownable2Step`, `Pausable`, and `ReentrancyGuard`.*

**Note:**
security-contact: support@jigsaw.finance


## State Variables
### userHolding
Returns holding address associated with the user.


```solidity
mapping(address user => address holding) public override userHolding;
```


### holdingUser
Returns user address associated with the holding.


```solidity
mapping(address holding => address user) public override holdingUser;
```


### isHolding
Returns true if provided address is a holding within protocol.


```solidity
mapping(address holding => bool exists) public override isHolding;
```


### holdingImplementationReference
Returns the address of the holding implementation to be cloned from.


```solidity
address public immutable override holdingImplementationReference;
```


### manager
Contract that contains all the necessary configs of the protocol.


```solidity
IManager public immutable override manager;
```


### WETH
Returns the address of the WETH contract to save on `manager.WETH()` calls.


```solidity
address public immutable override WETH;
```


## Functions
### constructor

Creates a new HoldingManager Contract.


```solidity
constructor(address _initialOwner, address _manager) Ownable(_initialOwner);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The initial owner of the contract|
|`_manager`|`address`|Contract that holds all the necessary configs of the protocol.|


### createHolding

Creates holding for the msg.sender.

Requirements:
- `msg.sender` must not have a holding within the protocol, as only one holding is allowed per address.
- Must be called from an EOA or whitelisted contract.

Effects:
- Clones `holdingImplementationReference`.
- Updates `userHolding` and `holdingUser` mappings with newly deployed `newHoldingAddress`.
- Initiates the `newHolding`.

Emits:
- `HoldingCreated` event indicating successful Holding creation.


```solidity
function createHolding() external override nonReentrant whenNotPaused returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|The address of the new holding.|


### deposit

Deposits a whitelisted token into the Holding.

Requirements:
- `_token` must be a whitelisted token.
- `_amount` must be greater than zero.
- `msg.sender` must have a valid holding.


```solidity
function deposit(
    address _token,
    uint256 _amount
)
    external
    override
    validToken(_token)
    validAmount(_amount)
    validHolding(userHolding[msg.sender])
    nonReentrant
    whenNotPaused;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|Token's address.|
|`_amount`|`uint256`|Amount to deposit.|


### wrapAndDeposit

Wraps native coin and deposits WETH into the holding.

Requirements:
- WETH must be whitelisted within protocol.
- `msg.sender` must have a valid holding.

*This function must receive ETH in the transaction.*


```solidity
function wrapAndDeposit()
    external
    payable
    override
    validToken(WETH)
    validHolding(userHolding[msg.sender])
    nonReentrant
    whenNotPaused;
```

### withdraw

Withdraws a token from a Holding to a user.

Requirements:
- `_token` must be a valid address.
- `_amount` must be greater than zero.
- `msg.sender` must have a valid holding.

Effects:
- Withdraws the `_amount` of `_token` from the holding.
- Transfers the `_amount` of `_token` to `msg.sender`.
- Deducts any applicable fees.


```solidity
function withdraw(
    address _token,
    uint256 _amount
)
    external
    override
    validAddress(_token)
    validAmount(_amount)
    validHolding(userHolding[msg.sender])
    nonReentrant
    whenNotPaused;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|Token user wants to withdraw.|
|`_amount`|`uint256`|Withdrawal amount.|


### withdrawAndUnwrap

Withdraws WETH from holding and unwraps it before sending it to the user.

Requirements:
- `_amount` must be greater than zero.
- `msg.sender` must have a valid holding.
- The low level native coin transfers must succeed.

Effects
- Transfers WETH from Holding address to address(this).
- Unwraps the WETH into native coin.
- Withdraws the `_amount` of WETH from the holding.
- Deducts any applicable fees.
- Transfers the unwrapped amount to `msg.sender`.


```solidity
function withdrawAndUnwrap(
    uint256 _amount
) external override validAmount(_amount) validHolding(userHolding[msg.sender]) nonReentrant whenNotPaused;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_amount`|`uint256`|Withdrawal amount.|


### borrow

Borrows jUSD stablecoin to the user or to the holding contract.

Requirements:
- `msg.sender` must have a valid holding.

Effects:
- Calls borrow function on `Stables Manager` Contract resulting in minting stablecoin based on the `_amount` of
`_token` collateral.

Emits:
- `Borrowed` event indicating successful borrow operation.

*The _amount does not account for the collateralization ratio and is meant to represent collateral's amount
equivalent to jUSD's value the user wants to receive.*

*Ensure that the user will not become insolvent after borrowing before calling this function, as this
function will revert ("3009") if the supplied `_amount` does not adhere to the collateralization ratio set in
the registry for the specific collateral.*


```solidity
function borrow(
    address _token,
    uint256 _amount,
    uint256 _minJUsdAmountOut,
    bool _mintDirectlyToUser
) external override nonReentrant whenNotPaused validHolding(userHolding[msg.sender]) returns (uint256 jUsdMinted);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|Collateral token.|
|`_amount`|`uint256`|The collateral amount equivalent for borrowed jUSD.|
|`_minJUsdAmountOut`|`uint256`|The minimum amount of jUSD that is expected to be received.|
|`_mintDirectlyToUser`|`bool`|If true, mints to user instead of holding.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`jUsdMinted`|`uint256`|The amount of jUSD minted.|


### borrowMultiple

Borrows jUSD stablecoin to the user or to the holding contract using multiple collaterals.

Requirements:
- `msg.sender` must have a valid holding.
- `_data` must contain at least one entry.

Effects:
- Mints jUSD stablecoin for each entry in `_data` based on the collateral amounts.

Emits:
- `Borrowed` event for each entry indicating successful borrow operation.
- `BorrowedMultiple` event indicating successful multiple borrow operation.

*This function will fail if any `amount` supplied in the `_data` does not adhere to the collateralization
ratio set in the registry for the specific collateral. For instance, if the collateralization ratio is 200%, the
maximum `_amount` that can be used to borrow is half of the user's free collateral, otherwise the user's holding
will become insolvent after borrowing.*


```solidity
function borrowMultiple(
    BorrowData[] calldata _data,
    bool _mintDirectlyToUser
) external override validHolding(userHolding[msg.sender]) nonReentrant whenNotPaused returns (uint256[] memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_data`|`BorrowData[]`|Struct containing data for each collateral type.|
|`_mintDirectlyToUser`|`bool`|If true, mints to user instead of holding.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256[]`|The amount of jUSD minted for each collateral type.|


### repay

Repays jUSD stablecoin debt from the user's or to the holding's address and frees up the locked
collateral.

Requirements:
- `msg.sender` must have a valid holding.

Effects:
- Repays `_amount` jUSD stablecoin.

Emits:
- `Repaid` event indicating successful debt repayment operation.


```solidity
function repay(
    address _token,
    uint256 _amount,
    bool _repayFromUser
) external override nonReentrant whenNotPaused validHolding(userHolding[msg.sender]);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|Collateral token.|
|`_amount`|`uint256`|The repaid amount.|
|`_repayFromUser`|`bool`|If true, Stables Manager will burn jUSD from the msg.sender, otherwise user's holding.|


### repayMultiple

Repays multiple jUSD stablecoin debts from the user's or to the holding's address and frees up the locked
collateral assets.

Requirements:
- `msg.sender` must have a valid holding.
- `_data` must contain at least one entry.

Effects:
- Repays stablecoin for each entry in `_data.

Emits:
- `Repaid` event indicating successful debt repayment operation.
- `RepaidMultiple` event indicating successful multiple repayment operation.


```solidity
function repayMultiple(
    RepayData[] calldata _data,
    bool _repayFromUser
) external override validHolding(userHolding[msg.sender]) nonReentrant whenNotPaused;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_data`|`RepayData[]`|Struct containing data for each collateral type.|
|`_repayFromUser`|`bool`|If true, it will burn from user's wallet, otherwise from user's holding.|


### receive

Allows the contract to accept incoming Ether transfers.

Emits:
- `Received` event to log the sender's address and the amount received.

*This function is executed when the contract receives Ether with no data in the transaction.*

*Only allows transfers from the WETH contract.*


```solidity
receive() external payable;
```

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

*Renounce ownership override to avoid losing contract's ownership.*


```solidity
function renounceOwnership() public pure override;
```

### _getStablesManager

Returns the stables manager contract.


```solidity
function _getStablesManager() private view returns (IStablesManager);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IStablesManager`|The IStablesManager instance.|


### _wrap

Wraps native coin.

Requirements:
- The transaction must include ETH.
- The amount of ETH sent must be greater than zero.

Effects:
- Converts the sent ETH to WETH.

Emits:
- `NativeCoinWrapped` event indicating successful native coin's wrapping.


```solidity
function _wrap() private;
```

### _unwrap

Unwraps WETH.

Requirements:
- The contract must have enough WETH to unwrap the specified amount.

Effects:
- Converts the specified amount of WETH to ETH.

Emits:
- `NativeCoinUnwrapped` event indicating successful WETH's  unwrapping.


```solidity
function _unwrap(
    uint256 _amount
) private;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_amount`|`uint256`|The amount of WETH to unwrap.|


### _deposit

Deposits a specified amount of a token into the holding.

Requirements:
- `_from` must have approved the contract to spend `_amount` of `_token`.

Effects:
- Transfers `_amount` of `_token` from `_from` to the holding.
- Adds `_amount` of `_token` to the collateral in the Stables Manager Contract.

Emits:
- `Deposit` event indicating successful deposit operation.


```solidity
function _deposit(address _from, address _token, uint256 _amount) private;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_from`|`address`|The address from which the token is transferred.|
|`_token`|`address`|The token address.|
|`_amount`|`uint256`|The amount to deposit.|


### _withdraw

Withdraws a specified amount of a token from the holding.

Requirements:
- The `_token` must be withdrawable.
-The holding must remain solvent after withdrawal if the `_token` is used as a collateral.

Effects:
- Removes `_amount` of `_token` from the collateral in the Stables Manager Contract if the `_token` is used as a
collateral.
- Calculates any applicable withdrawal fee.

Emits:
- `Withdrawal` event indicating successful withdrawal operation.


```solidity
function _withdraw(address _token, uint256 _amount) private returns (uint256, uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|The token address.|
|`_amount`|`uint256`|The amount to withdraw.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The available amount to be withdrawn and the withdrawal fee amount.|
|`<none>`|`uint256`||


### validAddress

Validates that the address is not zero.


```solidity
modifier validAddress(
    address _address
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_address`|`address`|The address to validate.|


### validHolding

Validates that the holding exists.


```solidity
modifier validHolding(
    address _holding
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|The address of the holding.|


### validAmount

Validates that the amount is greater than zero.


```solidity
modifier validAmount(
    uint256 _amount
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_amount`|`uint256`|The amount to validate.|


### validToken

Validates that the token is whitelisted.


```solidity
modifier validToken(
    address _token
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|The address of the token.|


