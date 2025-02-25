# Holding
[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/0664f10df7f268ee56ab5253f03a7153df5fccd5/src/Holding.sol)

**Inherits:**
[IHolding](/src/interfaces/core/IHolding.sol/interface.IHolding.md), Initializable, ReentrancyGuard

**Author:**
Hovooo (@hovooo), Cosmin Grigore (@gcosmintech).

This contract is designed to manage the holding of tokens and allow operations like transferring tokens,
approving spenders, making generic calls, and minting Jigsaw Tokens. It is intended to be cloned and initialized to
ensure unique instances with specific managers.

*This contract inherits functionalities from `ReentrancyGuard` and `Initializable`.*

**Note:**
security-contact: support@jigsaw.finance


## State Variables
### managerContainer
Contract that contains the address of the manager contract.


```solidity
IManagerContainer public override managerContainer;
```


### _initialized
Indicates if the contract has been initialized.


```solidity
bool private _initialized;
```


## Functions
### constructor

*To prevent the implementation contract from being used, the _disableInitializers function is invoked
in the constructor to automatically lock it when it is deployed.*


```solidity
constructor();
```

### init

This function initializes the contract (instead of a constructor) to be cloned.

Requirements:
- The contract must not be already initialized.
- `_managerContainer` must not be the zero address.

Effects:
- Sets `_initialized` to true.
- Sets `managerContainer` to the provided `_managerContainer` address.


```solidity
function init(
    address _managerContainer
) public;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_managerContainer`|`address`|Contract that contains the address of the manager container contract.|


### approve

Approves an `_amount` of a specified token to be spent on behalf of the `msg.sender` by `_destination`.

Requirements:
- The caller must be allowed to make this call.

Effects:
- Safe approves the `_amount` of `_tokenAddress` to `_destination`.


```solidity
function approve(address _tokenAddress, address _destination, uint256 _amount) external override onlyAllowed;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_tokenAddress`|`address`|Token user to be spent.|
|`_destination`|`address`|Destination address of the approval.|
|`_amount`|`uint256`|Withdrawal amount.|


### transfer

Transfers `_token` from the holding contract to `_to` address.

Requirements:
- The caller must be allowed.

Effects:
- Safe transfers `_amount` of `_token` to `_to`.


```solidity
function transfer(address _token, address _to, uint256 _amount) external override nonReentrant onlyAllowed;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|Token address.|
|`_to`|`address`|Address to move token to.|
|`_amount`|`uint256`|Transfer amount.|


### genericCall

Executes generic call on the `contract`.

Requirements:
- The caller must be allowed.

Effects:
- Makes a low-level call to the `_contract` with the provided `_call` data.


```solidity
function genericCall(
    address _contract,
    bytes calldata _call
) external payable override nonReentrant onlyAllowed returns (bool success, bytes memory result);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_contract`|`address`|The contract address for which the call will be invoked.|
|`_call`|`bytes`|Abi.encodeWithSignature data for the call.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`success`|`bool`|Indicates if the call was successful.|
|`result`|`bytes`|The result returned by the call.|


### onlyAllowed


```solidity
modifier onlyAllowed();
```

