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

==============
block
==============


---------------------------------------------------------
The current block number
---------------------------------------------------------
:Version: block-number |version|
:Manual section: 1


Synopsis
========

:command:`block-number` *quiet* *network* (*api-key-path* *output-file* *retries-max* *call-timeout*)


Description
===========

Displays current block for an input blockchain network.


Arguments
=========

      "  ( <quiet>",
      "    <target-network>",
      "    <api-key-path>",
      "    <output-file> )",
      "",
      "args:",
      "",
      "  quiet              It can be 'y' or 'n'.",
      "",
      "  target-network     Chain ID or RPC address.",
      "",
      "  api-key-path       Etherscan-like service API key, optional.",
      "",
      "  output-file        If specified will save the output",
      "                     to a file, otherwise will print it.",
      "",
      "options:",
      "",
      "  -h, --help         Displays this help.",
      ""
 
* *quiet*

  Enable verbose output.
  Can be 'y' or 'n'.

* *network*

  Network on which the contract resides.
  It can be a chain ID or an RPC address.

* *api-key-path*

  Path of the API key for the contract ABI
  service provider.

* *output-file*

  Optional file in which to save the block number.


Options
========

-h, --help

  This message.


-v, --verbose

  Enable verbose output


Bugs
====

https://github.com/themartiancompany/evm-wallet/-/issues


Copyright
=========

Copyright Pellegrino Prevete. AGPL-3.0.


See also
========

:man:`block-number`

  Returns current block number for a blockchain network.


:man:`eoa-fingerprint`

  Returns the EOA fingerprint of a seed (the address)",


:man:`erc20-token-send`

  Sends an amount of \*RC-20 token to an address
  on an Ethereum Virtual Machine network.


:man:`evm-wallet`

  Ethereum Virtual Machine (EVM) compatible
  networks' cryptocurrency wallet.


:man:`ether2wei`

  Converts a given input ether amount to wei.


:man:`gas-balance`

  Returns gas balance for an Ethereum External Owner Account (EOA).


:man:`gas-transfer`

  Transfer gas from an address to another.


:man:`mkseed`

  Generates a twelve words BIP-39 seed phrase using
  Ethers.


.. include:: variables.rst
