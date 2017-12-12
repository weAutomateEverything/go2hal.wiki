HAL can integrate into JIRA to create JIRA tasks for alerts. 

Top configure HAL to use JIRA, execute the following rest action

    POST HTTP://localhost:8000 - replace localhost with your domain/ip if its remote
    BODY: 
    {
      "URL":"<JIRA URL>",
      "Template":"<Template>",
      "DefaultUser","<DefaultUser>"
    }

## JIRA URL
The url should point to your JIRA rest endpoint and include a username and password for example

    http://<user>:<password>@jira.<domain>:<port>/rest/api/latest/issue/
  
## Template
Hal uses the build in Golang text templates <https://golang.org/pkg/text/template/>

There are currently 3 fields exposed
* Title
* Description
* User

The template should produce a valid JSON object as accepted by JIRA to create a task, since its passed as part of the input JSON structure, it should also be excaped. For example.

    {
      \"fields\": {
        \"project\": {
          \"key\": \"CFEA\"
        },
        \"summary\": \"Non Prod - {{.Title}}\",
        \"description\": \"{{.Description}}. Incident automatically created by HAL bot\",
        \"issuetype\": {
          \"name\": \"Bug\"
        },
        \"assignee\": {
          \"name\": \"{{.User}}\"
        }
      }
    }