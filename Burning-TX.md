# Burning AdaHold tokens

This guide shows you how to make transaction to burn AdaHold tokens

## Intro

Well, we are going to burn some HOLDs. The follow steps will describe how and what you need to do for this. We are going to use _cardano-cli_ for tx building, but you can of course use any method you want. Please make sure you've read [Token Info](Token-Info) Wiki page, and let's go!

## Pre-request

1.  Before making burning transaction, we need to know current Treasury UTxO. Remember that valid Treasury UTxO is determined by the presence of Treasury NFT token on it. Another important thing you need to know is the TxIdx of Treasury UTxO is always 0

    ```sh
    cardano-cli query utxo \
      --address addr_test1xrr2gdy7ydt72z5a3dnr0vzdl9a46j2zvh5egw3adzmt9sxx5s6fug6hu59fmzmxx7cym7tmt4y5ye0fjsar669kktqqc36ra5 \
      --testnet-magic 2 \
      --output-json
    ```

    > Please note that we use `--output-json`, because Treasury UTxO has Inline Datum in the JSON format, like [this file](../blob/main/onchain/assets/datum.treasury.json). Since we will need it later, let's save Treasury Inline Datum JSON to a datum.treasury.json file

    Let's assume the Treasury UTxO is

    `1111111111111111111111111111111111111111111111111111111111111111#0`

    with `100000000` Lovelace (i.e. 150 ADA)

2.  Next, we need to know how many rewards Treasury has

    ```sh
    cardano-cli query stake-address-info \
      --address stake_test17rr2gdy7ydt72z5a3dnr0vzdl9a46j2zvh5egw3adzmt9sqp9dudu \
      --testnet-magic 2
    ```

    Let's say it's `5000000` Lovelace (i.e. 5 ADA)

    > Please note that at the moment we must always include withdrawal Treasury rewards in the burning TX, even if the reward is zero. This will be changed in the future

3.  We also need some HOLDs to burn it

    Let's assume your Cardano address is

    `addr_test1qr9xqakwkq76my7lk705wjwla7jc58ay3zr2h9utjxm242g0yp0vev8hegtw8wed59tlyqlzcuxgdeyg2239q99cuafskyy2y4`

    ```sh
    cardano-cli query utxo \
      --address addr_test1qr9xqakwkq76my7lk705wjwla7jc58ay3zr2h9utjxm242g0yp0vev8hegtw8wed59tlyqlzcuxgdeyg2239q99cuafskyy2y4 \
      --testnet-magic 2
    ```

    and UTxO with HOLDs you own is

    `2222222222222222222222222222222222222222222222222222222222222222#0`

