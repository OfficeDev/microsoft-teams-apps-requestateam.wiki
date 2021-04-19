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

![Naming convention example in Teams client](https://github.com/OfficeDev/microsoft-teams-apps-requestateam/wiki/Images/namingconventions1.png)
