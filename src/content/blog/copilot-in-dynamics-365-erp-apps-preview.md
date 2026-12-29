---
title: "Copilot is moving inside D365 F&O. Here's what you need before you can turn it on."
description: "Microsoft's new in-app Copilot for Dynamics 365 Finance and Supply Chain Management knows the page you're on and can act on your data. It's in public preview, and if you can't find it in Feature management yet, you haven't done anything wrong."
pubDate: 2026-12-28
tags: ["D365 F&O", "AI", "Technical"]
heroImage: ./images/copilot-in-dynamics-365-erp-apps-preview/cover-v3.png
heroAlt: "Copilot is moving inside D365 F&O. Here's what you need before you can turn it on. A sketch of an F&O page with a Copilot chat pane: a question about overdue order lines, an answer, and an Approve button"
draft: false
---

In case you missed it: on December 10, Microsoft [announced the public preview of Copilot in Dynamics 365 ERP apps](https://www.microsoft.com/en-us/dynamics-365/blog/it-professional/2026/12/10/microsoft-copilot-in-dynamics-365-erp-apps-now-in-public-preview-chat-with-copilot-in-the-apps-you-use-every-day/). This isn't an upgrade to the Copilot help pane you already have in F&O. It's a second Copilot that sits beside it: Microsoft 365 Copilot, with an agent for the ERP apps. It can see the form and record you're on, answer from your live data, and for a short list of supported actions, propose changes that you confirm before anything is saved.

If you went looking for it and came up empty, don't worry. You haven't missed anything yet. More on that in the second half.

## Why this one is different

We've had a Copilot pane in F&O for a while. Out of the box, the sidecar is good at one thing: explaining how the application works. Ask it about your own purchase orders and it has little to say.

To be fair to the sidecar, that isn't a hard limit. You can connect the agent behind it to the Dynamics 365 ERP MCP server in Copilot Studio. I've done it myself: with the MCP server added and generative orchestration turned on, which it requires, the sidecar gave me real insights on my own data. That gets you an experience close to the new one. But it is work: someone has to configure that agent, and then look after it.

The new experience opens from the same **Copilot** button. You now get a switcher with two options: **M365 Copilot**, which is the new one, and **App Chat**, which is the sidecar you already know. They're two separate products that share a button, and the sidecar isn't going away.

So the difference isn't really what it can do. It's who builds it, and whose Copilot it is. Here's what you get without building anything:

- **It knows where you are.** Opened from a page, it gets the form, the selected record and the legal entity. You can say "this order" without typing an ID.
- **It answers from your data.** Not documentation. Your records, in your environment.
- **It can act.** For supported actions, you can create or update a record from a plain-language request, and it asks for your approval before anything is saved.
- **It's the user's own Copilot.** The sidecar route puts an agent you built behind a pane in F&O. This one is Microsoft 365 Copilot itself, with an agent Microsoft builds, tunes and maintains.

That last point is where I expect the trade-off to be. An agent you configure and Microsoft 365 Copilot for every user aren't paid for the same way, so the choice between the two may come down to licensing as much as features. Read the [licensing prerequisites](https://aka.ms/CopilotD365ERPLicensing) before you plan a rollout. I don't know yet which route will make sense for which customers, and I'm looking forward to seeing how the cards fall.

## What you can do with it

Microsoft tuned the preview for procure-to-pay, so that's where it should be strongest. The examples in the announcement and the [user guide](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/fin-ops/copilot/copilot-erp-use) are the kind of questions that normally mean a filter, an export and a pivot table:

- Which purchase orders are stuck?
- Which lines are overdue, and how much is still outstanding?
- What's due in the next seven days?
- How much have we bought from this vendor across legal entities?

It also handles simple lookups, such as a customer's contact details or open sales orders, and it can help create or update purchase requisitions and purchase orders. It shows you the proposed change and waits for you to approve it.

The same agent is available in the Microsoft 365 Copilot app, so someone can ask an ERP question without opening F&O at all. There's no page context there, so you name the record and the company yourself.

## Why the architecture is the exciting part

The chat pane gets the attention. What's underneath it is what I care about.

**No new security model.** Copilot runs as the signed-in user. Roles, privileges, data security policies and business validations all still apply. If a user can't see it or change it in the app, Copilot can't either. Microsoft suggests starting with read-only roles and widening from there, which is how I'd do it too.

**One governed path.** Copilot reaches ERP data and business logic through the Dynamics 365 ERP MCP server. The layer that plugs into Copilot is thin and holds no ERP logic of its own. Copilot Cowork and custom agents use that same server.

That second point is the one to sit with. The business logic stays in F&O, and the interface on top becomes interchangeable. A chat pane today, an agent tomorrow. If you've read anything else on this blog, you know that's the road I think ERP is on.

A fair warning: this is a preview. Microsoft is clear that Copilot can pick the wrong record or value, and that you should review every change. Deletes can't be undone from Copilot.

## Before you can turn it on

Setup is two steps, and Microsoft's [setup guide](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/copilot/copilot-erp-enable) covers them well: activate the **Dynamics 365 ERP apps** agent in the Microsoft 365 admin center, then enable **M365 Copilot Chat** in Feature management. Read the data sharing disclosure before you enable it, and [keep it in a sandbox for now](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/fin-ops/copilot/copilot-for-finance-operations).

Here's what the guide doesn't say. At the time of writing, it lists no minimum version or build. There is one, and it's different for every version. I found it in a Lifecycle Services issue record, Issue 1204436.

![Lifecycle Services issue record for Issue 1204436, Microsoft Copilot in Dynamics 365 ERP apps in public preview, showing the release detail table with the minimum platform build for 10.0.48, 10.0.49 and 10.0.50, and 10.0.51 listed as a service update.](./images/copilot-in-dynamics-365-erp-apps-preview/issue-1204436-minimum-builds.png)

| Version | Minimum platform build |
| --- | --- |
| 10.0.48 (Platform update 72) | 7.0.7996.156 |
| 10.0.49 (Platform update 73) | 7.0.8199.96 |
| 10.0.50 (Platform update 74) | 7.0.8358.32 |
| 10.0.51 (Platform update 75) | Included in the service update |

The version name alone tells you nothing. Being on 10.0.50 doesn't help if your platform build is 7.0.8358.11.

> **Tested on:** three sandboxes in December 2026. 10.0.48 on platform build 7.0.7996.131, 10.0.49 on 7.0.8199.94, and 10.0.50 on 7.0.8358.11. All three sit below the minimum for their version, and none of them showed the feature.

So if you've followed the steps, selected **Check for updates**, and **M365 Copilot Chat** still isn't in the list, you haven't done anything wrong. Your build doesn't have it yet. It isn't licensing, and it isn't the order you did the steps in.

There are two reasons you probably don't have the build:

- **The holiday freeze.** Quality updates normally arrive on their own. Microsoft's [PQU release schedule](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/get-started/quality-updates-schedule) shows the recent ones as canceled for the holidays. The builds exist, but you have to install them yourself.
- **LCS versus PPAC.** In Lifecycle Services, the backported builds are available as quality updates. In the Power Platform admin center, you [update through the Provisioning app](https://learn.microsoft.com/en-us/power-platform/admin/unified-experience/tutorial-update-finance-operations-provisioning-app), and it only offers what Microsoft has published there. As of December 28, the newest 10.0.49 build it offers me is still two builds short. Microsoft has said that PPAC-managed environments may not get the required platform until January.

To see where you stand, select **Settings > About** in F&O, find the build number next to **Installed platform version**, and compare it to the table.

> **Not yet confirmed:** I haven't seen the feature appear on a qualifying build yet, in my own environments or anyone else's. Microsoft's issue record says these builds include it. I'll update this post once I've seen it work.

## What's next

I'll get an environment onto a qualifying build in January and put it through real procure-to-pay scenarios. Then I'll write up how well it works: where it helps, where it gets things wrong, and what I'd want in place before putting it in front of users.

Until then: check your build, read the setup guide, and don't worry. You haven't missed anything yet.

Thanks for reading,\
James
