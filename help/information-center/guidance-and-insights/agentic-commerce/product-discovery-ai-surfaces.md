---
title: "Product Discovery on AI Surfaces"
description: "Learn how Adobe Commerce product facts and shopper-focused content help AI systems discover, understand, and recommend products that match shopper intent."
role: Admin, Developer, Leader, User
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
---

# Product discovery on AI surfaces

![Product catalog facts and shopper-focused narratives connect PDP enrichment and catalog enrichment to AI-assisted discovery](../../assets/guidance-and-insights/agentic-commerce-product-discovery-hero.svg "Product discovery on AI surfaces"){width="800"}

<table style="table-layout:auto">
<tr style="border: 0;">
   <td valign="middle" style="vertical-align: middle;"><img alt="Portrait of Alex Jose" src="../../assets/guidance-and-insights/alex-jose-profile-pic.png" width="96"><br><strong>Alex Jose</strong><br><em>Senior Product Manager</em></td>
</tr>
</table>

## Turn product catalog data into a strategic asset for AI discovery and customer acquisition

Imagine a shopper looking for a new sofa. Rather than visiting multiple furniture websites, navigating categories, and comparing product specifications, they ask an AI assistant:

>[!BEGINSHADEBOX]

"I need a comfortable, stain-resistant sofa for a small apartment that can withstand two dogs, costs under $1,500, and is available in light gray."

>[!ENDSHADEBOX]

Within seconds, the shopper receives a curated set of product recommendations.

Your catalog might contain exactly what this shopper needs. But if the AI assistant fails to access your product's characteristics or understand how they address the shopper's needs, your product may never enter the consideration set.

The opportunity to influence a purchasing decision can be lost before the shopper even visits your storefront.

Adobe's [October 2026 research](https://business.adobe.com/blog/ai-traffic-higher-revenue-per-visit-retail-holiday) shows AI-referred traffic to US retail websites grew 71% year over year in September 2026. These visits generated 83% more revenue per visit than traffic from non-AI sources.

For commerce businesses, this represents more than an emerging source of traffic. It introduces a new competitive environment where the ability of AI systems to discover, understand, and recommend products becomes increasingly important to customer acquisition.

## Shoppers describe problems. AI discovers products

Traditional product discovery often requires shoppers to translate their needs into product terminology. They identify a category, search for keywords, apply filters, and evaluate individual products.

Conversational AI changes this dynamic. Shoppers can describe their desired outcome, personal circumstances, preferences, and constraints without necessarily knowing which products or technical specifications address them.

![A two-column comparison infographic contrasts traditional keyword-based product discovery with AI-driven discovery for waterproof trail shoes. Blue and orange panels show manual product comparison versus an AI assistant filtering for waterproofing, trail suitability, ankle support, and a price under $150, with a bottom banner noting growing responsibility for product suitability.](../../assets/guidance-and-insights/agentic-commerce-keyword-vs-intent-discovery.png){width="800" zoomable="yes"}

*Figure 1. From keyword search to intent-driven discovery.*

Consider how this manifests across different industries:

- Each query combines multiple dimensions of intent: functional requirements, intended use, environmental conditions, personal preferences, and commercial constraints.
- The shopper no longer needs to understand the product catalog to discover the right product. Instead, the AI assistant needs to understand the product catalog to serve the shopper.

This shifts a significant part of product evaluation from the shopper to the AI assistant.

## Unbranded product discovery: expanding your addressable audience

One of the most significant commercial opportunities in AI-driven product discovery lies in unbranded queries.

When a shopper searches for a specific brand or product, they have already established some level of awareness. When they describe a problem without specifying a brand, the consideration set remains open.

Consider these two queries:

- Branded: "Which sofa from Brand A is best for pet owners?"
- Unbranded: "What is the best modular sofa for a household with two large dogs?"

The second query creates an opportunity for brands the shopper may never have heard of.

![Infographic compares branded discovery (blue) with unbranded discovery (peach) to show how broad sofa searches can help shoppers find options beyond familiar brands. Arrows trace each path: Brand A searches show three sofas priced $1,299–$1,699, while a modular-sofa query for a household with two large dogs surfaces pet-friendly options from multiple brands, priced $1,399–$1,599.](../../assets/guidance-and-insights/agentic-commerce-branded-vs-unbranded-discovery.png){width="800" zoomable="yes"}

*Figure 2. Branded versus unbranded discovery.*

For emerging brands, this creates opportunities to compete beyond established brand recognition. For established businesses, it creates opportunities to reach new customer segments and introduce existing products into purchasing scenarios they may not have traditionally targeted.

A manufacturer selling durable commercial equipment, for example, could become relevant to a small business owner who understands their operational requirements but is unfamiliar with the manufacturers that serve that market.

Product characteristics and their relevance to shopper intent become important competitive differentiators.

But realizing this opportunity requires addressing two fundamental gaps in how product information is communicated to AI.

## Two challenges limiting product discovery on AI surfaces

### Product information is visible to shoppers, but not necessarily to AI

