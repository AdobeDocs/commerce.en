---
title: Stop Unwanted Traffic with Advanced Security
description: Learn about Advanced Security for Adobe Commerce on Cloud Infrastructure, what it protects, what it does not, and why it needs configuration to be effective.
role: Leader, Admin
feature: Cloud, Security
recommendations: noCatalog
badgePaas: label="PaaS only" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) only."
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
role_v2:
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
---

# Advanced Security: stop unwanted traffic before it reaches your store

<table style="table-layout:auto">
<tr style="border: 0;">
   <td valign="middle" style="vertical-align: middle;"><img alt="Portrait of Matt Johnson" src="../assets/implementation-guides/advanced-security-author-avatar-mjohnson.jpeg" width="96"><br><strong>Matt Johnson</strong><br><em>Principal Product Manager</em></td>
</tr>
</table>

Adobe Commerce Advanced Security is an optional add-on that helps protect your Adobe Commerce on Cloud Infrastructure storefront from automated and high-volume traffic. This traffic can disrupt sales, slow your site, and put customers and their data at risk. Advanced Security adds three protections at the network edge, before traffic reaches your store: bot management, advanced rate limiting, and Layer 7 (application-layer) DDoS protection. Advanced Security is powered by Fastly, the content delivery network (CDN) that already serves your Commerce on Cloud storefront.

This page explains, at a business level, what Advanced Security does, what it does not do, and what you need to do to get the most from it. For technical details, see the [Adobe Commerce Advanced Security](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/advanced-security) guide.

>[!BEGINSHADEBOX]

**Three things to know before you start**

1. **Advanced Security is available for Adobe Commerce on Cloud Infrastructure (PaaS) only.** It requires an active Commerce on Cloud Infrastructure subscription and is available at an additional cost.

1. **Enabling it is the first step, not the last.** Advanced Security starts with a baseline of protection. To be effective for your storefront, your bot management and rate limiting rules need to be configured for your traffic and use case.

1. **It is one layer of security, not all of your security.** Advanced Security protects your storefront from bot traffic if configured with rate limiting, dynamic, or browser challenges based on the traffic pattern. It works alongside your other security protections and practices and does not replace them.

>[!ENDSHADEBOX]

## What Advanced Security does

Advanced Security focuses on traffic that arrives at your storefront, and on deciding what to do with it before it reaches your store.

- **Bot management**—Distinguishes helpful automated visitors, such as search engine crawlers, from harmful ones, and decides how to handle each: allow, block, challenge, or limit. It helps with automated login attempts, account takeover and fake account creation, card testing, content scraping, inventory hoarding, and unwanted AI crawlers.

- **Advanced rate limiting**—Limits how often a visitor can repeat requests to specific pages, APIs, and resources. It is most useful when unwanted traffic is spread across many addresses and cannot be stopped by blocking individual IPs.

- **Layer 7 DDoS protection**—Absorbs floods of requests designed to overwhelm your storefront, working automatically at the edge. This builds on the Layer 3 and 4 DDoS protection already included with Commerce on Cloud Infrastructure.

## Enabling Advanced Security is the first step {#enabling-advanced-security-is-the-first-step}

When Adobe enables Advanced Security on your project, the service is activated and a baseline policy is applied. This includes blocking traffic that is classified as a suspected bad bot in `sigsci_tags`, which you can view in New Relic. If any other traffic needs to be blocked based on `sigsci_tags`, additional rules need to be added.

Bot management and rate limiting are different and need to be customized. Every storefront has its own traffic, pages, and risks. To get the protection you expect, these rules need to be tailored to yours, for example:

- Which pages and APIs attract the most unwanted traffic, such as login, account creation, checkout, search, or product pages.

- What kind of activity you are seeing, such as repeated login attempts, content scraping, or fake account sign-ups.

- How you want each kind of traffic handled: blocked, challenged, limited, or allowed.

- How you want to treat AI crawlers and fetchers that access your content.

Until this configuration is complete, your store has baseline protection only, and you may still see unwanted traffic. Advanced Security is not a switch you turn on and forget. Review it regularly, because attack patterns change over time.

Layer 7 DDoS protection works automatically and does not need configuration.

