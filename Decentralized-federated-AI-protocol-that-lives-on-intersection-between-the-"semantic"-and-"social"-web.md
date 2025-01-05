**A protocol for these types of AI would have to adhere to some core principles:**
- Configuration completely stored on a knowledge-graph (like Wikidata.org)
- Available through ActivityPub for user requests
- Certain coordination happens through ActivityPub for other AI agents to join
- Consensus-oriented data-sharing: user can give the AI agent access to their personal data for example through technology like SOLID pods

Programs that operate on the intersection between social and semantic web are here called "mycerial", because together they form a mycelium network.

Goal: Mycelium Network Protocol (MNP), which builds on the ActivityPub-Protocol, the RDF-notation and decentralized federated learning protocols/evolutionary algorithms.

A myeclium program "lives" on semantic/linked data defined by RDF. That's like the backend in traditional applications. Its available to users through ActivityPub. The basic communication between other mycelium programs also goes over ActivityPub but builds on other federated learning protocols like ?.

For example, a fungus-app would load its data from a certain point on the semantic web. This data it would get from scraping certain parts of the social web (for example a certain hashtag). There it would also find other fungi that are currently active and would anounce itself to join the calculation. Occasionally, calculation results would be written back to the semantic web. At the same time, the mycelium network would be available to users through ActivityPub. Even the protocol for training itself would be configurable, also, users could make their own data available for training by anouncing it under the hashtag, for example by making their SOLID pod available.

Open question:
- Specification of this protocol.
- How are updates send? Probably not all over ActivityPub (there needs to be a better solution here).
- When and how are the information written back to the semantic web (much of the information should be openly available)
- Related to the last question: other fungus apps need to easily join, this needs to be always taken into account
- There doesn't exist a WWW-protocol (only HTTP/HTTPS) - what is actually the protocol to enable the mycelium web/mycelium network/world wide wood? -> Its a protocol for collaboration between semantic/social web agents -> Semantic-/Social-Web Agent Coordination Protocol (SACP)