# ReceiptToken
[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/7f86623c3d5145784ac85eac21c562ebde49c891/src/ReceiptToken.sol)

**Inherits:**
[IReceiptToken](/src/interfaces/core/IReceiptToken.sol/interface.IReceiptToken.md), ERC20Upgradeable, OwnableUpgradeable, ReentrancyGuardUpgradeable

**Author:**
Hovooo (@hovooo).

*Token minted when users invest into strategies based on Curve LP Token.*

*This contract inherits functionalities from `OwnableUpgradeable` and `ReentrancyGuardUpgradeable`.*

**Note:**
security-contact: support@jigsaw.finance


## State Variables
### minter

```solidity
address public minter;
```


## Functions
### constructor

*To prevent the implementation contract from being used, the _disableInitializers function is invoked
in the constructor to automatically lock it when it is deployed.*


```solidity
constructor();
```

### initialize

This function initializes the contract (instead of a constructor) to be cloned.

Requirements:
- Sets the owner of the contract.
- The contract must not be already initialized.
- The `__minter` must not be the zero address.

Effects:
- Updates `_name`, `_symbol`, `minter` state variables.
- Stores `__owner` as owner.


```solidity
function initialize(
    string memory __name,
    string memory __symbol,
    address __minter,
    address __owner
) external override initializer;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`__name`|`string`|Receipt token name.|
|`__symbol`|`string`|Receipt token symbol.|
|`__minter`|`address`|Receipt token minter.|
|`__owner`|`address`|Receipt token owner.|


### mint

Mints receipt tokens.

Requirements:
- Must be called by the Minter or Owner of the Contract.

Effects:
- Mints the specified amount of tokens to the given address.


```solidity
function mint(address _user, uint256 _amount) external override nonReentrant onlyMinterOrOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_user`|`address`|Address of the user receiving minted tokens.|
|`_amount`|`uint256`|The amount to be minted.|


### burnFrom

Burns tokens from an address.

Requirements:
- Must be called by the Minter or Owner of the Contract.

Effects:
- Burns the specified amount of tokens from the specified address.


```solidity
function burnFrom(address _user, uint256 _amount) external override nonReentrant onlyMinterOrOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_user`|`address`|The user to burn it from.|
|`_amount`|`uint256`|The amount of tokens to be burnt.|


### setMinter

Sets minter.

Requirements:
- Must be called by the Minter or Owner of the Contract.
- The `_minter` must be different from `minter`.

Effects:
- Updates minter state variable.

Emits:
- `MinterUpdated` event indicating minter update operation.


```solidity
function setMinter(
    address _minter
) external override nonReentrant onlyMinterOrOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_minter`|`address`|The user to burn it from.|


### renounceOwnership

*Renounce ownership override to avoid losing contract's ownership.*


```solidity
function renounceOwnership() public pure override;
```

### onlyMinterOrOwner


```solidity
modifier onlyMinterOrOwner();
```

