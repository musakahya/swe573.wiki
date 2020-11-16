Software Requirements Specification document consists of requirements elicitation, functional requirements, non-functional requirements, scenarios and mockups, respectively.

### Requirements Elicitation

The customer has been presented with a series of questions in order to understand the expectations from the product. Following is the list of questions together with the answers obtained from the customer.

**Q**: Can you describe the high level process from beginning to end?

**A**: User goes to a web site accessible on internet, either searches for a new keyword or picks a keyword from his previous searches, clicks submit and then is presented with a set of analysis derived from a specific social media platform for the given keyword. Analysis consists of insights about recent trends and people who are interacting most with the topic. 

**Q**: What motivation drives us to create a solution for the given problem?

**A**: It is to be able to see a summary of what is going on with a certain topic in a given social media platform rather than having to go through each post one by one. That way, the customer of the application will be able to gain information about a topic without spending much time with it.

**Q**: How is the solution accessible to the end user?

**A**: Solution is accessible via a web interface. User needs to login with his credentials. 

**Q**: How users of the product are expected to interact with the product? What should they be able to obtain from this product offering?

**A**: User of the product must be able to search for any keyword, have visibility over previous keywords searched by him and social media insights about the given keyword.

**Q**: In which format the outcome of this analysis must be presented? Is it a one-time report or a live dashboard with more user interaction?

**A**: The web application must use stream API and always offers up to date data. That being said, new reports will be rendered on demand following a new search term entered by the user.

**Q**: What information is expected to be obtained from the analysis of social media posts?

**A**: What are the trending topics, who is posting most for a given subject.

**Q**: Is there any limit on the scope of the data to be pulled? E.g. demographics or behavioral attributes.

**A**: No profiling is allowed. Other than that, there is no restriction.

**Q**: How do you need analysis to be presented?

**A**: Via charts that are available on the site.

**Q**: Are you interested in combining social media posts with any other data source? If yes, how and why?

**A**: Entities captured from the social media posts can be enriched by finding the right match from comprehensive data sources such as Wikidata.

### Functional Requirements

| No | Functional Requirement|
| :------------- |:-------------|
| FR1      | User is able to create an account. |
| FR2      | User logins with his account. |
| FR3 | User is able to search for a keyword in free text form and submits it via clicking a submit button from the landing page.      |
| FR4 | User sees previous searches performed by him in the landing page.      |
| FR5 | User is able to repeat a previous search by selecting it from the landing page and receive up to date analysis for the same search.      |
| FR6 | Upon searching for a topic, user is presented with a list of recent posts for the given subject from last 7 days.      |
| FR7 | Upon searching for a topic, user is presented with a list of people who are sending most posts for the given subject from last 7 days.      |
| FR8 | Upon searching for a topic, user is presented with a list of people who are getting the most interaction for the given subject from last 7 days.    |
| FR9 | Upon searching for a topic, user is presented with a daily line chart showing the count of posts under the given topic from last 7 days.      |
| FR10 | Data is updated in the back end and user view is refreshed on a regular cadence.      |

### Non-functional Requirements
| No | Non-functional Requirement|
| :------------- |:-------------|
| NFR1      | Historical data is kept safe and private. |
| NFR2      | No user can see other user's historical data. |
| NFR3      | No profiling is done based on the data collected from the social media. |
| NFR4      | User credentials are kept safe and encrypted. |
| NFR5      | The app is able to serve 100 concurrent users. |
| NFR6      | Database can scale to higher capacity. |
| NFR7      | Disaster recovery is planned. |
| NFR8      | Site is highly available to users from different regions. |
| NFR9      | It is easy to do future deployments. |
| NFR10      | Project is documented with details. |
| NFR11      | Secret values are not hard coded in the codebase and not shared in GitHub. |
| NFR12      | Searching is easy and doesn't require user training. |
| NFR13      | Analysis is easy to understand and readable. |

### Mockups

Login screen

![](https://i.ibb.co/0hxyKWJ/login.png)

Landing page

![](https://i.ibb.co/4drQBKP/landing-page.png)

Result screen

![](https://i.ibb.co/zGnH6gq/popular-people.png)