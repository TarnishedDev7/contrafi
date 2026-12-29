# Contrafi

A small ETH staking protocol written in Solidity. Lock ETH for a fixed time and earn CCC tokens while it's staked.

> Learning project. It hasn't been audited, so don't use it with real funds.

## How it works

| Lock period | Reward multiplier |
|---|---|
| 90 days | 1x |
| 180 days | 1.5x |
| 360 days | 3x |

- **Stake:** lock ETH for one of the three periods.
- **Claim:** CCC builds up over time and can be claimed at any point.
- **Withdraw or restake:** once the period ends, take the ETH back or lock it again.
- **Permissions:** a registry contract controls who can call each admin function.

An authorized admin can withdraw ETH from the staking contract, so stakers have to trust the admin.

## Run it

You need [Foundry](https://getfoundry.sh).

```shell
git clone --recurse-submodules https://github.com/TarnishedDev7/contrafi.git
cd contrafi
forge build
forge test
```

## Layout

```text
src/staking/   staking and rewards
src/tokens/    the capped CCC token
src/auth/      permission registry
test/          unit tests
```

## Credits

The staking and permission contracts and their tests are adapted from [vVv's platform smart contracts](https://github.com/vvvdevs/vvv-platform-smart-contracts), whose source files are marked MIT.
