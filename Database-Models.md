# Database Models

Work in progress.

### Project
- ProjectID
- Name (text)
- Description (long text)
- URL (long text)
- DateAdded (datetime)
- DateUpdated (datetime)
- CreatedBy (text)

### ProjectChecklist
- ProjectID
- ChecklistID
- Passed (Boolean)
- DatePassed (datetime)

### ChecklistItems
- ChecklistID
- Name (text)
- Description (long text)
