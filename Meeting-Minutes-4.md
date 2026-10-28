# Meeting 4: [Part 3] - 10-27-2026

Fixing part 2 deliverables (first deliverable for part 3):
- **look at feedback text file from part 2**
- Update CRC card for part 2
  - lottery redraw not explicitly put as a card?

Part 3 clarification:

- id is the same for owner and entrant, with flags distinguishing
- lottery selects subset of entrants —> they receive invitations (invitations are first come first serve, so lottery winners may not be able to accept the invitation to reserve a campsite)
- replace hardcoded data with fake data in database by the time we reach the demo
- need a review for PRs and review that all acceptance criteria pass in every issue
- be mindful of a prototype of a expectedly large screen
- navtesting is not super necessary until demo
- make a wiki page for definitions so everyone is on the same page
	- uml for large classes so definitions are easily accessible
- campsite and entrant models are expected to be large
	- may want to differentiate entrant model in database and entrant model in profiles screen?
- set up CI workflows (tool-use deliverable)
	- set up unit tests to be run by pipeline (just copy by the yml file from lab 8, but change the working directory)

Notes:
- admin logs for messages before halfway point
- owners sending messages after halfway point
- note that there is fake data
- filtering before search, settings regarding filters (should be done together)
- able to show parent-child relationships in github issues for related issues
- descriptive comments and dokka documentation