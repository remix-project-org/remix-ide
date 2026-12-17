---
myst:
  html_meta:
    "description": "Test smart contracts against Monad's execution rules in Remix IDE with the Monad VM, a local in-browser sandbox that supports Monad hardforks, MON balances, and native staking."
    "keywords": "monad, monad vm, mon, monad staking, monad hardfork, remix vm, deploy and run, remix ide"
---

# Monad VM

Monad runs Ethereum smart contracts, but not exactly the way Ethereum does. It charges gas differently, allows much larger contracts, prices storage by page on newer hardforks, and has a native staking system. A contract that works on Ethereum can behave differently on Monad, so it's worth testing under Monad's rules before you deploy.

The Monad VM lets you do that in Remix. Like the {doc}`Remix VM </run>`, it is a local blockchain that runs in your browser, but it follows Monad's execution rules instead of Ethereum's. You get funded test accounts, transactions run instantly without approval, and nothing is sent to a real network, so you can deploy, break things, and reset as often as you like.

This guide walks you through setting up the Monad VM, deploying a contract, and seeing where Monad behaves differently from Ethereum. It then covers how to choose a hardfork and how to test staking.

## Set up the Monad VM

Open **Deploy & Run** and select **Monad VM** from the **Environment** dropdown. In the dropdown next to it, pick the Monad hardfork to run. **Monad Ten** is selected by default, and you can switch to **Monad Nine**, **Monad Eight**, or **Monad Next (experimental)** at any time.

![Monad VM hardfork dropdown in Deploy and Run](images/monad/monad-vm-hardforks.png)

Your accounts now hold MON instead of ETH, and each one starts with 100 MON. The VM uses chain ID 143, the same chain ID as the main Monad network, so contracts and signatures that check the chain ID behave as they would on Monad. All transactions still run only in your browser.

## Deploy a contract

You compile and deploy contracts on the Monad VM the same way you do on the Remix VM, with no special compiler settings.

To try it, open **1_Storage.sol** from the Basic Workspace template, compile it, and click **Deploy**. The contract appears under **Deployed Contracts** with a badge that shows the hardfork it was deployed to, such as **Monad VM (Ten)**. The terminal shows the transaction, with its value in MON.

![A contract deployed to the Monad VM](images/monad/monad-vm-deployed-contract.png)

Keep this contract open. The next section uses it to show one of the biggest differences between Monad and Ethereum.

## See how Monad charges gas

On Ethereum, a transaction pays only for the gas it uses, and the rest of its gas limit is refunded. On Monad, a transaction pays for its full gas limit, whether it uses that gas or not.

You can see this with the Storage contract you just deployed:

1. Note your account's balance at the top of Deploy & Run.
2. In the deployed contract, click **auto** next to **Gas limit** to switch to a custom limit, and enter `10000000`.
3. Enter a number in the **store** field and click **Transact**.

The `store` call uses about 25,000 gas, but the balance drops by the cost of all 10,000,000. At the VM's gas price of 1 gwei, that's 0.01 MON for a call that needs a small fraction of it.

![Deploy and Run with a custom gas limit of 10000000](images/monad/monad-vm-custom-gas-limit.png)

Click **custom** to switch the gas limit back to **auto** when you're done. Remix then estimates a limit close to what each transaction needs, so you don't overpay. When you write scripts or frontends for Monad, set gas limits close to the real usage for the same reason.

Monad also prices cold account access and cold storage access differently from Ethereum. Don't expect the same contract to show the same gas costs on the Remix VM and the Monad VM.

## Choose a hardfork

Each Monad hardfork keeps the rules of the one before it and adds new ones. Pick the hardfork that matches the network you plan to deploy to. **Monad Next** contains changes that aren't on a live network yet, and its features may change.

| Feature | Eight | Nine | Ten | Next |
| --- | --- | --- | --- | --- |
| Monad gas pricing and 128 KiB contract size limit | Yes | Yes | Yes | Yes |
| Native staking at `0x1000` | Yes | Yes | Yes | Yes |
| 8 MiB memory limit shared across call frames | No | Yes | Yes | Yes |
| `dippedIntoReserve()` at `0x1001` | No | Yes | Yes | Yes |
| Page-based storage access (MIP-8) | No | No | Yes | Yes |
| `CALLSTACKDEPTH` and `CALLERN` instructions | No | No | No | Yes |

