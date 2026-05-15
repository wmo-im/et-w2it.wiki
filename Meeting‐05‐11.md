## ET-W2IT members

 No | Name | Role | Country | Presence |
-- | -- | -- | -- | --
 1 | Jeremy TANDY | Co-Chair | UK | Yes|
2 | Youssef Darari |Co-Chair| Morocco| No |
3 |Zeinab Zakeri| member| Iran| No |
4| David Podeur| member | France| Yes|
5| Kentaro Tsuboi |member, |Japan| Yes|
6 |Steve OLSON |member |USA |Yes|
7|Kai Thorsten Wirt | member |Germany| Yes|
8| Weiqing Qu| member| Australia |No|
9 |Angelica Guterres|member| USA |No |
10 |Tom Kralidis |member |Canada| Yes|
11 |Jan OSUSKY |member| HMEI |Yes|
12 |Wenjing Gu |member| China|Yes|
13 |Eiji Toyoda|observer| JMA| No

## Invited experts
No| Name |Role |Organization |Presence
-- | -- | -- | -- | --
1 |Rémy GIRAUD |SC-IMT Chair |Météo-France| Yes
2 |Lei XUE| SC-IMT Co-vice-chair |CMA |Yes
3| Hyumin EOM| GISC Seoul representative| KMA| No
4 |Kari Sheets|GISC Washington representative|NOAA |No
5|José Mauro| GISC Brasilia representative|INMET|Yes
6 |Ping GUO |GISC Beijing |CMA| No
7 |Elena Arenskötter|GISC Offenbach|DWD| Yes
8 |Chems Eddine|GISC Casablanca|DGM| Yes
9 |Omar Mohammed Khalid |GISC Jeddah|NCM| No
10 |Majed Khaled Mahjoub |GISC Jeddah|NCM| No
10|Max Marno|Global Cache USA/UK|Synoptics|No
11|Xinqiang HAN|GISC Beijing|CMA|Yes
12|Mohammed Khalaf Al-Ghamdi|GISC Jeddah|No

## WMO Secretariat
- Hassan Haddouch
- Xiaoxia Chen
- Maaike Limper
- Anna Milan 
- Alberto Helguera

## Agenda 
1. Review progress on in-flight activities
2. In-depth discussion on provision of Monitoring Event messages by Global Services.

----

#### Progress updates:

**https://github.com/wmo-im/wis2-cookbook/issues/35 : Create a recipe to document the change management process for Global Services**

