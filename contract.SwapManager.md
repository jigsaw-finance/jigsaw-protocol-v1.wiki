# SwapManager

[Git Source](https://github.com/jigsaw-finance/jigsaw-protocol-v1/blob/7f86623c3d5145784ac85eac21c562ebde49c891/src/SwapManager.sol)

**Inherits:**
[ISwapManager](/src/interfaces/core/ISwapManager.sol/interface.ISwapManager.md), Ownable2Step

**Author:**
Hovooo (@hovooo).

This contract implements Uniswap's exact output multihop swap, for more information please refer to
https://docs.uniswap.org/contracts/v3/guides/swaps/multihop-swaps.

_This contract inherits functionalities from `Ownable2Step`._

**Note:**
security-contact: support@jigsaw.finance

## State Variables

### swapRouter

Returns the address of the UniswapV3 Swap Router.

```solidity
address public override swapRouter;
```

### uniswapFactory

Returns the address of the UniswapV3 Factory.

```solidity
address public immutable override uniswapFactory;
```

### manager

Contract that contains all the necessary configs of the protocol.

```solidity
IManager public immutable override manager;
```

### POOL_INIT_CODE_HASH

Returns UniswapV3 pool initialization code hash used to deterministically compute the pool address.

```solidity
bytes32 internal constant POOL_INIT_CODE_HASH = 0xe34f199b19b2b4f47f68442619d555527d244f78a3297ea89325f843f87b8b54;
```

## Functions

### constructor

Creates a new SwapManager contract.

```solidity
constructor(
    address _initialOwner,
    address _uniswapFactory,
    address _swapRouter,
    address _manager
) Ownable(_initialOwner);
```

**Parameters**

| Name              | Type      | Description                                                       |
| ----------------- | --------- | ----------------------------------------------------------------- |
| `_initialOwner`   | `address` | The initial owner of the contract.                                |
| `_uniswapFactory` | `address` | the address of the UniswapV3 Factory.                             |
| `_swapRouter`     | `address` | the address of the UniswapV3 Swap Router.                         |
| `_manager`        | `address` | contract that contains all the necessary configs of the protocol. |

### swapExactOutputMultihop

Swaps a minimum possible amount of `_tokenIn` for a fixed amount of `tokenOut` via `_swapPath`.

Requirements:

- The jUSD UniswapV3 Pool must be valid.
- The caller must be Liquidation Manager Contract.

Effects:

- Approves and transfers `tokenIn` from the `_userHolding`.
- Approves UniswapV3 Router to transfer `tokenIn` from address(this) to perform the `exactOutput` swap.
- Executes the `exactOutput` swap
- Handles any excess tokens.

```solidity
function swapExactOutputMultihop(
    address _tokenIn,
    bytes calldata _swapPath,
    address _userHolding,
    uint256 _deadline,
    uint256 _amountOut,
    uint256 _amountInMaximum
) external override validPool(_swapPath, _amountOut) returns (uint256 amountIn);
```

**Parameters**

| Name               | Type      | Description                                                                               |
| ------------------ | --------- | ----------------------------------------------------------------------------------------- |
| `_tokenIn`         | `address` | The address of the inbound asset.                                                         |
| `_swapPath`        | `bytes`   | The optimal path for the multi-hop swap.                                                  |
| `_userHolding`     | `address` | The holding address associated with the user.                                             |
| `_deadline`        | `uint256` | The timestamp representing the latest time by which the swap operation must be completed. |
| `_amountOut`       | `uint256` | The desired amount of `tokenOut`.                                                         |
| `_amountInMaximum` | `uint256` | The maximum amount of `_tokenIn` to be swapped for the specified `_amountOut`.            |

**Returns**

| Name       | Type      | Description                                                                      |
| ---------- | --------- | -------------------------------------------------------------------------------- |
| `amountIn` | `uint256` | The amount of `_tokenIn` spent to receive the desired `amountOut` of `tokenOut`. |

### setSwapRouter

Updates the Swap Router address.

Requirements:

- The new `_swapRouter` address must be valid and different from the current one.

Effects:

- Updates the `swapRouter` state variable.

Emits:

- `SwapRouterUpdated` event indicating successful swap router update operation.

```solidity
function setSwapRouter(
    address _swapRouter
) external override onlyOwner validAddress(_swapRouter);
```

**Parameters**

| Name          | Type      | Description                |
| ------------- | --------- | -------------------------- |
| `_swapRouter` | `address` | Swap Router's new address. |

### renounceOwnership

Override to avoid losing contract ownership.

```solidity
function renounceOwnership() public pure override;
```

### \_getPool

Computes the pool address given the tokens of the pool and its fee.

```solidity
function _getPool(address tokenA, address tokenB, uint24 fee) private view returns (address);
```

**Parameters**

| Name     | Type      | Description                                            |
| -------- | --------- | ------------------------------------------------------ |
| `tokenA` | `address` | The address of the first token of the UniswapV3 Pool.  |
| `tokenB` | `address` | The address of the second token of the UniswapV3 Pool. |
| `fee`    | `uint24`  | The fee amount of the UniswapV3 Pool.                  |

### validAddress

Validates that the address is not zero.

```solidity
modifier validAddress(
    address _address
);
```

**Parameters**

| Name       | Type      | Description              |
| ---------- | --------- | ------------------------ |
| `_address` | `address` | The address to validate. |

### validPool

Validates that jUSD UniswapV3 Pool is valid for the swap.

Requirements:

- `_path` must be of correct length.
- jUSD UniswapV3 Pool specified in the `_path` has enough liquidity.

```solidity
modifier validPool(bytes calldata _path, uint256 _amount);
```
