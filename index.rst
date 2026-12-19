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


==============================================================================
EVM Wallet manual pages
==============================================================================


GNU Bash implementation manual
==================================

.. [1]  |evm-wallet|_

        Ethereum Virtual Machine (EVM) compatible
        networks' cryptocurrency wallet.

.. [2]  |block|_

        Returns current block for a blockchain network.


.. [3]  |block-number|_

        Returns current block number for a blockchain network.


.. [4]  |eoa-fingerprint|_

        Returns the EOA fingerprint of a seed (the address)",


.. [5]  |ether2wei|_

        Converts a given input ether amount to wei.

.. [6]  |gas-balance|_

        Returns gas balance for an Ethereum External Owner Account (EOA).

.. [7]  |gas-transfer|_

        Transfer gas from an address to another.


.. [8]  |mkseed|_

        Generates a standard twelve words seed phrase.


Javascript implementation manual
==================================

.. [9]  |evm-wallet|_

        Ethereum Virtual Machine (EVM) compatible
        networks' cryptocurrency wallet.


.. [10]  |block|_

         Returns current block for a blockchain network.


.. [11]  |block-number|_

         Returns current block number for a blockchain network.


.. [12]  |eoa-fingerprint|_

         Returns the EOA fingerprint of a seed (the address)",


.. [13]  |erc20-token-send|_

         Sends an amount of \*RC-20 token to an address
         on an Ethereum Virtual Machine network.


.. [14]  |ether2wei|_

         Converts a given input ether amount to wei.


.. [15]  |gas-balance|_

         Returns gas balance for an Ethereum External Owner Account (EOA).


.. [16]  |gas-transfer|_

         Transfer gas from an address to another.


See also
============

.. [17]  |evm-chains-info|_ manuals

         Used to retrieve information about blockchain
         networks.


.. [17]  |evm-deployer|_

         To deploy contracts on blockchain networks.


.. [18]  |evm-contract-call|_

         Runs smart contract functions as if they were
         normal programs.

.. [19]  |key-gen|_

         Generates a random binary key, an human readable
         password or seed phrase.


.. [20]  `LibEVM documentation`_

         Library used by the wallet to interact with Ethereum.


.. [21]  `Crash Javascript documentation`_

        Library used by the Javascript wallet implementation.


.. [21]  `Crash Bash documentation`_

        Library used by the GNU Bash wallet implementation.


.. [22]  `EVM Wallet Github git repository`_


Bugs
=======

https://github.com/themartiancompany/evm-wallet/-/issues

https://github.com/themartiancompany/evm-wallet.js/-/issues


Copyright
============

Copyright Pellegrino Prevete. AGPL-3.0.


.. include:: variables.rst
