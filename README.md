# AML Case Assistant

A Microsoft Copilot Studio agent that helps AML analysts work alerts in priority order, draft cited case narratives and record every decision.

Published by [Spoon Consulting Ltd](https://www.spoonconsulting.com) on Microsoft Marketplace.

[Support](support.md) · [Licence terms](terms.html) · [Privacy policy](https://spoonconsulting.com/privacy-policy)

> It installs as a managed solution into your own Microsoft environment. Escalation email is the exception: it is sent by a Google Apps Script web app in your own Google account, so escalation details pass through Google.

## What it does

| Capability | Detail |
|---|---|
| Alert prioritisation | Ranks open alerts by customer risk, scenario severity and prior alerts, and shows the reasons |
| Assignment | Assigns the alert after the analyst confirms |
| Data gathering | Reads customer, KYC, transaction and prior-case data and checks completeness |
| Narrative draft | Five sections: customer profile, alert trigger, historical context, red flags, data gaps |
| Finalise and rate | Analyst edits, rates accuracy 1–5, gives edit reasons, chooses Close or Escalate |
| Record and escalate | PDF record in SharePoint on close; email and Teams message to the manager on escalation |

| Role | What they do |
|---|---|
| AML analyst | Uses the agent: works alerts, finalises narratives, decides |
| Manager | Does not use the agent; receives escalations by email and Teams |

## Before you start

| Requirement | Details |
|---|---|
| Licences | Microsoft Copilot Studio licence or capacity; Power Automate with premium connectors (Dataverse, HTTP); Microsoft 365 with Teams and SharePoint |
| Capacity | Dataverse capacity for alert, case and log data (depends on volume), SharePoint storage for PDFs, and Copilot Credits |
| Environment | Power Platform environment with Dataverse; test in a sandbox first |
| Connectors | Microsoft Dataverse, Microsoft Copilot Studio, SharePoint, Word Online (Business), Microsoft Teams, HTTP — allowed together in your DLP policy |
| Also needed | A Google account for the escalation web app, approved by your security team |
| Your role | System Administrator on the target environment |

Agent usage consumes Copilot Credits, which Microsoft bills to you directly. **Time (estimate):** 15–30 minutes to install, 1–2 hours to configure.

## Install

1. Open the SC AML Case Assistant listing in Microsoft Marketplace.
2. Select **Get it now** and accept the licence terms and privacy statement.
3. Choose the environment and select **Install**.
4. Track progress in the Power Platform admin centre under **Environments → [environment] → Dynamics 365 apps**.

Do not import the solution file manually.

## Configure

### 1. Create connections
Create connections for Dataverse, Copilot Studio, SharePoint, Word Online (Business) and Teams, preferably with a dedicated service account.

### 2. Map connection references
Open **Solutions → SC AML Case Assistant → Connection references** and select a connection for every reference.

### 3. Deploy the escalation web app
1. Go to script.google.com with the Google account that will send escalation emails, and select **New project**.
2. Replace the content of `Code.gs` with the script below.
3. Replace `REPLACE_WITH_YOUR_STRONG_SECRET` with your own long, unique secret.
4. Select **Deploy → New deployment → Web app**. Set *Execute as* to **Me** and *Who has access* to **Anyone**.
5. Select **Deploy**, authorise the script, and copy the Web app URL.

After any change to the script, use **Deploy → Manage deployments → Edit → New version**.

```javascript
function doPost(e) {
  var data = JSON.parse(e.postData.contents);
  if (data.secret !== "REPLACE_WITH_YOUR_STRONG_SECRET") {
    return ContentService.createTextOutput("Unauthorized");
  }

  // Convert line breaks in the narrative into clean HTML breaks
  var formattedNarrative = (data.narrative || "")
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/\n/g, "<br>");

  var html = `
  <div style="font-family: 'Segoe UI', Arial, sans-serif; background-color: #f4f6f9; padding: 24px; color: #1f2937;">
    <div style="max-width: 680px; margin: 0 auto; background: #ffffff; border-radius: 10px; overflow: hidden; box-shadow: 0 4px 12px rgba(0,0,0,0.08); border: 1px solid #e5e7eb;">
      
      <!-- Top Escalation Banner -->
      <div style="background: linear-gradient(135deg, #991b1b 0%, #dc2626 100%); padding: 20px 28px; color: #ffffff;">
        <div style="font-size: 11px; text-transform: uppercase; letter-spacing: 1.2px; opacity: 0.9; font-weight: 600;">
          AML Case Assistant &bull; Compliance Escalation
        </div>
        <h2 style="margin: 6px 0 0 0; font-size: 20px; font-weight: 700;">
          Action Required: Alert ${data.alertId} Escalated
        </h2>
      </div>

      <!-- Greeting & Executive Summary -->
      <div style="padding: 24px 28px;">
        <p style="margin: 0 0 16px 0; font-size: 15px;">
          Hello <strong>${data.managerName}</strong>,
        </p>
        <p style="margin: 0 0 20px 0; font-size: 14px; color: #4b5563; line-height: 1.5;">
          An AML alert has been flagged for second-line compliance review. Please review the analyst's assessment and final case narrative below.
        </p>

        <!-- Key Metadata Grid -->
        <table style="width: 100%; border-collapse: collapse; margin-bottom: 22px; font-size: 13px; background: #f9fafb; border-radius: 8px; overflow: hidden; border: 1px solid #e5e7eb;">
          <tr>
            <td style="padding: 10px 14px; border-bottom: 1px solid #e5e7eb; color: #6b7280; width: 35%;"><strong>Alert ID</strong></td>
            <td style="padding: 10px 14px; border-bottom: 1px solid #e5e7eb; font-weight: 700; color: #111827;">${data.alertId}</td>
          </tr>
          <tr>
            <td style="padding: 10px 14px; border-bottom: 1px solid #e5e7eb; color: #6b7280;"><strong>Escalated By</strong></td>
            <td style="padding: 10px 14px; border-bottom: 1px solid #e5e7eb; color: #111827;">${data.analyst}</td>
          </tr>
          <tr>
            <td style="padding: 10px 14px; border-bottom: 1px solid #e5e7eb; color: #6b7280;"><strong>AI Draft Accuracy</strong></td>
            <td style="padding: 10px 14px; border-bottom: 1px solid #e5e7eb;">
              <span style="background: #fef3c7; color: #92400e; padding: 3px 10px; border-radius: 12px; font-weight: 600;">
                ${data.rating} / 5
              </span>
            </td>
          </tr>
          <tr>
            <td style="padding: 10px 14px; color: #6b7280;"><strong>Status</strong></td>
            <td style="padding: 10px 14px;">
              <span style="background: #fee2e2; color: #991b1b; padding: 3px 10px; border-radius: 12px; font-weight: 600;">
                Escalated — Pending Manager Sign-Off
              </span>
            </td>
          </tr>
        </table>

        <!-- Final Case Narrative Box -->
        <div style="font-size: 13px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.8px; color: #374151; margin-bottom: 8px;">
          Final Case Narrative &amp; Evidence
        </div>
        <div style="background: #f8fafc; border-left: 4px solid #dc2626; padding: 16px 18px; border-radius: 6px; font-size: 13px; line-height: 1.6; color: #1f2937; border-top: 1px solid #e2e8f0; border-right: 1px solid #e2e8f0; border-bottom: 1px solid #e2e8f0;">
          ${formattedNarrative}
        </div>
      </div>

      <!-- Footer -->
      <div style="background: #f9fafb; padding: 14px 28px; border-top: 1px solid #e5e7eb; font-size: 12px; color: #6b7280; text-align: center;">
        Automated notification generated by <strong>AML Case Assistant</strong> &bull; Financial Crime Compliance Workflow
      </div>
    </div>
  </div>`;

  MailApp.sendEmail({
    to: data.to,
    subject: data.subject,
    body: "AML Alert " + data.alertId + " has been escalated by " + data.analyst + ".",
    htmlBody: html
  });

  return ContentService.createTextOutput("Sent");
}
```

### 4. Set environment variables

| Variable | What to enter |
|---|---|
| `spn_SPNSharePointSiteURL` | SharePoint site for case files |
| `spn_SPNCaseFilesLibrary` | Document library name |
| `spn_SPNCaseFilesDriveID` | Drive ID of that library |
| `spn_SPNWorkingFolder` | Folder for working files |
| `spn_SPNPDFFolder` | Folder for PDF case records |
| `spn_SPNTemplateFolder` | Folder holding the Word template |
| `spn_spnescalationwebhookurl` | Web app URL |
| `spn_spnescalationwebhooksecret` | Your secret |

Then open the PDF flow and re-select the Word template in the Word Online action.

### 5. Assign security roles

| Role | Give it to |
|---|---|
| `spn_AMLAnalyst` | Analysts who use the agent |
| `spn_AMLServiceAccount` | The service account that owns the connections — do not assign System Administrator |

### 6. Load data

| Table | Contents |
|---|---|
| `spn_amlusers` | Analyst name and email, manager name and email |
| `spn_alert` | Alerts |
| `spn_customer`, `spn_kyc` | Customer profile and KYC |
| `spn_transaction` | Transactions |
| `spn_priorcase` | Prior cases |
| `spn_priorityrule` | Priority scoring rules |
| `spn_caselog` | Written by the solution |

### 7. Turn on flows and publish
Turn on: calculate alert priority, get next alert, assign alert, data gathering, completeness check, generate case PDF, case log. Then publish the agent to Teams and share it with analysts.

## Approvals and limits

| Action | Default | Reversible |
|---|---|---|
| Read alert, customer, KYC, transaction and case data | On | n/a |
| Assign an alert | On, after analyst confirmation | Yes |
| Close or escalate a case | Only when the analyst submits | By an administrator |
| Save a PDF case record | On close | Yes, delete the file |
| Email and Teams message to the manager | On escalation | No |
| Contact customers or file regulatory reports | Never | n/a |

**To stop the agent:** unpublish it in Copilot Studio and turn off the flows.

## Test, then go live

| Test | Expected result |
|---|---|
| "Next alert" | Highest-priority open alert with score reasons |
| "Open alert 999" | Not-found message; no other alert shown |
| Answer Yes to assign | Alert assigned; draft appears |
| Submit with Close | PDF saved in SharePoint; link shown |
| Submit with Escalate | Manager receives email and Teams message |

Have a qualified person check at least 20 drafts against source data before go-live. Start with a small pilot group.

## Security and governance

| Area | How it is handled |
|---|---|
| Access | Microsoft 365 sign-in and Dataverse security roles |
| Data | Stored in your Dataverse and SharePoint; escalation content also passes through your Google account |
| Secrets | Web app secret held in an environment variable; no value is shipped |
| Audit | Narrative, rating, edit reasons and outcome recorded in Dataverse; flow run history |

## Updating and removing

Updates are published through Microsoft Marketplace. To uninstall: unpublish the agent, turn off the flows, **export any data you need** (uninstalling removes the solution's tables), then uninstall in the admin centre. Delete the web app deployment, connections and SharePoint files yourself.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| A flow fails at start | Connection reference without a connection |
| No PDF | Check SharePoint variables and re-select the Word template |
| No escalation email | Wrong URL or secret, web app not redeployed, or manager email missing in `spn_amlusers` |
| No alerts found | No open alerts, or missing role or connection |

## Version history

| Version | Date | Notes |
|---|---|---|
| 1.0.0.6 | December 2026 | Initial release |

Use of this solution is governed by the Managed Solution Licence Agreement supplied with the Marketplace offer.
