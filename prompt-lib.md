Create a React UI mockup for an analytics platform.

MAIN PAGE
Show 4 cards:
- Library
- Create Analysis
- Create Workflow
- TestOps (product)

LIBRARY FLOW
When user clicks Library:
show cards:
- Datasets
- Workflows
- Analysis
- Scripts

Clicking each card shows a list of objects.

TESTOPS FLOW
When user clicks TestOps:
show TestOps home with:
- TestOps Library
- Create Test Rule

TestOps Library shows:
- DPAT Rules
- GDBN Rules

Rules are workflows with domain tag = testops.

UX REQUIREMENTS
- card based navigation
- simple clean layout
- consistent structure between core library and product library
- show that TestOps objects are not visible in base library
- demonstrate concept of unified catalog with filtered views

TECH
React
Tailwind
grid layout
cards
simple navigation state

Keep UI minimal and conceptual.