<p>Organization: Vechain / DNV-GL</p>
<p>Challenge Owner Name: Arnaud Bauer arnaud.bauer@vechain.org </p>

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

 


While many seafood products can undergo lengthy supply chains, multiple transformations and a series of ownership changes, it’s generally recognized that high-value seafood supply chains can be much simpler. This challenge chooses to focus on the high-value seafood because the greater incentive for fraud justifies an added layer security.

### Possible Solution:
Consider the case where a vessel owner does not know whom will purchase their catch. Could there be a service where they store the Catch and Landing events in EPCIS format with all required KDEs in a public blockchain and make it discoverable through a unique identifier that is affixed to either the catch certificate, container or individual fish (for large, valuable fish). The buyer can then pay for access to the information stored on the Blockchain via smart contract, where the seller is notified, authorizes and receives payment for the pedigree information.
Open, public blockchains are intended for a wide variety of use cases. Given their decentralized architecture, low cost for supply chain partners, and immutability, it may be an ideal data exchange protocol for testing the EPCIS schema’s interoperability. The challenge consists of devising an Ethereum application for importing and exporting seafood traceability data between Electronic Resource Planning software (e.g. Oracle, SAP) based on the outputs of the GDST including a standardized list of elements defined by the Global Dialogue (the Basic Universal List of KDEs). The goal is to enable middle and end supply chain partners to query the network using the product’s unique identifier and find the pertinent traceability data to mitigate liabilities such as seafood fraud or illegal product introduced in the supply chain.
### Resources:
* [EPCIS Standard 1.2](https://www.gs1.org/sites/default/files/docs/epc/EPCIS-Standard-1.2-r-2016-09-29.pdf)
* [EPCIS and CBV (Core Business Vocabulary) Implementation Guide](https://www.gs1.org/docs/epc/EPCIS_Guideline.pdf)
* [Ethereum](https://www.ethereum.org)
* [BUL KDE v4](https://www.dropbox.com/sm/password?cont=https%3A%2F%2Fwww.dropbox.com%2Fs%2Fhur9vutc3l888uz%2FGDST%2520WG2%2520Pilot%2520EPCIS%2520-%2520KDE%2520Xref.xlsx%3Fdl%3D0&content_id=AJa1G7xp8yh6cq6J08QsnUgMLqjYZlY-kJE)