Welcome to the private_cloud_adoption wiki!


While many technologies focus on solving specific pain points, and thus there are clear reasons for implementing them, technologies that cross into the realm of architecture and data center models are less focused on specific problems. Rather, they focus more on providing multiple hard and soft benefits. The result is that organizations justify implementation based on the particular benefit they deem most applicable to their business and operational needs—which is very likely to be different from that of other businesses, even in the same vertical industry.

Areas
Security
SLAs
Low value error prone tasks


Without such a foundation, consumers may be able to rapidly provision the compute or storage resources necessary for an application, but will not be able to specify the delivery services they need to meet security, access management, availability, and performance requirements.

This requires service-enabling infrastructure and integration with provisioning and management systems. Service enablement can be challenging due to the lack of standards across the infrastructure spectrum, and in some cases organizations lack an API through which they can achieve service enablement.

Integration becomes an obstacle when pre-packaged integration between infrastructure and provisioning/orchestration engines is not provided, as this requires organizations to dedicate time and resources to enabling the integration themselves.

While many components today are enabled with a control plane API or SDK and have standardized on XML and web services, the depth and breadth of these access methods vary widely and often require skills not commonly found in IT operations today.

Automation is the codification of an operational task, for example, "add this server to the load balancing pool" or "redirect web requests to another data center." Orchestration is the codification of a process, such as "deploy an application," and usually comprises multiple tasks that have been automated.

Automation and orchestration are critical to achieving higher efficiency and greater scale of operations in the data center, as well as enabling IT as a Service. Task automation enables the creation of repeatable processes—orchestration—that can lead to further efficiency gains through the streamlining of deployment and maintenance processes.

Achieving true elasticity requires the orchestration of multiple components within the data center. Provisioning or decommissioning an application instance is but the first step in a much more comprehensive process that involves load balancing, acceleration and optimization, security, and networking components across the infrastructure.

The most common way to address this challenge is by integrating infrastructure components with provisioning and orchestration engines. While such integration handily addresses most of this challenge, it raises others. Not every component is integrated with every provisioning and orchestration engine. Careful consideration with respect to the integrations available for infrastructure components is required to ensure this critical support is not overlooked.