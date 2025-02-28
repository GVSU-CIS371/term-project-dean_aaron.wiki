# Personal Task Manager - Project Proposal 
## Dean and Aaron
### App Overview
Our Personal Task Manager web application will help users organize their daily tasks, set priorities, track progress, and manage deadlines efficiently. Unlike most task managers that focus only on individual productivity, our app will include collaborative features allowing users to share task templates and work together on shared projects. This application addresses the common problem of task management and collaboration that students and professionals face daily. The unique aspect of our app is the combination of both personal and collaborative task management in a single interface, with smart prioritization features and progress tracking. Potential users include students managing coursework, professionals tracking work tasks, or anyone who needs to organize their daily responsibilities while occasionally collaborating with others.
### Team Responsibilities
Aaron:
- Front end mockup and design, creating categories and shared templates tables, shared user implementation between tasks. 
Dean:
- Front end Mockup and design, creating users and tasks tables, shared user implementation between tasks. 
### Database Design
Our database will consist of the following collections in Cloud Firestore:
#### Users Table
- UserID (primary key)
- Email
- DisplayName
- LastLogin
#### Tasks Table
- TaskID (primary key)
- UserID (foreign key)
- Title
- Description
- DueDate
- Priority (High, Medium, Low)
- Status (Not Started, In Progress, Completed)
- CreationDate
- LastModified
- IsShared (Boolean)
- SharedWith (Array of UserIDs)
- Category (Work, Personal, School, etc.)
- ReminderTime
#### Categories Table
- CategoryID (primary key)
- UserID (foreign key)
- Name
- Color
- IsDefault
####SharedTemplates Table
- TemplateID (primary key)
- CreatorID (foreign key)
- Title
- Description
- Tasks (Array of task objects)
- IsPublic (Boolean)
- DownloadCount

