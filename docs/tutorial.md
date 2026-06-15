### Prerequisites

Fedimint's developer environment is build around the [Nix package manager](https://nixos.org). Once setup, you can execute one `nix develop` command to create a completely deterministic development, test and build environment with all required dependencies installed and pinned to exact versions. Detailed setup instructions are available in [dev-env.md](./dev-env.md).

Once you have cloned fedimint and can run `nix develop` as described in [dev-env.md](./dev-env.md), you're ready to setup a federation locally!

### Setting up the federation

The following command will setup a local environment for you to play around with fedimint.

```shell
just mprocs
```

> [!NOTE]
> In a memory-constrained environments you might want to [set the `CARGO_BUILD_JOBS` environment variable](https://doc.rust-lang.org/cargo/reference/config.html#buildjobs) to a lower number (defaults to number of logical CPU cores):
> ```shell
> CARGO_BUILD_JOBS=2 just mprocs
> ```
> As a rule of thumb expect each parallel job to require 2-2.5GB of memory. Running the build less parallel will lead to longer build times but can prevent the process from being [killed by the OOM killer](https://www.kernel.org/doc/gorman/html/understand/understand016.html), leading to hard to debug errors.

This uses a tool called [mprocs](https://github.com/pvolok/mprocs) to spawn working local federation, displays logs for all daemons involved, as well as a shell with some convenient aliases and environment variables already setup so you can start tinkering. Click the tabs on the left nav to inspect the different processes. You can see available keyboard commands on the bottom -- for example, when you select text you'll see a `c` command that can be used to copy the text. To quit, type `ctrl-a` then `q` then `y`.

> [!TIP]
> The `mprocs` environment automatically spins up the **Guardian Dashboard UI**, which is available at `http://localhost:8175`. You can find more information about the UI and the ceremony in the [Setting up Federations](./deploying.md) guide.

![screenshot of the federation running in mprocs](mprocs.png)

### Using the client

Note as you run commands the mint nodes will output logging information which you can adjust by setting the [RUST_LOG](https://docs.rs/env_logger/latest/env_logger/) env variable.

The previous step has already set up an e-cash client with a funded wallet for you.

You can view your client's holdings using the `info` command:

```shell
$ fedimint-cli info

{
  "federation_id": "b0d8dc13caff84c3e050a891c06966abfc55874b8173e3523eea323b827e6754270bb975b8693081b903a319c2d33591",
  "network": "regtest",
  "meta": {
    "federation_name": "Hals_trusty_mint"
  },
  "total_amount": 10000000,
  "total_num_notes": 52,
  "details": {
    "1": 2,
    "2": 3,
    ...
  }
}
```

The `spend` subcommand allows sending notes to another client. This will select the smallest possible set of the client's notes that represents a given amount.
The notes are base64 encoded into a note and printed as the `note` field.

```shell
$ fedimint-cli spend 100000

{
  "note": "BgAAAAAAAAAgAAAAAAAAAAEAAAAAAAAAwdt..."
}
```

The `validate` subcommand checks the validity of the signatures without claiming the notes. It does not check if the nonce is unspent. Validity will be printed as the `all_valid` boolean.

```shell
$ fedimint-cli validate BgAAAAAAAAAgAAAAAAAAAAEAAAAAAAAAwdt...

{
  "all_valid": true,
  "details": {
    "32": 1,
    "128": 1,
    "512": 1,
    ...
  }
}
```

A receiving client can now reissue these notes to claim them and avoid double spends:

```shell
$ fedimint-cli reissue BgAAAAAAAAAgAAAAAAAAAAEAAAAAAAAAwdt...

{
  "id": {
    "txid": "9b0ba12ae4295d4c393afee6a0ba7c9b0336ab6243a048265fd837a82a9c9059",
    "out_idx": 0
  }
}
```

### On-chain deposits and withdrawals

So far we've been working with ecash notes that the setup script pre-loaded for us. But in the real world, a user would need to **deposit Bitcoin into the federation** first before they can get ecash. Let's walk through that process.

#### Step 1: Generate a deposit address

First, ask the federation to give you a Bitcoin address. This is similar to how a bank gives you an account number — you send Bitcoin to this address, and the federation will credit your account with ecash notes of equal value.

```shell
$ fedimint-cli deposit-address

{
  "address": "bcrt1q...",
  "operation_id": "ab12cd34..."
}
```

> [!NOTE]
> The address starts with `bcrt1q` because we are running on Bitcoin's **regtest** (regression test) network — a local test network where the Bitcoin isn't real. This is perfect for experimenting without risking any real money.

#### Step 2: Send Bitcoin to that address

In our developer environment, `bitcoin-cli` is already set up and ready to use. Use it to send some test Bitcoin to the deposit address you just generated:

```shell
$ bitcoin-cli sendtoaddress "bcrt1q..." 0.01
```

Replace `"bcrt1q..."` with the full address from the previous step.

#### Step 3: Wait for the deposit to be processed

The federation needs to see the Bitcoin transaction confirmed on the blockchain before it gives you ecash. Use the `operation_id` from the `deposit-address` output above to wait for this:

```shell
$ fedimint-cli await-deposit "ab12cd34..."
```

Once it completes, run `fedimint-cli info` again — you should see your balance has increased!

#### Step 4: Withdraw Bitcoin back out (optional)

You can also go in the opposite direction: convert your ecash **back into Bitcoin** and send it to any Bitcoin address. Think of this like withdrawing cash from an ATM.

```shell
$ fedimint-cli withdraw --address "bcrt1q..." --amount 100000
```

> [!TIP]
> The `--amount` flag uses **millisatoshis** (msat) by default, which is 1/1000th of a satoshi. So `100000` msat = 100 satoshis = 0.000001 BTC — a tiny amount, perfect for testing.

### Using the Gateway

Up until now, everything we've done has been "on-chain" — meaning regular Bitcoin transactions. But Bitcoin also has a faster payment layer called the **Lightning Network**, which allows near-instant payments. The [lightning gateway](../gateway/fedimint-gateway-server) is the bridge between your federation and the Lightning Network.

Think of the gateway like a currency exchange booth: it holds ecash notes (just like your client does) and swaps them for Lightning payments on your behalf.

The mprocs setup has already created 2 lightning gateways for us — one using **LDK** and one using **LND** (these are different Lightning implementations). We can interact with them using the `gateway-ldk` and `gateway-lnd` shell aliases. Let's check the LDK gateway's balance. First, run `gateway-ldk info` to get the federation id, then:

```shell
$ gateway-ldk balance --federation-id <FEDERATION-ID>

{
  30000000
}
```

Our test environment has 3 lightning nodes running: **LDK** (inside a gateway), [**Core Lightning**](https://github.com/ElementsProject/lightning), and [**LND**](https://github.com/lightningnetwork/lnd). With these three nodes, we can simulate real-world Lightning payments flowing into and out of the federation.

Let's try sending a payment **out** of the federation via Lightning. First, we need someone to pay — so we'll create a Lightning invoice using LND (which is our "external" lightning node, not connected to the federation):

```shell
$ lncli addinvoice --amt_msat 100000

{
   ...
   "r_hash": "1072fe19b3a53b3d778f6d5b0b...",
   "payment_request": "lnbcrt1u1p3vdl3ds...",
   ...
}
```

Before we pay, let's note the gateway's current balance so we can see how it changes after the payment:

```shell
$ gateway-ldk balance --federation-id <FEDERATION-ID>

{
  30000000
}
```

Now pay the invoice by copying the `payment_request` field from the output above:

```shell
$ fedimint-cli ln-pay "lnbcrt1u1p3vdl3ds..."
```

Let's verify the payment went through. Copy the `r_hash` field from the `lncli addinvoice` output earlier and look it up:

```shell
$ lncli lookupinvoice 1072fe19b3a53b3d778f6d5b0b...

{
    ...
    "state": "SETTLED",
    ...
}
```

Now check the gateway's balance one more time:

```shell
$ gateway-ldk balance --federation-id <FEDERATION-ID>

{
  30100000
}
```

Notice the balance went **up** from 30,000,000 to 30,100,000! Why? Because the gateway acted as the middleman: it took your ecash (increasing its own ecash balance) and used its own Lightning funds to pay the invoice on your behalf. This is how the gateway earns fees in the real world.

Now let's try the opposite direction — **receiving** a Lightning payment into the federation. First, create a Lightning invoice using your Fedimint client:
```shell
$ fedimint-cli ln-invoice --amount 1000

{
  "invoice": "lnbcrt10n1pjq2zwxdqjv...",
  "operation_id": "5b37007b6a1fcb74e71631dcdb9d96504...."
}
```

Have `lncli` pay it:

```shell
$ lncli payinvoice --force lnbcrt10n1pjq2zwxdqjv...
```

Have mint client check that payment succeeded and display new balances:

```shell
$ fedimint-cli await-invoice "5b37007b6a1fcb74e71631dcdb9d96504...."
$ fedimint-cli info
```

Read [more about the Gateway here](./gateway.md)

### Other options

There also exist some other, more experimental commands that can be explored using the `--help` flag:

```shell
$ fedimint-cli help
Usage: fedimint-cli [OPTIONS] <COMMAND>

Commands:
  version-hash     Print the latest git commit hash this bin. was build with
  info             Display wallet info (holdings, tiers)
  reissue          Reissue notes received from a third party to avoid double spends
  spend            Prepare notes to send to a third party as a payment
  ln-invoice       Create a lightning invoice to receive payment via gateway
  await-invoice    Wait for incoming invoice to be paid
  ln-pay           Pay a lightning invoice via a gateway
  list-gateways    List registered gateways
  switch-gateway   Switch active gateway
  deposit-address  Generate a new deposit address, funds sent to it can later be claimed
  await-deposit    Wait for deposit on previously generated address
  withdraw         Withdraw funds from the federation
  backup           Upload the (encrypted) snapshot of mint notes to federation
  restore          Restore the previously created backup of mint notes (with `backup` command)
  print-secret     Print the secret key of the client
  admin
  dev
  join             Join a federation using its InviteCode
  completion
  help             Print this message or the help of the given subcommand(s)

Options:
      --data-dir <DATA_DIR>  The working directory of the client containing the config and db [env: FM_CLIENT_DIR=]
      --our-id <OUR_ID>      Peer id of the guardian [env: FM_OUR_ID=]
      --password <PASSWORD>  Guardian password for authentication [env: FM_PASSWORD=]
  -h, --help                 Print help
  -V, --version              Print version
```
