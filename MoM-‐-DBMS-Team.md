# Welcome to the DBMS Team wiki!

**Purpose:**   
This document serves as a structured record of our weekly meetings, capturing key discussions, attendees, decisions, and action items. By maintaining a clear and organized log, we ensure transparency, accountability, and continuity across our team’s activities.

**Scope & Accessibility:** 
The minutes of each meeting will be documented and uploaded to the respective repository’s Wiki tab for easy reference. This documentation is publicly visible to maintain openness and facilitate collaboration.

---

**Guidelines for Documentation:**

Date & Time: Monday (Weekly) - 04:00 PM PST - Pacific Time (USA)

Attendees: Pallavi Chitrada, Ashutosh Khobarkede, Sharanya Gowda

Topics Discussed: Reviewed the project tracker, updated outstanding issues, and accurately categorized them for improved tracking and resolution.

Action Items: [List of action items with assigned owners and deadlines, if applicable]
<details>

Date: 08/18/2025
Attendees: 
Pallavi (Team Lead / Database Head)
Sharanya (Project Manager)
Harathi (New Volunteer)
Gopi (Database Contributor)
Ashutosh (Project Manager)

Topics Discussed:
The meeting opened with a brief onboarding update. Pallavi confirmed that several new volunteers, including Harathi, had completed their onboarding tasks and are awaiting assignments. She emphasized the need for all team members to complete the onboarding form to help track active contributors.
Current work focuses on issues #35 and #36, which involve collecting and structuring country and state data. Pallavi clarified the repository workflow — the primary development branch (pallavi-chitra) is awaiting review and approval from Mohan before merging into the main branch. Database credentials and IAM access are temporarily on hold until the updated master credentials are finalized.
A major portion of the discussion addressed database automation. The team agreed on developing automated scripts for inserting CSV data related to help requests, organizations, and metadata tables. Clarifications were provided regarding “population scripts,” confirming they refer to structured CSV files, not code. The schema for help categories will be refined to handle multiple data types, such as lists for preferred meal types.
Additionally, Pallavi introduced the use of Pulumi scripts for managing multiple environments and encouraged members to familiarize themselves with it. She also reiterated the importance of using the group chat for updates and queries to ensure better coordination.

Action Items:
All Members: Complete onboarding and status forms; use the group chat for coordination.
Pallavi: Finalize and share the wiki page with credentials and tool documentation.
Mohan: Review and approve the pallavi-chitra branch for main merge.
Gopi & Team: Develop automation scripts for CSV data population; update country, state, and city files.
Arjun: Implement automation for the organization table.
Project Managers: Finalize schema decisions for help categories and metadata.
Volunteers: Explore Pulumi scripts for environment setup and future deployment tasks.

---------------------------------------------------------------------------------------------------------------------------------------------------------
 Attendees: 
 ●  Pallavi Chitrada. 
 ●  Tanvi Mahajan. 
 ●  Anusha Gurugubelli. 
 ●  Arup Chauhan. 
 ●  Gowthami Abbaraju. 
 ●  Jasmitha Sri Akurathi. 
 ●  Joshitha Uppalapati. 
 ●  Siddhant Survase. 
 Topics discussed: 
 ●  Tanvi Mahajan's Progress (Issue 95):   Tanvi has completed the script preparation for the 
 Ireland region and uploaded the document to the development branch. She is currently 
 working on the next task, which is ensuring uniformity in datetime attributes. She was 
 instructed to raise another Pull Request (PR) to the main branch but not accept it. Tanvi 
 was also advised to compare the script with the actual database, specifically checking for 
 trigger functions that might not be in the main branch. She was told to prioritize the 
 integration issue and try to resolve it by Wednesday because production is scheduled for 
 the 19th. 
 ●  Arup Chauhan's Progress (Pulumi Script):   Arup is working  on the Infrastructure as 
 Code (IaC) Pulumi script and has created a local script for testing. He needs credentials 
 for AWS VPC and a subgroup to proceed with complete testing. He was advised to join 
 the DevOps team group and drop a text message about needing permissions. 
 ●  Anusha Gurugubelli's Progress (Audit Scripts):   Anusha  and Gowthami have both 
 written scripts. Anusha's alternative script only runs in PGAdmin using PostgreSQL 
 syntax. The speaker plans to cut some work with them and will create three subcategories 
 for audit issues: security and access audit, operational/resource handling audit, and data 
 integrity and validation audit. Anusha asked for an update on the schema diagram 
 documentation, which the speaker will pick up. 
 ●  Gowthami Abbaraju's Progress (Audit Scripts and Health Categories):   Gowthami is 
 ready to work on the subcategories for audit scripts once they are created. She was told 
 that the health categories have changed and that the same issue will be reopened with 
 the necessary changes. 
 ●  Jasmitha Sri Akurathi's Progress (Wiki Pages):   Jasmitha  is working on wiki pages for 
 enum tables and was asked to post the link in the issue comments. 
 ●  New Tasks for Jasmitha Sri Akurathi:   She was assigned  two new tasks: updating the 
 existing "comments" table using ALTER commands to link it with the "request" table, and 
 creating a new "about us" table. 
 ●  Missing Attendees:   Pratamesh, Ankita, and Snail were  not at the meeting, and Siddhant 
 Survase will follow up with them. The speaker also asked about Chitendra Gudu and 
 Gopichand, who had not been heard from. 
 ●  Joshitha Uppalapati's Task (Save and Continue):   Joshitha  is currently handling the 
 "save and continue" issue. The speaker said they would handle this issue and complete it 
 by tomorrow, and advised her to start a new request from Wednesday. Her new task is to 
