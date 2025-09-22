## Framework

Herringbone is a framework designed to let you build only the SIEM or Log Management capabilities you truly want and need. Each element is built around two core principles:

1. Independence – no element relies on another to function. 
2. Interoperability – every element exposes universal inputs and outputs, making it easy to connect with anything you choose, including other Herringbone elements or external systems.

This gives you the freedom to assemble a solution that’s lightweight, modular, and tailored to your mission.

Thanks to these two principles, you can host Herringbone components wherever you need them. Although the framework is designed, built, and tested on vanilla Kubernetes, nothing prevents you from running receivers as standalone containers, distributed across multiple cloud providers and networks. As long as they share a common database for storing data, the system works seamlessly.