## Aim:
To develop a smart contract that tracks the supply chain of luxury goods, ensuring authenticity.
## Algorithm:
The manufacturer records product creation details on-chain.


The product moves through different supply chain checkpoints.


The ownership of the product can be transferred securely.


Buyers can verify the product’s authenticity.


## Program:
```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract LuxurySupplyChain {
    struct Product {
        string name;
        address currentOwner;
        bool verified;
    }

    mapping(uint256 => Product) public products;

    event ProductRegistered(uint256 productId, string name);
    event OwnershipTransferred(uint256 productId, address newOwner);

    function registerProduct(uint256 productId, string memory name) public {
        require(products[productId].currentOwner == address(0), "Product already registered");
        products[productId] = Product(name, msg.sender, true);
        emit ProductRegistered(productId, name);
    }

    function transferOwnership(uint256 productId, address newOwner) public {
        require(products[productId].currentOwner == msg.sender, "Not the owner");
        products[productId].currentOwner = newOwner;
        emit OwnershipTransferred(productId, newOwner);
    }

    function verifyProduct(uint256 productId) public view returns (string memory, address, bool) {
        Product memory p = products[productId];
        return (p.name, p.currentOwner, p.verified);
    }
}
```
## Expected Output:

A luxury good (e.g., a Rolex watch) is registered on-chain.

Ownership is transferred at every checkpoint.

Buyers can check the authenticity before purchasing.

<img width="1917" height="1088" alt="Screenshot 2026-11-23 143223" src="https://github.com/user-attachments/assets/fda40946-1a6e-4bd3-9155-8ac56cbecd7d" />

<img width="1902" height="1075" alt="Screenshot 2026-11-23 142929" src="https://github.com/user-attachments/assets/f4b98687-e107-4067-bb83-856fa532f0b2" />


## High-Level Overview:
Helps prevent counterfeit luxury goods.

Teaches real-world supply chain use cases.

## RESULT : 
Thus, the smart contract that tracks the supply chain of luxury goods is successfully implemented and the output is verified.