Remix saves the state of each hardfork separately, so switching hardforks gives you a different set of deployed contracts. The rest of this section explains what these rules mean for your contracts. For the full definition of each hardfork, see the [Monad hardfork specs](https://github.com/category-labs/monad-alloy-evm2/blob/bd31008754ef1882cfb44056fba2f39e5b1be60a/crates/monad-evm2/src/spec.rs).

### Larger contracts, shared memory

On every Monad hardfork, a deployed contract can be up to 128 KiB of bytecode, compared with 24 KiB on Ethereum. A contract that is too large to deploy on Ethereum can still deploy on Monad.

From Monad Nine onward, a transaction also has a memory limit: all of its call frames share 8 MiB. A transaction that makes deep or memory-heavy calls can hit this limit on Monad even though it runs on Ethereum.

### Storage pages

On Monad Ten and Next, storage is accessed in pages, as defined in MIP-8. A page is 128 consecutive storage slots. When a transaction first reads or writes a slot, the whole page that holds it becomes warm, so any other slot on that page costs the warm price for the rest of the transaction.

This makes storage layout matter more. Solidity stores state variables in consecutive slots, in the order you declare them, so variables declared next to each other usually share a page and are cheaper to read together on Ten and Next. Mapping values are stored at hashed slots spread across the whole storage space, so they rarely share a page. To see the effect on your own contract, deploy it on Monad Nine and Monad Ten and compare the gas used by the same calls.

### Delegated accounts

If you delegate an account to a contract with EIP-7702, Monad requires the account to keep a reserve of 10 MON, and it restricts how the account can use `CREATE` and `CREATE2`. From Monad Nine onward, a contract can call `dippedIntoReserve()` at `0x1001` to check whether the current transaction has spent into that reserve.

To delegate an account in Remix, open the menu next to the account in Deploy & Run, choose **Authorize delegation**, and enter the address of a contract deployed on the same hardfork.

![Account menu with Authorize delegation](images/monad/monad-vm-authorize-delegation.png)

For more on how delegation works in Remix, see {doc}`EIP-7702 Account Abstraction </account-abstraction-7702>`. The [access list and delegation example](https://github.com/remix-project-org/remix-project/blob/v2.6.19/libs/remix-monad/docs/transactions.md) shows a script that delegates an account, sends a transaction through it, and revokes the delegation.

### Call stack instructions on Monad Next

Monad Next adds two experimental instructions for inspecting the call stack. `CALLSTACKDEPTH` returns how deep the current call is, and `CALLERN` returns the caller at a given depth. The debugger shows both by name, so you can step through them like any other instruction.

## Test staking

Monad's staking system is available on all four hardforks as a precompile at `0x1000`. Your contracts and scripts can call it to register validators, delegate and undelegate MON, claim rewards, and withdraw.

Every method on the precompile must be called with `CALL`, including getters that only read data. To read a value without sending a transaction, use `eth_call` or the `staticCall` method in ethers.

### Move time forward from a script

On a real network, staking depends on time passing: epochs change, validators produce blocks, and rewards are paid out. The Monad VM has no validators and doesn't move forward on its own, so you trigger these events yourself from a script, with two methods that only exist in the Monad VM.

Start with a script that uses ethers v6 and fund the account you'll stake with. `monad_setBalance` sets an account's balance, but only before the VM runs its first transaction or staking transition, so call it first. If you call it later, it returns an error, and you need to click **Reset** in Deploy & Run to start again.

```js
import { ethers } from 'ethers'

const provider = new ethers.BrowserProvider(web3Provider)
const account = ethers.getAddress(await remix.call('udappEnv', 'getSelectedAccount'))

// Give the selected account 30,000,000 MON to stake with
await provider.send('monad_setBalance', [account, ethers.toQuantity(ethers.parseEther('30000000'))])
```

Next, register a validator and delegate to it by calling the precompile. The delegation doesn't become active until the epoch changes, so move time forward with `monad_stakingTransition`. A snapshot starts the delay period before a new epoch, and an epoch change ends it:

```js
await provider.send('monad_stakingTransition', [{ kind: 'snapshot' }])
await provider.send('monad_stakingTransition', [{ kind: 'epochChange', epoch: '0x1' }])
```

Each epoch change must move to a higher epoch than the current one, and you can't take another snapshot until the epoch has changed.

To pay a reward, pass the address of the account that registered the validator as the author, and the amount as a hex value:

```js
await provider.send('monad_stakingTransition', [{ kind: 'reward', author: account, amount: ethers.toQuantity(ethers.parseEther('1')) }])
```

Withdrawals unlock in the same way. After you undelegate, advance the epoch until the withdrawal becomes available, and then withdraw.

Each transition adds an empty block to the chain. A transition isn't a transaction, so it costs no gas and doesn't change any account's nonce. The Monad VM also skips the signature check when you register a validator, so you can use placeholder signatures in your tests.

### Run the complete staking example

The Remix repository has a [staking example](https://github.com/remix-project-org/remix-project/blob/v2.6.19/libs/remix-monad/docs/staking.md) that puts all of these steps together. Its contract, `StakingDemo.sol`, wraps the precompile's staking methods. Its script, `staking-workflow.js`, registers a validator, deploys the contract, stakes through it, advances epochs, pays and claims a reward, and withdraws. To run it:

<!-- vale Vale.Terms = NO -->

1. Copy [StakingDemo.sol](https://github.com/remix-project-org/remix-project/blob/v2.6.19/libs/remix-monad/examples/StakingDemo.sol) into the **contracts** folder of your Workspace and [staking-workflow.js](https://github.com/remix-project-org/remix-project/blob/v2.6.19/libs/remix-monad/examples/staking-workflow.js) into the **scripts** folder.
2. Compile `StakingDemo.sol`. The script deploys the contract from the compiled artifact in **artifacts/StakingDemo.json**.
3. In Deploy & Run, select a Monad hardfork that hasn't run any transactions yet, or click **Reset**. The script calls `monad_setBalance`, which only works on a fresh VM.
4. Open `staking-workflow.js`, click the arrow next to **Run script**, and choose **Run with Ethers v6**.

<!-- vale Vale.Terms = YES -->

When the script finishes, **StakingDemo** appears under **Deployed Contracts** and the selected account holds the balance the script set, minus what it staked and spent on gas.

![StakingDemo deployed after running the staking script](images/monad/monad-vm-staking-script.png)

### Debug staking calls

Staking calls show up in the debugger like any other transaction. To try it, click **Transact** next to **epoch** on the deployed StakingDemo contract. This calls the precompile's `getEpoch` method. Then click **Debug** next to the transaction in the terminal.

As you step through the transaction, the debugger highlights the line in your contract that calls the precompile and shows your contract's state, return data, and storage before and after the call. The precompile itself has no bytecode, so you can't step into it.

![Debugger stopped on the call to the staking precompile](images/monad/monad-vm-debug-staking.png)

## Use other Remix tools with the Monad VM

The rest of Remix works with the Monad VM the same way it works with the Remix VM. You can send legacy, access-list, dynamic-fee, and EIP-7702 transactions (types 0, 1, 2, and 4), and debug successful and reverted transactions at the Solidity and opcode level in the {doc}`Debugger </debugger>`. Output from `hardhat/console.sol` appears in the Remix terminal.

Your scripts can sign EIP-712 typed data with the local accounts, query past events by address, topic, block range, or block hash, and listen for new events and blocks. To sign a typed-data JSON file without a script, right-click it in the File Explorer and choose **Sign Typed Data**. The [signing and console example](https://github.com/remix-project-org/remix-project/blob/v2.6.19/libs/remix-monad/docs/signing-and-console.md) and the [event listener example](https://github.com/remix-project-org/remix-project/blob/v2.6.19/libs/remix-monad/docs/events.md) show how to do each of these from a script.

You can also run calls and gas estimates against an earlier block. This is useful for checking what a contract's balance, code, or storage was before a transaction changed it.

## Save, fork, and reset your work

Remix saves the Monad VM's state in the **.states** folder of your Workspace, separately for each hardfork. The saved state includes accounts, contract storage, staking state, and transaction history. When you come back to a hardfork, your contracts are still deployed and you can still debug earlier transactions.

To experiment without losing that state, click **Fork** in Deploy & Run to save a copy you can return to. To start over with fresh accounts, click **Reset**.

Event listeners created by your scripts are not saved with the state. After you restore or reset the state, or switch to another environment, run the code that creates them again.

## Limitations

The Monad VM is for local testing only. Its blocks and receipts are generated in your browser and won't match those of a Monad network, and you can't fork a live Monad network into it. The debugger can show up to 100,000 steps or 32 MiB per transaction, and larger traces end with an error. Scripts can't use Websocket subscriptions or filters for pending transactions.
