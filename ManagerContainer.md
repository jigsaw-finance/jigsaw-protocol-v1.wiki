# ManagerContainer
[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/0664f10df7f268ee56ab5253f03a7153df5fccd5/src/ManagerContainer.sol)

**Inherits:**
[IManagerContainer](/src/interfaces/core/IManagerContainer.sol/interface.IManagerContainer.md), Ownable2Step

**Author:**
Hovooo (@hovooo), Cosmin Grigore (@gcosmintech).

This contract stores up-to-date address of the Manager Contract.

*This contract inherits functionalities from `Ownable2Step`.*

**Note:**
security-contact: support@jigsaw.finance


## State Variables
### manager
Returns the address of the Manager Contract.


```solidity
address public override manager;
```


## Functions
### constructor

Creates a new ManagerContainer Contract.


```solidity
constructor(address _initialOwner, address _manager) Ownable(_initialOwner);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The initial owner of the contract.|
|`_manager`|`address`|The address of the Manager Contract.|


### updateManager

Updates the Manager Contract's address.

Requirements:
- `_newManager` should be non zero address.
- `_newManager` should be different from old Manager address.

Effects:
- Updates the `manager` state variable.

Emits:
- `ManagerUpdated` event indicating successful Manager update operation.


```solidity
function updateManager(
    address _newManager
) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newManager`|`address`|The new address of the Manager contract.|


### renounceOwnership

Override to avoid losing contract ownership.


```solidity
function renounceOwnership() public pure override;
```

