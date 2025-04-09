# Holding

[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/7f86623c3d5145784ac85eac21c562ebde49c891/src/Holding.sol)

**Inherits:**
[IHolding](/src/interfaces/core/IHolding.sol/interface.IHolding.md), Initializable, ReentrancyGuard

**Author:**
Hovooo (@hovooo), Cosmin Grigore (@gcosmintech).

This contract is designed to manage the holding of tokens and allow operations like transferring tokens,
approving spenders, making generic calls, and minting Jigsaw Tokens. It is intended to be cloned and initialized to
ensure unique instances with specific managers.

_This contract inherits functionalities from `ReentrancyGuard` and `Initializable`._

**Note:**
security-contact: support@jigsaw.finance

## State Variables

### emergencyInvoker

The address of the emergency invoker.

```solidity
address public override emergencyInvoker;
```

### manager

Contract that contains all the necessary configs of the protocol.

```solidity
IManager public override manager;
```

## Functions

### constructor

_To prevent the implementation contract from being used, the \_disableInitializers function is invoked
in the constructor to automatically lock it when it is deployed._

```solidity
constructor();
```

### init

This function initializes the contract (instead of a constructor) to be cloned.

Requirements:

- The contract must not be already initialized.
- `_manager` must not be the zero address.

Effects:

- Sets `_initialized` to true.
- Sets `manager` to the provided `_manager` address.

```solidity
function init(
    address _manager
) public initializer;
```

**Parameters**

| Name       | Type      | Description                                                    |
| ---------- | --------- | -------------------------------------------------------------- |
| `_manager` | `address` | Contract that holds all the necessary configs of the protocol. |

### setEmergencyInvoker

Sets the emergency invoker address for this holding.

Requirements:

- The caller must be the owner of this holding.

Effects:

- Updates the emergency invoker address to the provided value.
- Emits an event to track the change for off-chain monitoring.

```solidity
function setEmergencyInvoker(
    address _emergencyInvoker
) external onlyUser;
```

**Parameters**

| Name                | Type      | Description                                  |
| ------------------- | --------- | -------------------------------------------- |
| `_emergencyInvoker` | `address` | The address to set as the emergency invoker. |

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

| Name            | Type      | Description                          |
| --------------- | --------- | ------------------------------------ |
| `_tokenAddress` | `address` | Token user to be spent.              |
| `_destination`  | `address` | Destination address of the approval. |
| `_amount`       | `uint256` | Withdrawal amount.                   |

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

| Name      | Type      | Description               |
| --------- | --------- | ------------------------- |
| `_token`  | `address` | Token address.            |
| `_to`     | `address` | Address to move token to. |
| `_amount` | `uint256` | Transfer amount.          |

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

| Name        | Type      | Description                                              |
| ----------- | --------- | -------------------------------------------------------- |
| `_contract` | `address` | The contract address for which the call will be invoked. |
| `_call`     | `bytes`   | Abi.encodeWithSignature data for the call.               |

**Returns**

| Name      | Type    | Description                           |
| --------- | ------- | ------------------------------------- |
| `success` | `bool`  | Indicates if the call was successful. |
| `result`  | `bytes` | The result returned by the call.      |

### emergencyGenericCall

Executes an emergency generic call on the specified contract.

Requirements:

- The caller must be the designated emergency invoker.
- The emergency invoker must be an allowed invoker in the Manager contract.
- Protected by nonReentrant modifier to prevent reentrancy attacks.

Effects:

- Makes a low-level call to the `_contract` with the provided `_call` data.
- Forwards any ETH value sent with the transaction.

```solidity
function emergencyGenericCall(
    address _contract,
    bytes calldata _call
) external payable onlyEmergencyInvoker nonReentrant returns (bool success, bytes memory result);
```

**Parameters**

| Name        | Type      | Description                                              |
| ----------- | --------- | -------------------------------------------------------- |
| `_contract` | `address` | The contract address for which the call will be invoked. |
| `_call`     | `bytes`   | Abi.encodeWithSignature data for the call.               |

**Returns**

| Name      | Type    | Description                           |
| --------- | ------- | ------------------------------------- |
| `success` | `bool`  | Indicates if the call was successful. |
| `result`  | `bytes` | The result returned by the call.      |

### onlyAllowed

```solidity
modifier onlyAllowed();
```

### onlyUser

```solidity
modifier onlyUser();
```

### onlyEmergencyInvoker

```solidity
modifier onlyEmergencyInvoker();
```
