# UUPS-Upgradeable-ERC20-Token
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import "@openzeppelin/contracts-upgradeable/token/ERC20/ERC20Upgradeable.sol";
import "@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/proxy/utils/UUPSUpgradeable.sol";

contract UpgradeableBaseToken is Initializable, ERC20Upgradeable, OwnableUpgradeable, UUPSUpgradeable {
    uint256 public maxSupply;

    error MaxSupplyExceeded();

    function initialize(string memory name_, string memory symbol_, uint256 maxSupply_) public initializer {
        __ERC20_init(name_, symbol_);
        __Ownable_init(msg.sender);
        maxSupply = maxSupply_;
        _mint(msg.sender, maxSupply_);
    }

    function mint(address to, uint256 amount) public onlyOwner {
        if (totalSupply() + amount > maxSupply) revert MaxSupplyExceeded();
        _mint(to, amount);
    }

    function _authorizeUpgrade(address newImplementation) internal override onlyOwner {}
}
