<p>Organization: Vechain / DNV-GL</p>
<p>Challenge Owner Name: Arnaud Bauer arnaud.bauer@vechain.org </p>

### [Video Link](https://vimeo.com/367474390/edec31e55e)

## Challenge Statement:
Seafood traceability can be challenging due to the diverse geographies, species and means of production. High-value seafood further complicates this situation because there is an even greater incentive for fraud. High-value seafood items need a digital passport which can provide transparent proof of their movement through the supply without exposing commercially sensitive information. 
### Background:
In the last decade, a wide range of drivers within the seafood sector have encouraged greater adoption of traceability beyond the primary uses cases of food safety and inventory management. One of those drivers has been a need to reliably proving the chain of ownership of a product over its lifecycle. This challenge calls for a solution which can communicate chain of ownership in an inherently trustworthy manner. 

At each step in the seafood supply chain, ownership data elements need to be captured, timestamped and written in a such that it can be shared to other stakeholders. 

Find below the critical components regarding the ownership transfer:
Transfer Methods:
* Initial owner: A
* New owner: B

Types of Transfer
* Type 1
  * Directly transfer. Transaction on blockchain. 
  * E.g., A transfer a product’s ownership to B’s address.
* Type 2
  * A approve 3Party to transfer. 3party  transferFrom A to B.
  * E,g., A approve 3party who can transfer its products’ ownership to B. 3party then transferFrom A to B
* Type 3
  * B applyFor A’s Product’s ID. A transfer to B’s address.
  * E.g., B apply for A’s Product’s ID. A transfer to B’s address.

![VeChain](https://i.imgur.com/FgaKzo8.png) 


While many seafood products can undergo lengthy supply chains, multiple transformations and a series of ownership changes, it’s generally recognized that high-value seafood supply chains can be much simpler. This challenge chooses to focus on the high-value seafood because the greater incentive for fraud justifies an added layer security.

### Possible Solution:
A successful solution will resemble a conceptual or actual technological Decentralized App or Wallet that enables parties to transfer the product ownership as a transparent digital asset

Additionally, customer entities that purchase seafood products need access to a high-level output of ownership transfer and immutable timestamp when the action was performed (example: using a QR-Code and a product landing page). Suggested Elements to include:
* High-level output of catch location could be FAO Major Fishing Areas, the cumulative list of Exclusive Economic Zones (EEZs), or US Seafood Import Monitoring Program (SIMP) Ocean Geographic Codes
* Each identity information “Company passport” linked to the ownership history need to be shown on the portal;
* Possibilities to Build additional smart contracts for additional non-fungible token use cases;

### Resources:
* [Vechain Github](https://github.com/vechain)
* [Vechain Wallet Sdk](https://github.com/vechain/wallet-Android-sdk)
* [Vechain Connex](https://github.com/vechain/connex)
  * Connex is the standard interface to connect VeChain apps with VeChain blockchain and user. Connex is a set of well-designed APIs for developers, with injected Connex Object in web applications they can easily build decentralized applications.
* [Vechain Thor Sync Browser](https://github.com/vechain/thor-sync.electron)
  * Sync provides a seamless experience for users and developers. which is designed to provide the superior user experiences for dApps on the VeChainThor blockchain. It serves as the dApp environment to provide unlimited potential for developers and users.
* [Inspector](https://inspector.vecha.in/#/contracts) (to open with Sync Browser)
  * A tool that allows you to deploy and interact with the contract.
* [Vechain Fungible Token Standard](https://github.com/vechain/VIPs/blob/master/vips/VIP-180.md)
* [Vechain Non-Fungible Token Standard](https://github.com/vechain/VIPs/blob/master/vips/VIP-181.md)
* [VechainThor Node Token example](https://github.com/vechain/ThorNode-contracts)
 
* [How to develop on VeChainThor blockchain](https://medium.com/@abyteahead/how-to-develop-a-dapp-on-vechain-i-intro-86ccc48ef079)


* [Development resources](https://doc.vechainworld.io/docs)

Tech Support:
* https://twitter.com/vechaindev
* https://t.me/VeChainDevCommunity
* https://gitter.im/vechain/thor