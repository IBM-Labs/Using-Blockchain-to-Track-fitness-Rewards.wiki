Welcome to the Using-Blockchain-to-Track-fitness-Rewards wiki!

# Short Name

Using Blockchain to Track Fitness Rewards

# Short Description

This pattern uses a Hyperledger Fabric blockchain to track and trace fitness rewards.

# Offering Type

Emerging Tech (Blockchain + FinTech + IoT)

# Introduction

xxxxxx

# Author

* Chris Tyler

# Code

https://github.com/IBM/Using-Blockchain-to-Track-fitness-Rewards

# Video

https://youtu.be/zCoEQiuNONA

# Overview

One of the biggest challenges Fitness Clubs face is maintaining members. It is always cheaper to keep a member than attract new members. To retain members, some clubs will offer loyalty programs, but oftentimes, those are ineffective because they may provide future free months or potentially offer a discount to friends and family. Sometimes, the program only rewards members when they refer friends to the club.

In order to make loyalty more effective, there are a few things that will improve the programs:

Rewards for working out incentivizes members to use the facilities
Ability to use their rewards more frequently and for more valuable purchases
Visibility into their rewards lends trust to the program

With the Fitcoin app, a Fitness Club can add new members. For active members, you can simulate those members receiving rewards points, redeeming rewards points, and viewing their rewards points history. Clubs can also inactivate members to simulate members cancelling their memberships, something we hope never happens.  This creates a whole ecosystem around the club and a sense of community.

# Flow

[architecture diagram](https://github.com/IBM/SecuringArt-using-Blockchain-DigitalCertificates/tree/master/readme-images/auction-diagram.png)

1. Teardown any existing networks, remove any existing containers or images lying around
2. Launch the Hyperledger Fabric network
3. Launch the Node.js application (Rest Server wrapper of top of the NodeSDK API)
4. Create the channel myChannel
5. Install and instantiate the auction chaincode
6. Invoke a transaction where the Node.js app transforms a base 64 encrypted image into a string format
7. Store the encrypted image image on the Blockchain ledger
8. Query ledger to get the image data by its imageID and save the image as a Thumbnail in a public folder

# Included components
* [Hyperledger Composer v0.19.4](https://hyperledger.github.io/composer/latest/) Hyperledger Composer is an extensive, open development toolset and framework to make developing blockchain applications easier
* [Hyperledger Fabric v1.1](https://hyperledger-fabric.readthedocs.io) Hyperledger Fabric is a platform for distributed ledger solutions, underpinned by a modular architecture delivering high degrees of confidentiality, resiliency, flexibility and scalability.

# Featured technologies

* [Hyperledger Node.js SDK](https://github.com/hyperledger/fabric-sdk-node)
* [jq](https://stedolan.github.io/jq/):  a lightweight and flexible command-line JSON processor
* [Docker](https://www.docker.com/): 17.09.x or higher
* [Docker Compose](https://docs.docker.com/compose/): 1.16.1 or higher
* [Node.js](https://docs.docker.com/compose/): v8.9.0 or higher

# Blog
XXXXX

## Blog Title
xxxxxx

## Blog Author
Laura Bennett

## Blog Content

xxxxxx

# Links
* [IBM Blockchain - Marbles demo](https://github.com/IBM-Blockchain/marbles)
* [Hyperledger Composer](https://hyperledger.github.io/composer/latest/index.html)

