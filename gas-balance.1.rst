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

=====================
gas-balance
=====================

-----------------------------------------------------------
Gas balance retrieval tool
-----------------------------------------------------------
:Version: gas-balance |version|
:Manual section: 1


Synopsis
========

:command:`gas-balance` *[options]* *quiet* *seed* *target-network* ( *api-key-path* *address* *measure-unit* *output-file* *retries-max* )


Description
===========

Returns gas balance for an Ethereum External Owner Account (EOA).


Arguments
===========

* *seed*

  A seed path or a seed phrase.


* *target-network*
  
  Chain ID or RPC address of the blockchain network
  to connect to.

Optional arguments
====================

* *api-key-path*

  Path on disk of an Etherscan-like service API key.


* *address*

  Address (hexadecimal 42-long fingerprint of the EOA)
  of which to return the balance of.

* *measure-unit*

  Measure unit of the return.
  It can be *ether* or *wei*.

* *output-file*
  
  If specified will save the output.
  to a file, otherwise will print it.

* *retries-max*

  Maximum number of retries before
  returning error.

* *call-timeout*

  Timeout in milliseconds after which
  if the program hasn't got the balance
  fro the network RPC it will return error.


Options
========

-h, --help

  Displays help.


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


:man:`evm-wallet`

  Ethereum Virtual Machine (EVM) compatible
  networks' cryptocurrency wallet.


:man:`eoa-fingerprint`

  Returns the EOA fingerprint of a seed (the address)",


:man:`ether2wei`

  Converts a given input ether amount to wei.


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
