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
The following data will be updated for every instance

_application_data_

_last_completed_step_

_updated_at_

**Step 3: Progress indicators**
We can also add an indicator to show the progress of the application, which can be derived from the value 0f the last_completed_step and total number of steps in the form definition. This can encourage the user to complete the application and also reduces drop-off rate by giving a clarity of progress after each step

example:
_Step X of Y  (e.g., “Step 2 of 5 — Experience & Availability”)_

**Step 4: Resume and Return**:
When a user revisits the application portal and provides their email address, the system first checks whether there is a previously saved draft associated with that email and marked as “in_progress.” If such a draft exists, the system automatically restores it and reloads the user’s previously entered information from the application_data field. The user is then returned directly to the step they last completed, as indicated by the last_completed_step value. If no draft is found for that email, a new application draft is created and the process begins from the first step, ensuring a seamless experience for both returning and first-time applicants.
                                                                                                                                                                  
**Step 5: Submit Application**
Once the user completes the final step of the application and confirms submission, the system captures any remaining input and saves it to the existing application_data record. The draft is then transitioned from its “in_progress” state to a “submitted” status to clearly indicate completion. At this point, the draft becomes read-only to prevent further changes unless explicitly reopened by an administrator. This finalization ensures the submitted application is preserved as a complete and accurate record of the user’s responses.

**Step 6 : Automatic 30-Day Cleanup**
To maintain a clean and privacy-conscious system, any draft that remains in an “in_progress” state without updates for 30 consecutive days is automatically removed. This cleanup is performed through a scheduled job—typically executed once per day—that evaluates the updated_at timestamp for each draft and deletes those that meet the inactivity threshold. Users can be informed of this policy through a brief message on the application portal, such as: “Unfinished applications are automatically deleted after 30 days of inactivity.” This approach prevents abandoned drafts from accumulating, safeguards personal data, and minimizes long-term storage requirements.

**Conclusion**
The Flexible Draft Model, enhanced with email-based identification, automatic progress saving, step tracking, and a 30-day cleanup policy, provides a practical and future-proof solution for volunteer-driven application systems. By relying on a single in-progress draft per email address, the process eliminates the need for traditional user accounts while still offering a seamless resume experience. Features like autosave and progress indicators reduce user frustration and abandonment, while automatic cleanup ensures storage remains efficient and secure over time. Taken together, these design choices strike a balance between simplicity, reliability, and long-term maintainability—making the system ideal for organizations operating with limited budgets and technical resources.