Commerce businesses invest heavily in creating rich, interactive storefront experiences. Product detail pages often contain extensive information distributed across variant selectors, expandable sections, sizing guides, configuration tools, pop-ups, and linked resources.

These experiences work well for human shoppers. However, AI crawlers may not interact with these components or retrieve dynamically loaded information in the same way.

Consider a configurable commercial convection oven.

Its product detail page contains information about electrical configurations, compatible sheet pan sizes, capacity, dimensions, and available accessories. Some information is displayed only after selecting a configuration, while other specifications are available through expandable sections.

An AI crawler might retrieve the product name, description, and price without accessing the configuration-specific details.

![A mockup comparing product information visible to shoppers with data an AI crawler can retrieve for a $1,499 commercial convection oven. Shopper view lists 208 V and half-size sheet-pan capacity, while crawl data marks voltage and tray compatibility as "Not found," prompting a warning that key details are missing.](../../assets/guidance-and-insights/agentic-commerce-product-information-ai-accessibility.png){width="800" zoomable="yes"}

*Figure 3. When product information is visible to shoppers but not to AI.*

When a café owner asks for a countertop oven compatible with a 208 V electrical connection, the assistant may overlook an otherwise suitable product because it cannot establish whether the required configuration exists.

The merchant does not have a product assortment issue. They have a product information accessibility problem.

Traditional structured data remains important, but merchants should also consider whether the depth of information exposed accurately represents the complexity of their products.

This complexity becomes significant for businesses with configurable products, extensive variant combinations, or specification-intensive catalogs.

### Product specifications do not always communicate product value

Even when AI systems can access product information, a second challenge remains: understanding why the product is relevant to a particular shopper.

Product catalogs are often organized around technical characteristics, operational classifications, and standardized attributes. Shoppers, however, express demand through problems, experiences, and desired outcomes.

Consider the following furniture product:

Original product name: Three-seat modular sofa

Product attributes:

- Width: 82 inches
- Upholstery: Performance fabric
- Covers: Removable and machine-washable
- Configuration: Modular
- Color: Light gray

A shopper might ask:

>[!BEGINSHADEBOX]

"I'm moving into a small apartment and need a sofa that's easy to clean and can adapt if I move into a larger home."

>[!ENDSHADEBOX]

A product description that communicates this relationship might read:

>[!BEGINSHADEBOX]

"A compact modular sofa designed for smaller living spaces, with removable, machine-washable covers for easier everyday cleaning. Its modular configuration provides flexibility to rearrange seating as your living space changes."

>[!ENDSHADEBOX]

