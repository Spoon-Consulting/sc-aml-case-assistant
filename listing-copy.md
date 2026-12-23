# Offer listing copy — SC AML Case Assistant

Paste-ready text for the Partner Center **Offer listing** page.

## Name (200 char limit)
```
SC AML Case Assistant
```
## Search results summary (100 char limit)
```
Prioritise AML alerts and draft cited case narratives for analyst review in Microsoft Teams
```
## Description (5,000 char limit)
```
AML analysts lose time choosing which alert to work on, collecting customer and transaction data, and writing case narratives from a blank page.

SC AML Case Assistant is a Microsoft Copilot Studio agent for that work. It finds the highest-priority open alert and shows why it ranks first. When the analyst accepts it, the agent gathers the case data from your Dataverse tables, checks it is complete and drafts a narrative in which facts point to their source records.

The analyst stays in control. They edit the draft, rate its accuracy and choose to close or escalate. A closed case is saved as a PDF record in SharePoint. An escalated case is sent to the analyst's manager by email and Microsoft Teams.

It installs as a managed solution into your own Microsoft environment. Escalation email is sent by a Google Apps Script web app that you deploy in your own Google account; escalation details, including the case narrative, pass through that service.

What the agent does
- Ranks open alerts by customer risk, scenario severity and prior alerts
- Assigns an alert to the analyst after confirmation
- Drafts a narrative: customer profile, alert trigger, history, red flags and data gaps
- Records the final text, accuracy rating, edit reasons and outcome
- Saves a PDF case record and notifies the manager on escalation

The agent never closes or escalates a case on its own. Drafts are AI generated and must be reviewed by a qualified person.
```
## Search keywords (max 3)
```
AML
alert triage
case narrative
```
## Products your app works with (max 3)
```
Microsoft Teams
Microsoft Dataverse
Microsoft SharePoint
```
## Links
| Field | Value |
| --- | --- |
| Help / documentation | https://spoon-consulting.github.io/sc-aml-case-assistant/ |
| Support | https://spoon-consulting.github.io/sc-aml-case-assistant/support |
| Terms of use | https://spoon-consulting.github.io/sc-aml-case-assistant/terms.html |
| Privacy policy | https://spoonconsulting.com/privacy-policy |

## Properties page
| Field | Value |
| --- | --- |
| Primary category | AI Apps and Agents |
| Subcategories | Agents, AI Apps |
| Second category | A compliance, finance or productivity category, if available |
| Industries | Financial Services |
| Applicable products | Power Apps, Power Automate, Copilot Studio |

## Offer setup page
| Field | Value |
| --- | --- |
| Sell through Microsoft | No |
| App licence management through Microsoft | Unchecked |
| How customers interact | Get it now (Free) |

## Technical configuration page
| Field | Value |
| --- | --- |
| Base licence model | Resource |
| Requires S2S outbound and CRM Secure Store Access | Unchecked |
| Application Configuration URL | Blank |
| URL of your package location | The Azure SAS URL |
| More than one CRM package | Unchecked |
| CRM package availability | All regions matching selected markets |
