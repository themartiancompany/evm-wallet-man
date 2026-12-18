..
   SPDX-License-Identifier: AGPL-3.0-or-later

   -------------------------------------------------------
   Copyright © 2024, 2025, 2026
               Pellegrino Prevete

   All rights reserved
   -------------------------------------------------------

   This program is free software: you can redistribute it
   and/or modify it under the terms of the
   GNU Affero General Public License as published by
   the Free Software Foundation, either version 3 of the
   License, or (at your option) any later version.

   This program is distributed in the hope that it will
   be useful, but WITHOUT ANY WARRANTY; without even the
   implied warranty of MERCHANTABILITY or FITNESS FOR A
   PARTICULAR PURPOSE.
   See the GNU Affero General Public License
   for more details.

   You should have received a copy of the
   GNU Affero General Public License
   along with this program.
   If not, see <https://www.gnu.org/licenses/>.

.. role:: man(strong)
.. role:: command(strong)
.. role:: subcommand(strong)

================
evm-wallet
================

-----------------------------------------------------------
Ethereum Virtual Machine (EVM) compatible networks' wallet
-----------------------------------------------------------

:Version: evm-wallet |version|
:Manual section: 1


Synopsis
========

:command:`evm-wallet` *[options]* *command* *[command-args]*


Description
===========

Ethereum Virtual Machine (EVM) compatible
networks' cryptocurrency wallet.


Commands
=========

* :subcommand:`get`  *wallet-name*  *key*

  Retrieves information about specific items of single wallets.


* :subcommand:`set` *wallet-name* *key* *value*

  Sets information about specific items of single wallets.


* :subcommand:`list` *filter*

  Display contacts information for wallest respecting the filter.


* :subcommand:`send` *address* *amount*

  Sends balance to an address.


Get and set arguments
=======================

* *address*

  Returns wallet address.


* *balance*

  Returns balance for the wallet.


* *seed*

  Returns wallet seed phrase.


List arguments
=================

* *filter*

  Restrict the listing to wallets respecting the filter.
  It can be a regex.


Networks
=========

All those supported by
:command:`evm-chains-info` as
well as direct RPC addresses.


Options
========

-u measure-unit, --measure-unit measure-unit

  Measure unit for the transaction
  value. It can be *ether* or *wei*.


-l balance-lifespan, --balance-lifespan seconds

  Maximum threshold in seconds
  from now after which to consider
  balance to be outdated.


-a, --all-networks

  Operation valid for all available
  networks.


-P tasks-parallel, --tasks-parallel integer

  Tasks to perform in parallel.


List options
==============

-o output-type, --output-type output-type

  Output type for the list option.
  It can be *name*, *address*,
  *fingerprint*.


Network options
================

-n network, --network network

  EVM network name. Accepted values
  are all those supported by
  :command:`evm-chains-info` and
  RPC addresses.


-S rpc-selection, --rpc-selection rpc-selection

  RPC selection method.

-E explorer-selection, --explorer-selection criterion

  Network explorer selection method.
  See :command:`evm-chains-info` manual page for
  details.

-r retries-max, --retries-max retries-max

  Maximum number of retries before
  failing.


Credentials options
=====================

-w wallet-path, --wallet-path wallet-path

  Wallet path.


-p wallet-password, --wallet-password wallet-password

  Wallet password.


-s wallet-seed, --wallet-seed wallet-seed

  Wallet seed path.


-k api-key, --api-key api-key

  Etherscan-like service key.


-Q <y/n>, --qr-support <y/n>

  Quantum-resistant ciphers
  support.


Application options
=====================

-h, --help

  Displays help.


-c, --color

  Enable color output. Only in the
  Bash implementation.


-v, --verbose

  Enable verbose output.


Bugs
====

https://github.com/themartiancompany/evm-wallet/-/issues


Copyright
=========

Copyright Pellegrino Prevete. AGPL-3.0.


See also
========

:man:`block`

  Displays current block for an input blockchain network.


:man:`block-number`

  Returns current block number for a blockchain network.


:man:`erc20-token-send`

  Sends an amount of \*RC-20 token to an address
  on an Ethereum Virtual Machine network.


:man:`ether2wei`

  Converts a given input ether amount to wei.


:man:`gas-balance`

  Returns gas balance for an Ethereum External Owner Account (EOA).


:man:`gas-transfer`

  Transfer gas from an address to another.


:man:`mkseed`

  Generates a twelve words BIP-39 seed phrase using
  Ethers.


:man:`evm-contract-call`

  Runs smart contract functions as if they were
  normal programs.


:man:`evm-chains-info`

  Program used by EVM Wallet to retrieve information
  about blockchain networks.


:man:`key-gen`

  Generates a random binary key, an human readable
  password or seed phrase.


.. include:: variables.rst
