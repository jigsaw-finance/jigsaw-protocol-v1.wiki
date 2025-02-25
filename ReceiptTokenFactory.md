# ReceiptTokenFactory
[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/0664f10df7f268ee56ab5253f03a7153df5fccd5/src/ReceiptTokenFactory.sol)

**Inherits:**
[IReceiptTokenFactory](/src/interfaces/core/IReceiptTokenFactory.sol/interface.IReceiptTokenFactory.md), Ownable2Step

*This contract is used to create new instances of receipt tokens for strategies using the clone factory pattern.*


## State Variables
### referenceImplementation
Address of the reference implementation of the receipt token contract.


```solidity
address public referenceImplementation;
```


## Functions
### constructor

Creates a new ReceiptTokenFactory contract.

Sets the reference implementation address for the receipt token.


```solidity
constructor(address _initialOwner, address _referenceImplementation) Ownable(_initialOwner);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The initial owner of the contract.|
|`_referenceImplementation`|`address`||


### setReceiptTokenReferenceImplementation

Sets the reference implementation address for the receipt token.


```solidity
function setReceiptTokenReferenceImplementation(
    address _referenceImplementation
) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_referenceImplementation`|`address`|Address of the new reference implementation contract.|


### createReceiptToken

Creates a new receipt token by cloning the reference implementation.


```solidity
function createReceiptToken(
    string memory _name,
    string memory _symbol,
    address _minter,
    address _owner
) external override returns (address newReceiptTokenAddress);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_name`|`string`|Name of the new receipt token.|
|`_symbol`|`string`|Symbol of the new receipt token.|
|`_minter`|`address`|Address of the account that will have the minting rights.|
|`_owner`|`address`|Address of the owner of the new receipt token.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`newReceiptTokenAddress`|`address`|Address of the newly created receipt token.|


### renounceOwnership

*Renounce ownership override to avoid losing contract's ownership.*


```solidity
function renounceOwnership() public pure virtual override;
```