check the relationships of the "organization" table with the "users" table, as a CSV file was 
deleted and a new mapping table is needed. 
Action items: 
●  Tanvi Mahajan: 
○  Raise another PR to the main branch for Issue 95 but do not accept it. 
○  Recheck the script with the actual database, especially for any missing sequence 
functions. 
○  Write a message to the group listing any functions present in the database but 
missing from the main branch. 
○  Compare the script with the database and push any changes to the development 
branch. 
○  Prioritize the integration issue and aim to resolve it by Wednesday. 
○  Create a new Draw.io diagram for all 43 tables, make it public, and give access to 
the 11 people working on DB. 
●  Arup Chauhan: 
○  Create a new branch for the IaC Pulumi script. 
○  Join the DevOps team group. 
○  Post a message in the DevOps group requesting permissions for the VPC and 
security group ID needed for testing. 
○  Block a time slot in the calendar for the weekly meeting link. 
●  Anusha Gurugubelli: 
○  Continue working on the audit script. 
○  Post the current documentation for the schema diagram in the comment section. 
●  Gowthami Abbaraju: 
○  Stay after the call to connect with the speaker regarding the health categories 
issue. 
●  Jasmitha Sri Akurathi: 
○  Post the link to the wiki pages for enum tables in the issue comments. 
○  Work on the ALTER commands to update the "comments" table to link it with the 
"request" table. 
○  Create the "about us" table. 
○  Complete the new table scripts and submit them to the test branch by today or 
tomorrow, before the scrum. 
●  Joshitha Uppalapati: 
○  Check the relationships of the "organization" table with the "users" table. 
○  Receive credentials for the database from the speaker.
---------------------------------------------------------------------------------------------------------------------------------------------------------
Date: 1/12/2025
Attendees:
Pallavi, Swayansiddha (Swan), Vikashini, Joshitha, Tanvi, Ashutosh
Others Mentioned: Prachi, Rashmi, Anusha, Gautami, Prathmish, Justmita

Topics discussed:
Onboarding & Access:
Swayansiddha still lacks GitHub access. Pallavi will coordinate access and assign onboarding tasks. DB team focus recommended.
Database & Schema Work:
DEV instances ready. Team will proceed with schema improvements, table pluralization, and user table refactor (user_additional_details). Changes to be coordinated and applied together.
Audit Automation:
Audit scripts to be automated for permissions, usage, and operational performance.
Vikashini: Main audit issues and user table changes
Joshitha: Operational performance audits and sample scripts
Target: complete before QA instance creation.
Regional Sync (VA & IE):
Tanvi and Prathmish to ensure schema parity, including last_updated columns. Changes planned for Thursday.
Meeting Storage Design:
Approved normalized schema (meetings + meeting_attendees) instead of JSON for analytics and integrity.

Action items:
Pallavi: Request GitHub org membership for Swayansiddha; assign onboarding tasks; review PRs and documentation.
Swayansiddha: Provide GitHub repo name/ID and engage once access is granted.
Vikashini: Post comments/PR for issue 179 and audit sub-issues; review Anusha’s documentation and implement audit scripts as needed; complete before Wednesday night if possible.
Tanvi: Prepare ALTER scripts for column changes (last_updated additions, emergency numbers), add function/trigger comments, coordinate with Prathmish; schedule Thursday morning for changes.
Joshitha: Implement sample operational performance scripts (issue 16); later prepare capacity calculation document; coordinate with CI/CD team for integration.
Team: Coordinate Thursday morning session to apply schema changes across Virginia and then sync Ireland; test operational audits and update documentation.