>[!NOTE]
>
>**How configuration works today and what is planned.** Currently, you request configuration changes through an [Adobe Commerce Support ticket](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket), and the Support team implements them. In Q1 2027, Adobe plans to release a self-service interface in the Fastly module for Adobe Commerce, so you can manage your own bot rules.

## Work with Advanced Security

1. **Assess your needs.** Use the [Adobe Commerce Traffic Insights](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview) app in New Relic to review your traffic and bot patterns, and talk with your Adobe Account team about whether Advanced Security fits.

1. **Purchase.** Contact your Adobe Account team or Adobe Sales representative.

1. **Request enablement.** Submit a support ticket that includes your Commerce on Cloud Infrastructure project ID and the environments to enable, for example Production and Staging. Enablement is usually completed within a few business days, and Adobe confirms which protections are active.

1. **Request configuration for your use case.** Submit a support ticket that describes what you are seeing and what you want to protect: the affected pages or APIs, the type of activity, and how you want it handled. Support configures the rules with you.

1. **Monitor and refine.** Security events appear in the CDN logs forwarded to your [New Relic account](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/monitor/new-relic/log-management). Review them regularly and submit a ticket whenever you need rules adjusted. Once the self-service interface is available, you can make these changes yourself.

>[!TIP]
>
>When you request configuration, include examples from your New Relic logs and the dates and pages affected. Specific details help Support set up rules that fit your storefront.

## What is included and what is not

Advanced Security is one layer in a broader security approach. The following tables group capabilities into what Advanced Security adds, what is already included with Commerce on Cloud Infrastructure, and what remains outside the offering. They are a summary and are not exhaustive.

### Added by Advanced Security (additional cost, PaaS only)

| Capability | What it does for your store | Action needed from you |
|---|---|---|
| **Bot management** | Identifies automated traffic, separates helpful bots from harmful ones, and can allow, block, challenge, or limit each. | **Yes.** A baseline rule that blocks suspected bad bots is ON by default. Further rules are configured with Adobe Support for your storefront.<br><br>The default rule blocks only traffic that is tied to `suspected-bad-bot`. |
| **AI bot management** | Detects AI crawlers and fetchers and lets you set policies for how each is handled. | Verify the `sigsci_tags` in the New Relic logs for AI crawler-mapped requests and add it as a rule for blocking or rate limiting. |
| **Advanced rate limiting** | Limits repeated requests to specific pages, APIs, and resources, including when the traffic comes from many addresses. | Yes. Configured with Adobe Support for the pages and APIs you want to protect.<br><br>You need to provide the URL or path that needs to be rate limited. If blanket rate limiting is needed, it can be based on user agent, domain, path regex, IP, and so on. |
| **Dynamic challenges** | Automatically chooses a suitable challenge for suspicious visitors, with little impact on real shoppers. | **Yes, where needed.** Configured with Adobe Support.<br><br>The use case for opting for a browser challenge or dynamic challenge is when there are distributed attacks across URLs that have varying query parameters, such as `?query=1&size=5`. |
| **Layer 7 DDoS protection** | Absorbs application-layer floods of requests at the edge before they reach your store. | No. Works automatically once enabled. |

### Already included with Adobe Commerce on Cloud Infrastructure

| Capability | What it does for your store | Action needed from you |
|---|---|---|
| **Layer 3 and 4 DDoS protection** | Protects against network-level attacks. Enabled automatically with the Fastly CDN. | No. |
| **Web Application Firewall (WAF)** | Managed protection against common web application attacks, including the OWASP Top Ten. Available on Production environments. Also includes deception technology, which responds to suspected account takeover attempts with misleading results to disrupt them. It does not require Advanced Security. | No. Managed by Adobe. |
| **Existing Fastly VCL controls** | Custom rules such as IP, geographic, and user-agent blocking. Advanced Security does not change them, and they keep working alongside it. | Optional. You manage your own rules. |

### Not part of Advanced Security

| Capability | What it does for your store | Action needed from you |
|---|---|---|
| **Fraud prevention** | Advanced Security protects traffic at the edge. It does not assess payments or transactions for fraud. | Use a dedicated fraud prevention solution. |
| **Customer identity and access management** | Managing how customers and administrators sign in and what they can access remains part of your store's own setup. | Use your identity and access management practices and tools. |
| **Application security practices and compliance** | Secure development, vulnerability testing, and regulatory compliance programs are outside the scope of Advanced Security. | Use dedicated tools and processes. |

