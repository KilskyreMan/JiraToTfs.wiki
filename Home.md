Welcome to the JiraToTfs wiki

# What is JiraToTfs

JiraToTFS is a windows based utility for migrating tickets from [Altassian Jira](https://www.atlassian.com/software/jira?_mid=f4d42b4aa45f0c0c6d4722a465bb3fba&aceid=&adposition=1t1&adgroup=9124133782&campaign=189396742&creative=83114202622&device=c&keyword=jira%20bug%20tracking%20system&matchtype=b&network=g&placement=&gclid=CjwKEAiA9om3BRDpzvihsdGnhTwSJAAkSewL0dsZY1mqLu2a-KucLenZV0TgEd1QIqN6et98iK5G6RoCHArw_wcB) to [Microsoft Team Foundation Server](https://www.visualstudio.com/en-us/products/tfs-overview-vs.aspx).

It is published under the [GNU Public License](http://www.gnu.org/licenses/gpl-3.0.en.html).

## What can it do?
+ Supports Agile, CMMI, Scrum and customised [templates](https://msdn.microsoft.com/en-us/library/vs/alm/work/guidance/choose-process).
+ Supports [impersonation](http://blogs.microsoft.co.il/shair/2010/08/23/tfs-api-part-29-tfs-impersonation/)
+ Will maintain as much Jira information as possible:
 + Stories, Bugs etc mapped accordingly to their TFS equivalent.
 + Jira links between tickets / sub tickets maintained.
 + Attachments and comments brought across.
 + Ticket states maintained (closed tickets in Jira comes across as closed in TFS).
 + History of who and when ticket was created added as comments to TFS entry.
 + Hyperlink to original Jira ticket created on TFS entry.
+ Can be run more than once. Tickets previously imported will not be imported again.

## Current Release
* v1.0.0 can be found on GitHub [here](https://github.com/KilskyreMan/JiraToTfs/releases).
### Run-time Dependencies
JiraToTFS requires Team Foundation Server Object Models.
+ This is installed by default if running JiraToTfs from a PC with Visual Studio 2012.
+ Or alternatively, installer for TFS Server Object Model can be found [here](https://visualstudiogallery.msdn.microsoft.com/f30e5cc7-036e-449c-a541-d522299445aa).

### Credential and access to Jira
Todo..
### Credentials and access to TFS 
Todo..

 
## Common errors

## Acknowledgements
This utility would not be possible with out the help / consumption of
* [RestSharp](http://restsharp.org/)
* [TechTalk.JiraRestClient](https://github.com/techtalk/JiraRestClient)
* [The Noun Project](https://thenounproject.com/)
* [Log4Net](https://logging.apache.org/log4net/)
* [FreeExtractor](http://freeextractor.sourceforge.net/FreeExtractor/)

## Technical Details
* JiraToTfs is written in C# using Visual Studio 2012
 * Will also build and run under Visual Studio 2015.
* Requires .NET 4.
* Talks to Jira via a customised version of [techTalk.JiraRestClient](https://github.com/techtalk/JiraRestClient) to talk to Jira (via [Rest API v2](https://developer.atlassian.com/jiradev/jira-apis/jira-rest-apis/jira-rest-api-tutorials/jira-rest-api-version-2-tutorial)).
* Talks to TFS via Microsoft.TeamFoundation.Client v2.0.50727 (shipped with Visual Studio 2012).

## Contact Details / Raising issues
Todo..