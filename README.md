# stellar-contracts

## Guide

### Add account

To add an account to the stellar cli (it will ask you your pass phrase)
```
stellar keys add ACCOUNT_NAME --secure-store
```

You can verify that it is the right account by looking at the public key
```
stellar keys public-key ACCOUNT_NAME
```

### Deployment Process

```
#### Build the contract
stellar contract build

#### Run the test
cargo test

#### Create a config file for the desired environment (example: config/staging.json)

#### Deploy the contract
./scripts/deploy_contracts.sh $ENVIRONMENT $STELLAR_PROFILE $NETWORK

#### Setup the contract
./scripts/setup_contracts.sh $ENVIRONMENT $STELLAR_PROFILE $NETWORK $RELAYER_ADDRESS

#### (Optional) Generate the typescript libraries
./scripts/generate_contract_libraries.sh $ENVIRONMENT $NETWORK
```

All these operations can be run by the helper:
```
./scripts/bootstrap.sh $ENVIRONMENT $STELLAR_PROFILE $NETWORK $RELAYER_ADDRESS
```

### Stellar CLI in a nutshell

To deploy some contract

```
# PERMISSION MANAGER
stellar contract deploy \
  --source ACCOUNT_NAME \
  --network testnet \
  --alias permission_manager_dev \
  --wasm target/wasm32v1-none/release/permission_manager.wasm \
  -- \
  --admin ADMIN_ADDRESS 

# REDEMPTION
stellar contract deploy \
  --source ACCOUNT_NAME \
  --network testnet \
  --alias redemption_dev \
  --wasm target/wasm32v1-none/release/redemption.wasm \
  -- \
  --owner OWNER_ADDRESS 

# TOKEN EUTBL
stellar contract deploy \
  --source ACCOUNT_NAME \
  --network testnet \
  --alias eutbl_dev \
  --wasm target/wasm32v1-none/release/token.wasm \
  -- \
  --owner OWNER_ADDRESS \
  --name "Dev EUTBL" \
  --symbol EUTBL \
  --decimals 5

# TOKEN USTBL
stellar contract deploy \
  --source ACCOUNT_NAME \
  --network testnet \
  --alias ustbl_dev \
  --wasm target/wasm32v1-none/release/token.wasm \
  -- \
  --owner OWNER_ADDRESS \
  --name "Dev USTBL" \
  --symbol USTBL \
  --decimals 5


# TOKEN eurUSTBL
stellar contract deploy \
  --source ACCOUNT_NAME \
  --network testnet \
  --alias eurustbl_dev \
  --wasm target/wasm32v1-none/release/token.wasm \
  -- \
  --owner OWNER_ADDRESS \
  --name "Dev eurUSTBL" \
  --symbol eurUSTBL \
  --decimals 5

# TOKEN UKTBL
stellar contract deploy \
  --source ACCOUNT_NAME \
  --network testnet \
  --alias uktbl_dev \
  --wasm target/wasm32v1-none/release/token.wasm \
  -- \
  --owner OWNER_ADDRESS \
  --name "Dev UKTBL" \
  --symbol UKTBL \
  --decimals 5

# TOKEN SPKCC
stellar contract deploy \
  --source ACCOUNT_NAME \
  --network testnet \
  --alias spkcc_dev \
  --wasm target/wasm32v1-none/release/token.wasm \
  -- \
  --owner OWNER_ADDRESS \
  --name "Dev SPKCC" \
  --symbol SPKCC \
  --decimals 5

# TOKEN eurSPKCC
stellar contract deploy \
  --source ACCOUNT_NAME \
  --network testnet \
  --alias eurspkcc_dev \
  --wasm target/wasm32v1-none/release/token.wasm \
  -- \
  --owner OWNER_ADDRESS \
  --name "Dev eurSPKCC" \
  --symbol eurSPKCC \
  --decimals 5
```

To get the compiled wasm code for integration test
```
stellar contract fetch --id TOKEN_ID > token.wasm
```

### Admin operations with the multisig

Admin, owner and upgrade rights (PermissionManager `admin`, Token and Redemption `owner`) belong to a classic Stellar multisig account: 6 signers with weight 1, thresholds at 3, master key weight 0. Daily operations (mint, burn, whitelist, redemption) use the relayer roles and never go through the multisig.

The multisig account must be the **source** of the transaction. Its signatures on the transaction then authorize the contract call, so there is no separate Soroban auth entry to sign.

```
# 1. Build and simulate (anyone can do it, no secret needed)
stellar contract invoke --id CONTRACT_ID --source-account MULTISIG_ADDRESS --network mainnet --build-only \
  -- FUNCTION --arg value > tx.xdr
stellar tx simulate --source-account MULTISIG_ADDRESS --network mainnet < tx.xdr > tx-0.xdr

# 2. Each signer adds a signature and passes the file to the next one (3 signatures needed)
stellar tx sign --sign-with-ledger --network mainnet < tx-0.xdr > tx-1.xdr

# 3. Send once 3 signatures are collected
stellar tx send --network mainnet < tx-3.xdr
```

Notes:

- When a function takes a `caller` or `operator` argument (`grant_role`, `revoke_role`, `upgrade`), pass the multisig address.
- A signer can also sign with `--sign-with-key ACCOUNT_NAME` or `--sign-with-lab` (Stellar Lab).
- Send no other transaction from the multisig account while signatures are being collected: the prepared transaction uses the next sequence number and would become invalid. Rebuild it if it expires.
- Never call `renounce_ownership` on a Token or the Redemption: ownership and upgrade rights would be lost forever.