>[!NOTE]
>
>No single security product stops every threat. Advanced Security is designed to reduce the impact of automated and high-volume traffic on your storefront. It is not a substitute for a complete security program. For a full overview of what Adobe and customers are each responsible for, see the [shared responsibility model](https://experienceleague.adobe.com/en/docs/commerce-operations/security-and-compliance/shared-responsibility).

## Examples of bot traffic and tuning options

Below are a few examples of how you could use tuning options based on the traffic pattern that is observed.

| Traffic pattern | What to check | Features available to use | Reference |
|---|---|---|---|
| Single IP or set of identifiable IPs sending a large number of requests | If it is a single IP, check if there is any scanning. If it is not legitimate, use the country code block or IP block with normal VCLs. | VCL update<br>Country code blocks<br>Specific signal block rule | [Defining rule conditions](https://www.fastly.com/documentation/guides/next-gen-waf/rules/defining-rule-conditions/)<br>[Using system signals](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |
| Automated attacks on REST API endpoints without proper authentication | Verify that API endpoints, specific path endpoints | Rate limiting based on:<br>IP<br>User agents<br>Region<br>Path | [Working with advanced rate limiting rules](https://www.fastly.com/documentation/guides/next-gen-waf/rules/working-with-advanced-rate-limiting-rules/) |
| Cache-busting attacks using manipulated query parameters | Verify if the cache busting is due to filtered navigation or query parameter changes, such as `?size=9&color=red`. | Browser challenge or dynamic challenge | [Challenge types](https://www.fastly.com/documentation/guides/security/client-challenges/how-client-challenges-work/#challenge-types) |
| Unwanted AI crawlers or fetchers accessing your content | Check if the traffic is tagged as AI crawler, verified bot, and so on. | Block based on signal tagged with `sigsci_tags` | [Using system signals](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |

>[!NOTE]
>
>**Headless storefronts.** If your storefront is hosted or delivered by a separate storefront provider, work with that provider to evaluate the bot management and security capabilities available for storefront pages. Advanced Security applies to traffic served through your Commerce on Cloud Infrastructure project.

## Frequently asked questions

**Is Advanced Security available for all Adobe Commerce offerings?**

No. It is available for Adobe Commerce on Cloud Infrastructure (PaaS) projects only.

**Will my store be fully protected as soon as Advanced Security is enabled?**

You get baseline protection and automatic Layer 7 DDoS protection. For bot management and rate limiting to be effective for your use case, they need to be configured for your storefront. See [Enabling Advanced Security is the first step](#enabling-advanced-security-is-the-first-step).

**Can I change the settings myself?**

Not yet. Today, configuration changes are made by Adobe Commerce Support through a support ticket. Adobe plans to release a self-service interface in the Fastly module for Adobe Commerce in Q1 2027.

**Does Advanced Security replace the Web Application Firewall?**

No. It works alongside the WAF and the Layer 3 and 4 DDoS protection already included with Commerce on Cloud Infrastructure.

**Does Advanced Security prevent fraud?**

No. Advanced Security protects your storefront from unwanted automated traffic. It does not include payment or transaction fraud prevention, so use a dedicated fraud prevention solution for that.

**Can I see what Advanced Security is blocking?**

Activity from bot management and rate limiting rules appears in the CDN logs forwarded to your New Relic account. Details about traffic blocked by Layer 7 DDoS protection are available from Adobe Commerce Support on request.

## Additional resources

Refer to the following resources for more information on Advanced Security and related security guidance.

### Advanced Security

- [Adobe Commerce Advanced Security](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/advanced-security)
- [Request Advanced Security](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/advanced-security#request-advanced-security)
- [Adobe Commerce Traffic Insights](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview)

### Related security guidance

- [Web Application Firewall (WAF) service](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/fastly-waf-service)
- [Layer 3 and 4 DDoS protection](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/fastly#ddos-protection)
- [Shared responsibility model](https://experienceleague.adobe.com/en/docs/commerce-operations/security-and-compliance/shared-responsibility)

### Support

- [Submit an Adobe Commerce Support ticket](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket)
