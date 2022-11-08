# About the App
LinkMe is a web based note-taking and posting application. Users can accumulate information from different resources in order to organize it, tag it and share it with other people. Moreover, users users can browse through spaces or tags to discover contents in a specific area.
# Terminology
**Post**: Post is the smallest part which contains subject and willing to share substance and created date. Moreover, it can include labels, comments, links.\
**Label**: label means that keywords. Each post can contain more than 1 label.\
**Subject**: subject is the main topic of the post. One post can have only one subject. \
**User**: User is who has an account on the system.
# User Scenarios
Amy is working as an Data Scientist in a tech company that builds AI Product solutions in computer vision. Amy frequently come across with usefull contents for his job while browsing through social media. Amy needs a notetaking space to keep these contents organized. Moreover, Amy wants to share these organized contents with her peers and would like to access her peers' content recommendations from one place.

# Requirements
## Functional Requirements
- Users shall have unique email addresses.
- Users shall have unique usernames.
- The system shall support searching by keyword.
- The system shall support searching by topic.
- The system shall support labelling on contents.
- The system shall contain a follow mechanism.
- The system shall capture content from social media.
- The system shall investigate content in social media platforms, such that twitter and reddit.
- The system shall provide an API to communicate supported apps, namely twitter and reddit. 
- The system shall support multidirectional content sharing with supported social media apps through an API.
- The system shall support interchange of contents between buckets of the user.
- When user sends a content from twitter, the system shall save it to the users default storage bucket.
- Users shall be able to sign up with third party applications. (Google and Facebook).
- Users shall be able to sign up with email address.
- When user enters a topic, the system shall list all related content from social media.
- Users shall be able to sign in with third party applications. (Google and Facebook)
- Users shall be able to sign in with email address.

- The App should be in English.

# Elicitation Questions
- Is this App going to web based or mobile app or both?
- Is this App going to be paid or free?
- Does this App support third Party login or subscription (Google and Facebook)?
- Do users have to register for this app?
- Can this App interact with other Apps through an API?
- Can this App enables to share the users content with other users?
- Can this App enables to share the users content in other Applications?
- Does this App have an cold storage Database?
- Does the architecture of the App horizontally or vertically scalable?
- How this App manages to load balancing under intense workloads?
- Is this App going to be deployed on-premise or on cloud services? If so, which cloud service?
- Does this App contain a advanced searching mechanism?
- Can users within the App follow each other?
- Can users specify the social media platforms to gather content?
- Can users share the content of interest directly from other Applications? 
## Non-Functional Requirements
- The App shall be deployed on AWS.
- The App shall be developed by Django framework.
- The App shall have a cold storage database.
- The App shall have a Postgre database.