4.  In case we want to burn 3% Treasury Tax HOLD tokens, we also need to know user's reward address and stake key hash. Let's assume the user's reward address is

    `stake_test1uq8jqhkvkrmu59hrhvk6z4ljq03vwryxujy99gjszjuww5che6y8a`

    so Stake PubKeyHash is

    `0f205eccb0f7ca16e3bb2da157f203e2c70c86e48852a25014b8e753`

    Then we should build token name as described in §2 of [Tokens](Token-Info#tokens) section

    `0014df100f205eccb0f7ca16e3bb2da157f203e2c70c86e48852a25014b8e753`

    And finally we have to build collateral 'franken' address where payment part is AdaHold Minting policy hash, and stake part is user's stake key hash

    ```sh
    cardano-cli address build \
      --payment-script-file multi_validator.plutus \
      --stake-address stake_test1uq8jqhkvkrmu59hrhvk6z4ljq03vwryxujy99gjszjuww5che6y8a \
      --testnet-magic 2
    ```

    `addr_test1zrr2gdy7ydt72z5a3dnr0vzdl9a46j2zvh5egw3adzmt9sq0yp0vev8hegtw8wed59tlyqlzcuxgdeyg2239q99cuafsvrmash`

    And now we can find the Collateral UTxO, like Treasury UTxO in the Step 1, but using Collateral address. You can skip this step if you are 100% sure that no tokens were minted for this reward address. But we recommend you always check it out

    ```sh
    cardano-cli query utxo \
      --address addr_test1zrr2gdy7ydt72z5a3dnr0vzdl9a46j2zvh5egw3adzmt9sq0yp0vev8hegtw8wed59tlyqlzcuxgdeyg2239q99cuafsvrmash \
      --testnet-magic 2 \
      --output-json
    ```

    > And note that we again use `--output-json`, because Collateral UTxO like Treasury UTxO also has Inline Datum in the JSON format, like [this file](../blob/main/onchain/assets/datum.collateral.json). Since we will also need it later, let's save Collateral Inline Datum JSON to a datum.collateral.json file in case Collateral UTxO was found

## Building burning transaction

1.  First, we have to calculate how much ADA we should unlock. For this we should open datum.treasury.json in any editor, and find latest "fields" block. Let's say it looks like this

    ```
    [
      {
        "int": 100000000
      },
      {
        "int": 150000000
      },
      {
        "int": 150000000
      }
    ]
    ```

    Here we see 3 numbers. The first one is Total 0% Treasury Tax HOLDs quantity (i.e. at the moment 100 HOLDs with 0% Tax were minted). The second one is Total HOLDs quantity (i.e. 150 total HOLDs were minted - 100 0% Tax + 50 3% Tax). And the third one is Total Value Locked (i.e. how many ADA are locked on all AdaHold script addresses).

    Let's assume we want to burnt 50 0% Treasury Tax HOLDs. Since TVL = Total HOLDs we can calculate that HOLDs were minted for 1 HOLD = 1 ADA. But from the step 2 we know that current unclaimed rewards is 5 ADA, so the current HOLD price is `(TVL + Reward) / Total HOLDs. The Total ADA amount we need to unlock for 50 HOLDs is

    `50000000 * (150000000 + 5000000) / 150000000 = 51666666`

    > Please note that in Cardano we operate Integers, not Float

2.  Now let's calculate new TVL as SUM(old TVL, rewards, - unlocked amount for burned HOLDs)

    `100000000 + 5000000 - 51666666 = 53333334`

    and let's build New Treasury Datum and save it to datum.treasury.json

    ```
        [
          {
            "int": 50000000
          },
          {
            "int": 100000000
          },
          {
            "int": 103333334
          }
        ]
    ```

    > Important! The rest of the fields in datum.treasury.json cannot be changed. Otherwise, the transaction will fail.

3.  Now we can build burning TX. All redeemers and other files we need are in the [assets](../blob/main/onchain/assets) folder

    ```
    cardano-cli transaction build \
      --tx-in 2222222222222222222222222222222222222222222222222222222222222222#0
      --tx-in 1111111111111111111111111111111111111111111111111111111111111111#0 \
      --spending-tx-in-reference c32b10d745f57f71421528e005755b4d21a1991493759d594c3b50b7713a0d8e#1 \
      --spending-plutus-script-v2 \
      --spending-reference-tx-in-inline-datum-present \
      --spending-reference-tx-in-redeemer-file redeemer.wrapped.json \
      --tx-out addr_test1xrr2gdy7ydt72z5a3dnr0vzdl9a46j2zvh5egw3adzmt9sxx5s6fug6hu59fmzmxx7cym7tmt4y5ye0fjsar669kktqqc36ra5+53333334+"1 c6a4349e2357e50a9d8b6637b04df97b5d494265e9943a3d68b6b2c0.000643b0c6a4349e2357e50a9d8b6637b04df97b5d494265e9943a3d68b6b2c0" \
      --tx-out-inline-datum-file datum.treasury.json \
      --withdrawal stake_test17rr2gdy7ydt72z5a3dnr0vzdl9a46j2zvh5egw3adzmt9sqp9dudu+5000000 \
      --withdrawal-tx-in-reference c32b10d745f57f71421528e005755b4d21a1991493759d594c3b50b7713a0d8e#1 \
      --withdrawal-plutus-script-v2 \
      --withdrawal-reference-tx-in-redeemer-file redeemer.burn.json \
      --tx-in-collateral 2222222222222222222222222222222222222222222222222222222222222222#0 \
      --change-address addr_test1qr9xqakwkq76my7lk705wjwla7jc58ay3zr2h9utjxm242g0yp0vev8hegtw8wed59tlyqlzcuxgdeyg2239q99cuafskyy2y4 \
      --mint "-5000000 c6a4349e2357e50a9d8b6637b04df97b5d494265e9943a3d68b6b2c0.001bc280c6a4349e2357e50a9d8b6637b04df97b5d494265e9943a3d68b6b2c0" \
      --mint-tx-in-reference c32b10d745f57f71421528e005755b4d21a1991493759d594c3b50b7713a0d8e#1 \
      --mint-plutus-script-v2 \
      --mint-reference-tx-in-redeemer-file redeemer.burn.json \
      --policy-id c6a4349e2357e50a9d8b6637b04df97b5d494265e9943a3d68b6b2c0 \
      --certificate-file dereg.cert \
      --certificate-tx-in-reference c32b10d745f57f71421528e005755b4d21a1991493759d594c3b50b7713a0d8e#1 \
      --certificate-plutus-script-v2 \
      --certificate-reference-tx-in-redeemer-file redeemer.burn.json \
      --certificate-file reg.cert \
      --certificate-file deleg.cert \
      --certificate-tx-in-reference c32b10d745f57f71421528e005755b4d21a1991493759d594c3b50b7713a0d8e#1 \
      --certificate-plutus-script-v2 \
      --certificate-reference-tx-in-redeemer-file redeemer.burn.json \
      --testnet-magic 2 \
      --out-file tx.raw
    ```

    > Please note that Treasury output must always be the first (#0).

4.  In case we burn 3% Treasury Tax HOLDs, we should calculate Collateral Datum and Output using the same method as for Treasury. The only difference is Collateral Datum has only 3% Tax HOLDs quantity for tihs stake key, and does not have TVL and Total HOLDs quantity. Also we should include Collateral Input using the same method as for Treasury Input, in case these tokens were minted before.

    > Please note that Collateral output must be the second (#1).

5.  That's all. Sign tx and send it to the blockchain. Your unlocked ADA is in your wallet.
