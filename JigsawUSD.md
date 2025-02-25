# JigsawUSD
[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/0664f10df7f268ee56ab5253f03a7153df5fccd5/src/JigsawUSD.sol)

**Inherits:**
[IJigsawUSD](/src/interfaces/core/IJigsawUSD.sol/interface.IJigsawUSD.md), ERC20, Ownable2Step, ERC20Permit

This contract implements a stablecoin named Jigsaw USD.

*This contract inherits functionalities from `ERC20`, `Ownable2Step`, and `ERC20Permit`.
It has additional features such as minting and burning, and specific roles for the owner and the Stables Manager.*


## State Variables
### managerContainer
Contract that contains the address of the manager contract.


```solidity
IManagerContainer public immutable override managerContainer;
```


### mintLimit
Returns the max mint limit.


```solidity
uint256 public override mintLimit;
```


## Functions
### constructor

Creates the JigsawUSD Contract.


```solidity
constructor(
    address _initialOwner,
    address _managerContainer
) Ownable(_initialOwner) ERC20("Jigsaw USD", "jUSD") ERC20Permit("Jigsaw USD");
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The initial owner of the contract|
|`_managerContainer`|`address`|Contract that contains the address of the manager contract.|


### updateMintLimit

Sets the maximum mintable amount.

Requirements:
- Must be called by the contract owner.

Effects:
- Updates the `mintLimit` state variable.

Emits:
- `MintLimitUpdated` event indicating mint limit update operation.


```solidity
function updateMintLimit(
    uint256 _limit
) external override onlyOwner validAmount(_limit);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_limit`|`uint256`|The new mint limit.|


### mint

Mints tokens.

Requirements:
- Must be called by the Stables Manager Contract.
.

Effects:
- Mints the specified amount of tokens to the given address.


```solidity
function mint(address _to, uint256 _amount) external override onlyStablesManager validAmount(_amount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_to`|`address`|Address of the user receiving minted tokens.|
|`_amount`|`uint256`|The amount to be minted.|


### burn

Burns tokens from the `msg.sender`.

Requirements:
- Must be called by the token holder.

Effects:
- Burns the specified amount of tokens from the caller's balance.


```solidity
function burn(
    uint256 _amount
) external override validAmount(_amount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_amount`|`uint256`|The amount of tokens to be burnt.|


### burnFrom

Burns tokens from an address.

Requirements:
- Must be called by the Stables Manager Contract

Effects:
- Burns the specified amount of tokens from the specified address.


```solidity
function burnFrom(address _user, uint256 _amount) external override validAmount(_amount) onlyStablesManager;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_user`|`address`|The user to burn it from.|
|`_amount`|`uint256`|The amount of tokens to be burnt.|


### validAmount

Ensures that the value is greater than 0.


```solidity
modifier validAmount(
    uint256 _val
);
```

### onlyStablesManager

Ensures that the caller is the Stables Manager


```solidity
modifier onlyStablesManager();
```

