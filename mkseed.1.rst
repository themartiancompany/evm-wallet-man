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

=======
mkseed
=======

---------------------------------------------------------
Make Seed
---------------------------------------------------------
:Version: mkseed |version|
:Manual section: 1


Synopsis
========

mkseed *[options]* *out_file*


Description
===========

Generates a twelve words BIP-39 seed phrase using
Ethers.


Options
========

-h

  Displays help.


-c

  Enable color output.


-v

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


:man:`evm-contract-call`

  Runs smart contract functions as if they were
  normal programs.


:man:`evm-chains-info`

.. include:: variables.rst
