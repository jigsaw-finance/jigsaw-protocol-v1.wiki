# JigsawUSD
[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/7f86623c3d5145784ac85eac21c562ebde49c891/src/JigsawUSD.sol)

**Inherits:**
[IJigsawUSD](/src/interfaces/core/IJigsawUSD.sol/interface.IJigsawUSD.md), ERC20, Ownable2Step, ERC20Permit

This contract implements a stablecoin named Jigsaw USD.

*This contract inherits functionalities from `ERC20`, `Ownable2Step`, and `ERC20Permit`.
It has additional features such as minting and burning, and specific roles for the owner and the Stables Manager.*


## State Variables
### manager
Contract that contains all the necessary configs of the protocol.


```solidity
IManager public immutable override manager;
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
    address _manager
) Ownable(_initialOwner) ERC20("Jigsaw USD", "jUSD") ERC20Permit("Jigsaw USD");
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The initial owner of the contract|
|`_manager`|`address`|Contract that holds all the necessary configs of the protocol.|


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