@shirley-xuelei has created a PR to publish the [Global Services Change Management procedure](https://github.com/wmo-im/wis2-cookbook/issues/35#issuecomment-4060131018) as a markdown document in the [wmo-im/wis2-operation](https://github.com/wmo-im/wis2-operation) repo. An outstanding issue is getting the process flow chart images to display correctly (suggestion to use HTML markup to get inline images to display). Final approval from ET-WISOP regarding publication location is pending (but no concerns anticipated).

Example HTML syntax for inline images (here `my-image.png` is published in the same location as the markdown document):

```html
<a href="my-image.png"><img alt="Title of my image" src="my-image.png" width="800"/></a>
```

Now that ET-WISOP "own" this process and the related documentation, there is no further interaction required from ET-W2IT. Closing this issue.

----

**https://github.com/wmo-im/et-w2it/issues/51 : Pilot implementation of the Global Replay (GRep) service**

@tomkralidis noted that limited progress has been made in resolving the issue with the pilot deployment. He reitereated that the problem appears to be hardware bound. Based on local tests, the implementation (code) seems fine. @tomkralidis is currently investigating increasing the hardware allocation for the pilot deployment. 

@davidpodeur asked if there's a way to configure the speed of message replay - e.g., for low-bandwidth consumers. 

This is not currently possible. However, it's important to note that there are both HTTP and MQTT methods provided to fetch "replayed" messages. The HTTP method pages resources thereby avoiding overloading client applications. However, with MQTT streaming it is possible to overwhelm subscribers on low-bandwidth connections.

@tomkralidis suggests that this might be avoided by forcing users to request "manageable" numbers of messages in a single (asynchronous) request. For example, when a request is to big, the server should respond with a HTTP 400 (Bad Request) or 413 (Content too large), along with some helpful diagnostics to help the user submit a more appropriate request. 

@tomkralidis notes that this would require a change to the specification. 

- [ ] ACTION (@davidpodeur): Open a new issue in the [wmo-im/wis2-grep repo](https://github.com/wmo-im/wis2-grep) describing the concern. @tomkralidis to respond.

@hhaddouch noted that as Global Caches only store 24-hours of data, there seems little point in allowing users to request notifications that are more than 24-hours old - these notifications would point to data URLs that may no longer resolve.

Following discussion, ET-W2IT agree that the retention period for all WIS2 Notification messages (origin, cache) is set to 24 hours. Retention period for WIS2 Monitoring Event messages remains 7-days.

@tomkralids created a new PR for this change: https://github.com/wmo-im/wis2-guide/pull/251.

----

**https://github.com/wmo-im/wis2-guide/issues/148 : Global Services should notify other WIS2 Centres if planned outages are likely to exceed 4 hours.**

There is an ongoing discussion on publishing WIS2 Monitoring event messages (see [Issue wmo-im/wis2-guide#233](https://github.com/wmo-im/wis2-guide/issues/233)) that will likely impact the text added to the Guide.

Also, ET-WISOP have a separate discussion (see [Issue wmo-im/wis2-operation#49](https://github.com/wmo-im/wis2-operation/issues/49)) about whether or not a Global Service anticipating an outage should directly create a WIS2 Monitoring Event message, or create a JIRA ticket that will prompt a Global Monitor to automatically generate the message.

ET-W2IT agree that the JIRA-based procedure seems more streamlined as there's no mechanism for a Global Service to directly raise a WME message. 

Consequently, the Technical Regulation needs to be updated to state the requirement to raise a JIRA ticket according to a "maintenance" template (details of the template are as yet undefined - but are also not necessary to include in the Techical Regulation).

This change to the Guide will replace the text proposed by @jmaxmarno in [PR wmo-im/wis2guide#248](https://github.com/wmo-im/wis2-guide/pull/248).

- [x] ACTION (@6a6d74): Close [PR#248](https://github.com/wmo-im/wis2-guide/pull/248) and raise a new PR for the procedure based on publishing a JIRA ticket. _(post-meeting-note: see [PR wmo-im/wis2-guide#252](https://github.com/wmo-im/wis2-guide/pull/252))_

The Technical Considerations for the Global Monitor need to be updated to indicate that a Global Monitor will create a WME message when a "maintenance" JIRA ticket is raised. 

- [ ] ACTION (@elgarraichemseddine): Create a PR updating the Technical Considerations for the Global Monitor need to be updated to indicate that a Global Monitor will create a WME message when a "maintenance" JIRA ticket is raised.

----

**https://github.com/wmo-im/wis2-cookbook/issues/20 : Add recipe for data consumers to understand dataset status (operational vs. experimental)**
@tomkralidis suggests that this new recipe is created once the codelist is available on codes.wmo.int, and that pywcmp is updated to safely test the codelist constraint/enum logic. These changes are scheduled for INFCOM-4. Consequently, this recipe can only be published _after_ INFCOM-4. 

ET-W2IT agree that this recipe should be included in the first Cookbook release after INFCOM-4.

----

#### Next:

**https://github.com/wmo-im/wis2-guide/issues/140 : Global Discovery Catalogue metrics for search analytics**

Given lack of urgency (or immediate requirement), @tomkralidis proposes to move this change until after INFCOM-4. TT-WISMD may progress their discussions in advance.

ET-W2IT agree.

----

**https://github.com/wmo-im/wis2-guide/issues/158 : Best practices for publishing numerical weather prediction data in WIS2**

@tomkralidis notes that TT-NWPMD are currently working on a best practice. He will update the Issue with anticipated timeline for readiness of the proposal.

- [ ] ACTION (@tomkralidis): update Issue with timeline for TT-NWPMD completion of the best practice.

----

**https://github.com/wmo-im/wis2-guide/issues/233 : define events for Global Services to send monitoring events**

@golfvert and @tomkralidis propose a change (see [Issue wmo-im/wis2-monitoring-events](https://github.com/wmo-im/wis2-monitoring-events/issues/27) **Facilitating client-side filtering of monitor events**) to the WIS2 Monitoring Event message specification to simplify the client-side filtering of WMEs: 
1. Merge `data.subtype` into the event `type` - meaning there is only a single field for client applications to check.
2. Manage the values of `type` as an external codelist in the WMO Codes Registry (see draft [here](https://github.com/wmo-im/wis2-monitoring-events-codelists/blob/main/codelists/event-type.csv)).

There is no agreement yet on a naming convention for event types or which types are needed to meet the requirements of all Global Services.

@golfvert stated that we need to update the Technical Regulations to include the WIS2 Monitoring Event message specification for approval at INFCOM-4. This should include the two changes identified above. However, when we enforce use of WIS2 Monitoring Events is a separate concern. Following practices used to date, he suggests that we iterate forwards, experimenting with an agile approach.

ET-W2IT endorse this approach. _(post-meeting-note: [PR wmo-im/wis2-monitoring-events#28](https://github.com/wmo-im/wis2-monitoring-events/pull/28) which implements the two changes is now merged)_

ET-W2IT will continue discussion on how Global Services should use WIS2 Monitoring Events, with updates to Technical Regulation coming after INFCOM-4.

Outstanding issues are:
1. Naming convention for event types.
2. Which event types are required.
3. The severity for each event type.
4. The conditions (including frequency) upon which Global Services create each event type. 

@josusky proposed another sub-issue: should the monitor topic structure include sub-topics that match the event types? Currently the topic structure has 4-levels (e.g., `monitor/a/wis2/ca-eccc-msc`). For the event type `int.wmo.wis.wme.event.wcmp2.ets` the topic might be `monitor/a/wis2/ca-eccc-msc/wcmp2/ets`. This would allow client applications to select messages of a given type using server-side filtering. These sub-topics could be managed via the FAST-TRACK process in the same way as for topics used with WIS2 Notification messages.

@golfvert queried whether clients will be interested only in specific types of monitoring event - or whether they will always be interested in all types of the events published about their WIS2 Node (i.e., is server-side filtering really needed?).

Nonetheless, more discussion and experiementation is warranted.

ET-W2IT noted that if we're thinking about adding sub-topics to the monitoring message specification, WIS Centres should be encouraged to use wildcards when subscribing to messages that concern them. For example, the Instituto Nacional de Meteorología (Brazil) should subscribe to `monitor/a/wis2/br-inmet/#` for monitoring events about their WIS2 Node. This provides forward compatibility at no cost.

- [ ] ACTION (@tomkralidis): Update the WME documentation to add a new section **7.1.3. Subscribing**, with one recommendation to use wildcard subscriptions along with the explanation for this. 

**7.1.2. Publishing** doesn't change at the moment because there is no agreement on the use of sub-topics - although this might be updated later following discussion and experimentation.

While we will not produce Technical Regulation on this topic until after INFCOM-4, discussions (and iteration) need to continue. ET-W2IT will pick up this topic at Brasilia.  

----

**https://github.com/wmo-im/et-w2it/issues/55 : coordinate GDC metrics implementation update**

Canada, China, Germany and Morocco have reviewed the impact of changes. 

Canada, Germany, and China have implemented the changes required in their Global Discovery Catalogues, ready for future deployment.

Morocco has not yet implemented changes to the GM dashboards. 

@elgarraichemseddine asked for sight of the new metrics. @tomkralidis pointed to the metrics end-point of the development instance: https://gdc.wis2dev.io/wis2-gdc-metrics.txt 

The next step is to coordinate a deployment date for the changes.

- [ ] ACTION (@tomkralidis): Coordinate with @guwj0609 (China), @el4ren (Germany) and @elgarraichemseddine (Morocco) to agree dates for deployment of updated GDCs (Canada, China, Germany) and GMs (China, Morocco) to the operational WIS2.  

----

#### AOB

##### Data_id uniqueness

@golfvert presented the issue he has observed about re-use of the `data_id` in WIS2 Notification messages. The Technical Regulations (Manual, Guide) aren't clear about the uniqueness requirements for `data_id`. The lack of uniqueness makes it very difficult for Global Caches to determine if they should cache a given data object. Further discussion required.

Please see this new issue for further discussion at the next ET-W2IT meeting: https://github.com/wmo-im/wis2-notification-message/issues/179 

##### Next meeting

25-MAY-2026 is a public holiday for many. The next scheduled ET-W2IT meeting is cancelled. Which means that the next opportunity for ET-W2IT to continue discussions will be in Brasilia. Safe travels! 