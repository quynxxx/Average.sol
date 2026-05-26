# Average.sol
Average.sol
pragma solidity ^0.8.20;
contract Average {
    function avg(uint a, uint b) public pure returns(uint) {
        return (a + b) / 2;
    }
}
