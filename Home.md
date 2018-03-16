**Relevant and Interesting Resources**

# Identity related example smart contracts: 

* [https://github.com/SmartIdentity/smartId-contracts](https://github.com/SmartIdentity/smartId-contracts)

# Identity related technologies

## uPort Hackathon Developer Resources

* For up to date information from the uPort team, see: [https://docs.google.com/document/d/1irukr4JpQmvWbguK7eQAg_DbpBbFxRIFNqfsLHwzTFE/edit#](https://docs.google.com/document/d/1irukr4JpQmvWbguK7eQAg_DbpBbFxRIFNqfsLHwzTFE/edit#)

* **Special video tutorial** for participants in the Computational Law + Blockchain Festival: [https://youtu.be/h7J-SYUOqeA](https://youtu.be/h7J-SYUOqeA)

### I. Developer Documentation

uPort Platform Specs: [https://github.com/uport-project/specs](https://www.google.com/url?q=https://github.com/uport-project/specs&sa=D&ust=1521147085728000&usg=AFQjCNHny9MAIzGzB6HPAozQ2KIf6IKYcQ)

Developer portal home page: [developer.uport.me](https://www.google.com/url?q=https://developer.uport.me/&sa=D&ust=1521147085729000&usg=AFQjCNFKStXnbzfT9gX1_ZIwM8RATsH5cg)

Guides & Tutorials: [developer.uport.me/guides.html](https://www.google.com/url?q=http://developer.uport.me/guides.html&sa=D&ust=1521147085729000&usg=AFQjCNGBgNLNFVfpPcg331mZsWBmONUoSA)

API Reference: [developer.uport.me/apidocs.html](https://www.google.com/url?q=http://developer.uport.me/apidocs.html&sa=D&ust=1521147085730000&usg=AFQjCNEJyMOGMLGWJjP4LpNaePy_HKb1bg)

User Flow Diagrams: [slides here](https://www.google.com/url?q=https://docs.google.com/presentation/d/1JaPVQwcAeQ6duclJbxsq6cHRP3UX-nWOLMGgtRKkDGY/edit%23slide%3Did.p&sa=D&ust=1521147085730000&usg=AFQjCNGR2FqjOTfe412BxuP2yoM_yZDdLA)

### II. Useful Tools & Demos

Ticket Demo

[https://github.com/uport-project/ticket-demo](https://www.google.com/url?q=https://github.com/uport-project/ticket-demo&sa=D&ust=1521147085731000&usg=AFQjCNHktgcjWfxNnu7arJ4oNAHeGdlxoA)

A basic dapp on the Kovan testnet. The app authenticates a user, then prompts the user to “buy” a ticket by signing a transaction in uPort, then issues a credential that counts as a ticket. The “verify” flow then requests the user’s ticket attestation and checks the signature to make sure it’s valid.

uPort/React Truffle Box

[http://truffleframework.com/boxes/react-uport](https://www.google.com/url?q=http://truffleframework.com/boxes/react-uport&sa=D&ust=1521147085733000&usg=AFQjCNFh2mwzUNTYYVxgRrLhJYAF-VptfA)

A simple React dashboard/site with uPort and Redux as project dependencies. Demonstrates how to setup a minimal viable project using the uPort AppManager and Smartphone Application. For a recently published guide review [Launch A Decentralized Identity Application using the Developer Friendly uPort/React Truffle Box](https://www.google.com/url?q=https://medium.com/@uPort/launch-a-decentralized-identity-application-using-the-developer-friendly-uport-react-truffle-box-95d1ddf176ea&sa=D&ust=1521147085733000&usg=AFQjCNFnsSBaz8DATvUHrGUY-hn6wXL0Rg)

Basic Shares Demo

[https://github.com/uport-project/demo](https://www.google.com/url?q=https://github.com/uport-project/demo&sa=D&ust=1521147085734000&usg=AFQjCNGoTtLBaAK1cltgVuKCTFyVUoft5g)

A basic dapp on the Rinkeby testnet. This straightforward demo authenticates the user, then lets them “buy shares” by signing a transaction. The user can then proceed to request one of three simple attestations from the demo app.

uPort Identity CLI

[https://github.com/uport-project/uport-cli-client](https://www.google.com/url?q=https://github.com/uport-project/uport-cli-client&sa=D&ust=1521147085735000&usg=AFQjCNFP4vhTLew_DxlnCPl9KCuHCctj8w)

A command-line tool to create uPort identities on any network, manage and edit DID Documents on IPFS.

uPort Javascript Client

[https://github.com/uport-project/uport-js-client](https://www.google.com/url?q=https://github.com/uport-project/uport-js-client&sa=D&ust=1521147085736000&usg=AFQjCNH9XR_lMyA3Nx9Z9SyFFDnqXdv03w)

A minimal javascript client implementation for identity creation, handling attestation data, and for use as a test client for developing applications.

uPort Connect Tutorial

[https://github.com/uport-project/uport-connect/blob/develop/tutorial/tutorial.md](https://www.google.com/url?q=https://github.com/uport-project/uport-connect/blob/develop/tutorial/tutorial.md&sa=D&ust=1521147085737000&usg=AFQjCNFdgzrhtx2wT10SW91W02XVwNAd7A)

A simple tutorial to demonstrate basic uPort functionality with your app. Using the uPort-connect library, the tutorial walks you through how to set up an application, authenticate users, initiate Ethereum transactions, and set a simple status message in a smart contract

uPort JS Tutorial

[https://github.com/uport-project/uport-js/blob/develop/tutorial/tutorial.md](https://www.google.com/url?q=https://github.com/uport-project/uport-js/blob/develop/tutorial/tutorial.md&sa=D&ust=1521147085738000&usg=AFQjCNFMiOoJree0FdS0NdImJd1VV-CoBg)

A tutorial to walk through creating, sending and requesting credentials to/from your users. Walks through creating an attestation on an application server and presenting that credential to your user to store in their uPort application. Then, demonstrates how to request specific credentials from your user’s set of data.

### III. Use Cases & Features

Here are a few of the uPort platform's core features for developers to leverage:

*   Simple onboarding and single sign-on to applications without passwords or security concerns
*   Issue and request signed statements in the form of user data: attestations, verifications, certificates, badges, and more
*   Digitally sign blockchain transactions, legal documents, and other types of user data with TouchID authentication

Some example applications:

*   Identity and document verification service: [uPort and the Brazil Ministry of Planning](https://www.google.com/url?q=https://www.ethnews.com/brazils-ministry-of-planning-reveals-ethereum-based-proof-of-concept-for-verifying-identity&sa=D&ust=1521147085740000&usg=AFQjCNHEfcK1klY_inYy4zz-NoqMkhikqQ)
*   Blockchain-based ID registration for citizens of Zug, Switzerland: [First citizen ID registered on Ethereum in Zug](https://www.google.com/url?q=https://medium.com/uport/first-official-registration-of-a-zug-citizen-on-ethereum-3554b5c2c238&sa=D&ust=1521147085741000&usg=AFQjCNF6A8hOjUJLE54avGKCWnOYXRCjzQ)
*   Issue badge verifying user attendance at a conference: uPort at [Ethereal SF](https://www.google.com/url?q=https://medium.com/uport/hunt-for-uport-treasure-at-ethereal-sf-e967f972bf8c&sa=D&ust=1521147085741000&usg=AFQjCNGVfJYbH3GuDgRph9HYotoyhqfofA)and [Devcon3](https://www.google.com/url?q=https://medium.com/uport/uport-at-devcon3-5fe8a5ec8256&sa=D&ust=1521147085742000&usg=AFQjCNFhHInEdiqhvW_6VFNwmy8lSjcKtA)

Potential Hackathon Ideas

*   Way for third parties to have verified identity status (e.g., link to social media accounts or URLs)
*   App to issue uPort credentials from one identity to another (e.g., topcoder badge that can be issued to hackathon participants)
*   Social or communication app, with closed network accessed with a uPort credential
*   App to verify credentials granted on a public blockchain
*   Issue tickets for access to events via uPort credentials
*   Simple user-friendly application for notarizing documents

--------------

More to follow!