![This three-column infographic shows how a light-gray modular sofa's product attributes translate into shopper value, moving from "Product attributes" through "What these attributes mean" to "Shopper intent." Blue and orange panels connect details such as 82-inch width, performance fabric, removable covers, machine washability, and modular configuration to benefits like fitting small spaces and adapting to changing needs, ending with a shopper seeking an easy-to-clean sofa for a small apartment.](../../assets/guidance-and-insights/agentic-commerce-product-attributes-shopper-value.png){width="800" zoomable="yes"}

*Figure 4. From technical attributes to shopper value.*

The underlying product has not changed. What has changed is how explicitly its value is communicated.

This distinction matters. AI systems should not have to rely entirelyon inference to determine what problems a product solves. Clear, factually grounded product descriptions can reduce ambiguity and improve how products are matched to relevant needs.

The objective is not to generate longer descriptions or add more keywords. It is to communicate meaningful relationships between product characteristics, benefits, and intended use.

## Preparing your product catalog for AI-driven discovery with Adobe Commerce

An effective product discovery strategy requires both accessible product facts and meaningful product narratives.

Adobe Commerce addresses these complementary requirements through two native capabilities: Product Detail Page (PDP) Enrichment and Catalog Enrichment.

![A three-panel infographic explains how blue PDP Enrichment improves product accessibility and orange Catalog Enrichment improves product understanding for AI-driven product discovery, with an Adobe Commerce catalog at the center. Blue and orange cards list product facts, attributes, variants, pricing, inventory, shopper-focused descriptions, benefits, and review updates; a bottom banner says accessible facts and meaningful narratives improve discovery.](../../assets/guidance-and-insights/agentic-commerce-product-discovery-enrichment.png){width="800" zoomable="yes"}

*Figure 5. Two complementary approaches to AI-driven product discovery.*

### PDP Enrichment: make your product characteristics discoverable

[Product Detail Page Enrichment](https://experienceleague.adobe.com/en/docs/commerce-admin/ai-product-discovery/pdp-enrichment/pdp-enrichment) helps AI crawlers access a more complete representation of the information available in your commerce catalog.

Adobe Commerce generates a structured product data payload containing information such as product attributes, specifications, variants, options, and category relationships.

Through Optimize at Edge technology, this information is made accessible to AI crawlers without changing the human-visible storefront experience.

Consider a footwear merchant selling a trail running shoe with multiple size, color, and material configurations.

Rather than relying on an AI crawler to interact with individual variant selectors, PDP Enrichment provides a structured representation of the relevant product characteristics and configurations.

![A three-panel infographic shows how PDP Enrichment makes Adobe Commerce product data accessible to AI while preserving human shoppers' storefront experience. Blue and orange panels trace TrailGuard Running Shoe facts—from hidden product data to structured product details—using arrows to show unchanged shopper views and an AI crawler's access to attributes such as price, material, and inventory.](../../assets/guidance-and-insights/agentic-commerce-pdp-enrichment-ai-accessibility.png){width="800" zoomable="yes"}

*Figure 6. PDP Enrichment makes product facts accessible to AI.*

For merchants, this helps:

- Maximize the accessibility of product information to AI crawlers.
- Improve the representation of complex products and their available configurations.
- Enable AI systems to evaluate products against more detailed shopper requirements without redesigning the storefront.

### Catalog Enrichment: connect product characteristics to shopper intent

[Catalog Enrichment](https://experienceleague.adobe.com/en/docs/commerce-admin/ai-product-discovery/catalog-enrichment/catalog-enrichment) helps merchants improve how products are understood by transforming existing product information into shopper-focused names and descriptions.

The capability uses catalog information to generate content that communicates product benefits, capabilities, and real-world applications.

Consider a merchant selling a commercial convection oven. Its technical attributes include a countertop form factor, half-size sheet pan compatibility, and a 208 V electrical configuration.

An enriched description can explicitly communicate its suitability for commercial kitchens with limited installation space and compatible electrical infrastructure.

This makes the product's potential application clearer to both shoppers and AI assistants without introducing unsupported product claims.

Unlike PDP Enrichment, approved Catalog Enrichment changes are written directly to the Adobe Commerce catalog. Storefronts and other sales channels consuming these fields communicate the same improved product content.

Merchants retain control over the process by reviewing, editing, and approving suggested changes before deployment.

![This infographic compares a product listing before and after catalog enrichment, showing a half-size convection oven with 208 V power, half-sheet-pan capacity, and stainless-steel construction. Blue and orange panels contrast sparse specifications with a detailed description for space-constrained kitchens, highlighting how clearer product details connect buyer needs to product value.](../../assets/guidance-and-insights/agentic-commerce-catalog-enrichment-shopper-intent.png){width="800" zoomable="yes"}

*Figure 7. Catalog Enrichment improves how products are understood.*

## Make product discovery an ongoing merchandising discipline

Shopper needs are not static. Seasonal events, changing preferences, emerging use cases, and new products continually create opportunities for discovery.

A furniture merchant preparing for the back-to-school season may prioritize compact desks and seating suitable for student accommodation. A footwear merchant preparing for winter may focus on products with verified weather-resistant characteristics.

[Brand Governance](https://experienceleague.adobe.com/en/docs/commerce-admin/ai-product-discovery/catalog-enrichment/brand-governance) allows merchants to define requirements for generated catalog content, including tone, terminology, capitalization, and campaign-specific rules. Adobe Commerce enables merchants to prioritize enrichment through agentic traffic signals or manually select products for specific business initiatives.

This makes product enrichment an ongoing, merchant-controlled activity rather than a one-time content optimization exercise.

![Infographic diagram presents Product Discovery Lifecycle as a continuous, merchant-controlled workflow for AI-driven product discovery. Blue arrows connect six stages—Identify, Generate, Review, Edit, Deploy, and Validate—while side panels highlight agentic traffic signals, enrichment, brand governance, and merchant prioritization of seasonal campaigns and high-intent SKUs.](../../assets/guidance-and-insights/agentic-commerce-product-discovery-lifecycle.png){width="800" zoomable="yes"}

*Figure 8. Product discovery as an ongoing merchandising discipline.*

## Start preparing your storefront for AI-driven product discovery

Explore the [capabilities in Adobe Commerce](https://experienceleague.adobe.com/en/docs/commerce-admin/ai-product-discovery/guide-overview) to get started:

- [Product Detail Page Enrichment](https://experienceleague.adobe.com/en/docs/commerce-admin/ai-product-discovery/pdp-enrichment/pdp-enrichment): Make structured product characteristics accessible to AI crawlers.
- [Catalog Enrichment](https://experienceleague.adobe.com/en/docs/commerce-admin/ai-product-discovery/catalog-enrichment/catalog-enrichment): Improve product names and descriptions to align better with shopper intent.

Commerce businesses can begin by evaluating their catalogs against three fundamental questions:

- *AI visibility*: Can AI crawlers retrieve the product facts and configurations that differentiate your assortment? To validate how much of your PDP content is AI crawlable, install the [[!DNL AI Content Visibility Checker powered by Adobe Brand Visibility]](https://chromewebstore.google.com/detail/ai-content-visibility-che/jbjngahjjdgonbeinjlepfamjdmdcbcc?hl=en).
- *Relevance*: Do product names and descriptions clearly communicate the problems your products solve and the shoppers they serve?
- *Operational readiness*: Can your organization continuously improve product content at scale while maintaining accuracy and brand consistency?
