# SimpleCounter3.sol
Remix - Deploy Contract On Base Network SimpleCounter3.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleCounter3 {
    uint public count;

    function reset() public {
        count = 0;
    }
}
