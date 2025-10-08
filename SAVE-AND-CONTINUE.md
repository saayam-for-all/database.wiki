**OBJECTIVE**
This Documentaiton outlies a comprehensive system designed to manage multi-step application process, the primary goal is to build a  lightweight, cost-free with zero or minimal budget and maximize simplicity, flexibility and reliability without any paid tools or complex authentication systems, that allows users to start a multi-step application, saves progress automatically and the user can resume later from exactly where they left off, using only email address without any accounts or passwords and automatically delete the abandoned drafts after 30 days(assuming 30 days is the maximum limit or the cut off time through out the document). By using email addresses as the primary identifier and storing application data in a flexible format, we eliminate common barriers to implementation while ensuring the system can adapt to changing requirements

**METHODOLOGY**
THE Whole idea of the system is concept of a "draft", where each users in-progress application is stored as a draft record and acts as a personal workspace. This draft record has two essential components
1. Digital Junk Drawer (Application Data Container)
This maintains a comprehensive record of the information the user has entered such as name,phone_number etc. in a flexible JSON format and this container also supports different data types such as Text, mutiple-choice responses, and nested information structures. This approach also gives the flexibility to keep the same data base even though the fields evolve.
2. DIGITAL BOOKMARK(Last_completed_step)
This helps in tracking the user current position and ensures the returned users are redirected to the exact step where they left off previously.
Together these provide state persistence, seamless resumability and Future proof form flexibility.
3.Email-based identification
instead of traditional username/password authentication, the system uses email as unique identifiers Even though it has some flaws,this approach provides with several advantages like automatic prevention of duplicate applications from the same individual and NO password recovery mechanisms required and familiar identification method for users of all technical levels.

**DATABASE DESIGN AN IMPLEMENTATION**
For this approach i have gone with the idea of Single Table Design, Significantly reducing complexity and maintainance requirements. Using PostgreSQL
**PSUEDO CODE**
CREATE TYPE application_status AS ENUM ('in_progress', 'submitted', 'abandoned');

**_**CREATE TABLE drafts (**_**
    **_**draft_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),**_**
    **_**user_id TEXT NOT NULL, -- storing the user's email**_**
    **_**status application_status NOT NULL DEFAULT 'in_progress',**_**
    **_**last_completed_step TEXT,**_**
    **_**application_data JSONB DEFAULT '{}'::jsonb,**_**
    **_**created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),**_**
    **_**updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()**_**
**_**);**_**


Notes:
user_id: stores applicant email address, ensures email format validity and allows only one active draft permitted per email address unless the existing application is discarded.
status: Tracks the current state of the application either "in-progress","submitted","abandoned" 
last_completed_step: records the most recent step the user sucessfully completed
application_data: JSON/JSONB container for all form responses allowing nested structured and various data types
created_at and Updated_at: Timestamp for auditing and cleanup process and identifying stale drafts for automatic removal.

**END 2 END WORKFLOW**
STEP 1 : Email based identity 
When an interested party or an applicant visits the application portal, they encounter a simple interface requesting their email address, and the system performs a quick check for existing drafts associated with the provided email. Now, if a draft exists with the same email-id, If a draft exists the user can be redirected to last_completed_step and complete the previous application and if No draft exists a new draft record can be created for the user. We can also add a pop-up or a option can be displayed to the user to either continue the previous application or discard and start a new application if a draft already exists and the applicant want to start again.
if an existing draft occurs : 
Search for any draft matching the email with status = 'in_progress'
_SELECT * FROM drafts_
_WHERE user_id = :email _
_AND status = 'in_progress';_
Resume from the saved _last_completed_step_
If no existing in-progress draft is found for the email:

A new entry is created in the drafts table

_status = 'in_progress'_
_application_data = {}_
_last_completed_step = NULL_

**STEP 2:  Automatic Save Functionality**
The system incorporates multiple automatic save triggers to prevent data loss:
Typing Pause Detection
After a user stops typing for a predetermined interval (typically 1-2 seconds), the system automatically saves the current field values. This debounced approach balances performance with data protection.
Navigation Events
When users move between form steps, either forward or backward, the system captures and saves all data from the current step before proceeding.
