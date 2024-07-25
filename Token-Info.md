# AdaHold Token Info

This Wiki page tells you about AdaHold tokens

## Intro

In AdaHold we use an approach knows as `multi-validator`. With this approach the hashes of all validators we use are the same.

So, in the Preview tesnet the AdaHold Minting policy hash as well as the AdaHold Script address hash (both payment and stake part) is

`c6a4349e2357e50a9d8b6637b04df97b5d494265e9943a3d68b6b2c0`

You can easily find it in the [plutus.json](../blob/main/onchain/plutus.json) file.

It also means the Stake script address (Treasury reward address) in the Preview tesnet is

`stake_test17rr2gdy7ydt72z5a3dnr0vzdl9a46j2zvh5egw3adzmt9sqp9dudu`

and main Payment script address (Treasury address) in the Preview tesnet is

`addr_test1xrr2gdy7ydt72z5a3dnr0vzdl9a46j2zvh5egw3adzmt9sxx5s6fug6hu59fmzmxx7cym7tmt4y5ye0fjsar669kktqqc36ra5`

Since AdaHold Smart contract is the PlutusV2 Smart Contract, it is possible to use Reference Script, to make the transaction smaller. The script has already been attached to the following UTxO

`c32b10d745f57f71421528e005755b4d21a1991493759d594c3b50b7713a0d8e#1`

on the [Always False](../blob/main/onchain/validators/always_false.ak) script address

## Tokens

There are 2 main types of HOLD tokens:

1.  0% Treasury Tax HOLD Token

    The token owners do not pay Treasury tax when burning it. But this token does not give users an opportunity to receive voting/staking rewards for ADA they locked when minting HOLD. Instead, the rewards for locked ADA go directly to the Treasury, and increase the HOLD price. Regardless of the owner, these tokens' name always is

    `001bc280c6a4349e2357e50a9d8b6637b04df97b5d494265e9943a3d68b6b2c0`

2.  3% Treasury Tax HOLD token:

    This token gives HOLD minters an opportunity to receive voting/staking rewards for ADA they locked when minting HOLD just as if this ADA is in their wallets. But when holders decide to burn this token, they need to pay 3% Treasury tax. The Treasury tax leads to the fact that the HOLD price increases. Unlike the 0% Treasury tax token, the name of these tokens depends on which stake key it is linked to

    `TokenLabel` + `28 bytes user's stake key hash`

    where `TokenLabel` is `0014df10` for PubKeyHash and `001bc280` for ScriptHash. You've obviously noticed that 0% Token's name follows the same rule.

> Please note that users have decide which option they need when minting, not when burning.

## Auxiliary tokens

In additional to main tokens, there are 2 types of auxiliary tokens:

1.  Treasury NFT

    NFT token to identify the Treasury UTxO. There is only 1 Treasury NFT and its name is

    `000643b0c6a4349e2357e50a9d8b6637b04df97b5d494265e9943a3d68b6b2c0`

2.  Collateral NFTs

    NFT tokens to identify the Collateral UTxOs for each 3% Treasury Tax HOLD tokens (Stake addresses of each user who mint them). Like 3% Treasury Tax tokens, the name of these tokens also depends on which stake key it is linked to

    `000643b0` + `28 bytes user's stake key hash`

    And again, you've obviously noticed that Treasury NFT's name follows the same rule.

> We will get to know them more closely when building the minting/burning transaction. For now just remember that auxiliary tokens never leave the smart contract address, unlike the first two, which are holded by their owners

## Metadata

In AdaHold we use [CIP-68 Datum Metadata Standard](https://cips.cardano.org/cip/CIP-68).

As you may have noticed, token's name begins with `000643b0` (Label 100) for NFTs and `0014df10 / 001bc280` (Label 333/444) for main tokens.

The AdaHold token ticker is `HOLD`. The [logo](https://arweave.net/KYDrF-xorXpMk6O4bE-LyNGjJvXs_7ujamq68U9N9OQ) is stored in Arweave blockchain.

## Decimals

AdaHold token like ADA token has 6 decimal places.
