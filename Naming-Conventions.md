## Introduction

Request-a-team now includes the ability to define Naming Conventions/Policies for created Teams.

Naming conventions can be configured at the following levels:

1. Global - All requests will adhere to this naming convention including those created from a template.
2. Template - Define naming conventions specific to each template that you create/configure in the 'Teams Templates' list.
3. Template & Global - Requests created 'From blank' will use the 'Global' configured convention and where defined, Templates will use their own naming convention.

There is no UI in the Power App to configure this yet (this is being worked on) so naming conventions must be set up in the SharePoint site for now.

_Note - If no templates have naming conventions configured and naming conventions have been enabled, the templates will use the Global configuration._

---

##What does this look like?

Teams:

When a team is created using a naming convention, it will appear as follows:

![Naming convention example in Teams client](https://github.com/OfficeDev/microsoft-teams-apps-requestateam/wiki/Images/namingconventions.png)

- In the example above 'TM_' is the configured prefix.

- The middle part is the Team Name that the user specifies when making a request, in this example 'Service Desk'.

- The last part (the suffix) is using an attribute. In this example it is the users' department (IT).

- Prefix and suffix text (in addition to attributes) is also being used to separate the team name with underscores. This is configurable so dashes etc. could be used. **Any spaces in the Prefix or Suffix should be automatically removed.**

SharePoint:

The backing SharePoint site Name and URL will follow that of the naming convention:

![image.png](https://github.com/OfficeDev/microsoft-teams-apps-requestateam/wiki/Images/namingconventions1.png)

The SharePoint site URL will have any spaces in the 'Team Name' removed.

Azure AD:

The group name and email address in Azure AD will match the specified naming convention. The group name will retain spaces but the email will have these automatically removed.

![image.png](https://github.com/OfficeDev/microsoft-teams-apps-requestateam/wiki/Images/namingconventions2.png)

---

##Configuration

To enable this new functionality, the value of the **'UseNamingConventions** setting in the 'Team Request Settings' list MUST be set to 'true'. By default this will be set to 'false' after deployment.

![image.png](https://github.com/OfficeDev/microsoft-teams-apps-requestateam/wiki/Images/namingconventions3.png)

***Global naming convention***

Before creating any Template naming conventions, it is important to set a global naming convention. 

_Both a Prefix and/or Suffix can be set which will be prepended and appended to the Team Name entered by the user when requesting a team._

---