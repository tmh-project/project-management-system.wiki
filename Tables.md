users

projects
- id
- name (stirng)
- summary (nullable)

project_user
- id
- project_id (int)
- user_id (int)

task_statuses
- id
- project_id (int)
- status (meeting, investigate, develop, testing, review, review fix, bug fix, customer feedback fix, finished, rejected, pending)
	
tasks
- id
- project_id (int)
- issue_no (int, nullable)
- pull_no (int, nullable)
- summary (text, nullable)
- detail (text, nullable)
- task_status_id (int)
- start_date (datetime)
- end_date (datetime)
- remarks (text, nullable)

task_developers
- id
- task_id (int)
- user_id (int)

task_reviewers
- id
- task_id (int)
- user_id (int)

task_categoris
- id
- project_id
- name (feature, bug, customer feedback)

