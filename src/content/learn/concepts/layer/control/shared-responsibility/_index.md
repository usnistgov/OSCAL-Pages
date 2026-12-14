---
title: Shared Responsibility Model
heading: "OSCAL Control Layer: Shared Responsibility Model (SRM) Prototype"
description: ...
weight: 60
toc:
  enabled: true
---


<!-- 
| SRM Schema | SRM Converters | Reference |
|:--- |:--- |:--- |
| [JSON Schema]() | [XML to JSON Converter]()<br />([How do I use this?](https://github.com/usnistgov/OSCAL/blob/main/build/README.md#converters)) | [Outline](https://pages.nist.gov/OSCAL-Reference/models/prototype-shared-responsibility-model/shared-responsibility/json-outline/)<br />[Reference](https://pages.nist.gov/OSCAL-Reference/models/prototype-shared-responsibility-model/shared-responsibility/json-reference/)<br />[Index](https://pages.nist.gov/OSCAL-Reference/models/prototype-shared-responsibility-model/shared-responsibility/json-index/) |
| [XML Schema]() | [JSON to XML Converter]()<br />([How do I use this?](https://github.com/usnistgov/OSCAL/blob/main/build/README.md#converters)) | [Outline](https://pages.nist.gov/OSCAL-Reference/models/prototype-shared-responsibility-model/shared-responsibility/xml-outline/)<br />[Reference](https://pages.nist.gov/OSCAL-Reference/models/prototype-shared-responsibility-model/shared-responsibility/xml-reference/)<br />[Index](https://pages.nist.gov/OSCAL-Reference/models/prototype-shared-responsibility-model/shared-responsibility/xml-index/) | 
-->

## Purpose
The [Shared Responsibility Model (SRM)](https://pages.nist.gov/OSCAL-Reference/models/prototype-shared-responsibility-model/) is a prototype for representing how responsibility for implementing security controls is distributed among stakeholders in a machine-readable format. It supports agencies, assessors, and governance, risk, and compliance (GRC) tools in documenting responsibilities across multiple owners and system components. The OSCAL SRM aims to standardize these responsibility boundaries and enable stakeholders to exchange control-related data consistently.


## Key Concept
The [Shared Responsibility Model (SRM) prototype](https://pages.nist.gov/OSCAL-Reference/models/prototype-shared-responsibility-model/) supports the representation and exchange of control responsibility across leveraged systems in JSON, XML, or YAML. It models the relationship between a leveraged (provider) system within an authorization boundary and a leveraging (consumer) system built on or using its services. The SRM operates at the component level and uses by-component entries within implemented requirement statements to assign responsibility to specific technical services, software, or policies rather than to a system as a whole.

The SRM allows for end-to-end traceability by linking directly to a provider's SSP using link references and by-component UUIDs, allowing GRC tools to validate whether all stakeholder obligations are accounted for without manual re-entry.

The prototype organizes shared control obligations into four primary data assemblies:
1. **Provided:** Capabilities, components, and control implementations supplied directly by the leveraged system, such as a cloud service provider, that a leveraging system can rely on.
2. **Responsibilities:** Actions, configurations, or control requirements that the leveraged system assigns to the leveraging system for implementation.
3. **Inherited:** Controls or partial control implementations that the leveraging system formally inherits from the authorization of the underlying leveraged system.
4. **Satisfied:** Evidence showing how the leveraging system fulfills the responsibilities assigned by the provider and completes the shared control implementation.



## Model Overview
{{% usa-grid-container class="padding-x-0" %}}
{{% usa-grid-row %}}
{{% usa-grid-column class="grid-col-fill" %}}
An OSCAL shared responsibility model prototype is organized as follows:
- **Metadata**: Metadata syntax is identical and required in all OSCAL models. It includes information such as the document's title, publication version, publication date, and OSCAL version. Metadata is also used to define roles, parties (people, teams and organizations), and locations.
- **Source SSP**: The Source SSP identifies the underlying leveraged System Security Plan (SSP) from which the shared responsibility model details and inheritable capabilities are derived. This essentially identifies where the package comes from.
- **Control Implementation**: The Control Implementation assembly defines how the leveraged system satisfies the security controls and how those implementations are split between the provider and the leveraging customer. This contains the actual inheritance mechanics and control-by-control rules.
- **Back Matter**: Back matter syntax is identical in all OSCAL models. It is used for attachments, citations, and embedded content such as graphics.
{{% /usa-grid-column %}}
{{% usa-grid-column class="grid-col-auto" %}}
{{<figure src="shared-responsibility.jpg" alt="A diagram depicting the shared responsibility model prototype. As described in the text, within the larger shared responsibility model box, it shows a metadata at the top, followed by a source SSP box, control implementation box, and finally a back matter box." width="275" class="maxw-full margin-top-0">}}
{{% /usa-grid-column %}}
{{% /usa-grid-row %}}
{{% /usa-grid-container %}}