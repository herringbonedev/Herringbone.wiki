## Framework

Herringbone is a framework designed to let you build only the SIEM or Log Management capabilities you truly want and need. Each element is built around two core principles:

1. Independence – no element relies on another to function. 
2. Interoperability – every element exposes universal inputs and outputs, making it easy to connect with anything you choose, including other Herringbone elements or external systems.

With these two principles, you can host Herringbone components wherever you need them. Although the framework is designed, built, and tested on vanilla Kubernetes, nothing prevents you from running receivers as standalone containers, distributed across multiple cloud providers and networks. As long as they share a common database for storing data, the system works seamlessly.

This gives you the freedom to assemble a solution that’s lightweight, modular, and tailored to your mission.

## Elements (formerly Apps) and Units

Herringbone is built from modular elements, each designed to perform a specific task. You can deploy elements individually as needed, following the framework’s principles.

Elements combine to form Units, which define the broader mission they are meant to accomplish. For example, the Detection Engine is a Unit composed of two elements: Ruleset and Detector. On their own, these elements don’t function as a full detection system. But together, the Ruleset manages detection rules, while the Detector applies those rules to incoming data, identifying matches and alerting the end user. Combined, they operate as a complete Detection Engine.

You don’t need to deploy an entire Unit of elements, only the ones you actually need, if any at all.

## Mind

This is a special Unit composed of AI-powered elements. The models within these components are designed to be interchangeable, giving you the flexibility to BYOM (Bring Your Own Model). With Mind elements, the strength and accuracy of your Herringbone deployment scales directly with the quality of the models you choose to integrate.