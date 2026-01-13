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



