# ClassRoom Guardian

Hackathon project: a Microsoft Power Platform solution for recording
school incidents and following them up. This repository holds the
unpacked solution (`solutions/ClassroomGuardian`):

- `entities/`, `entityrelationships/`: Dataverse tables for students,
  parents, teachers, school administrators and incidents, and the links
  between them.
- `canvasapps/`: the incident management canvas app.
- `appmodules/`, `appmodulesitemaps/`: model-driven app and site maps
  (behaviour trends, incident filter).
- `modernflows/`: a cloud flow that runs on Dataverse changes, calls an
  AI Builder custom prompt and updates the record.
- `msdyn_plans/`: the plan documents with sample data.

# Setup instructions

1-Import the solution

2-Flow:

    a.For the connections it should be under a service
	account.

    b.The service account needs access to the tables
	in the data verse, AI Builder Model

    c.In the flow - > Trigger condition replace`<service-account-guid>`
	with the service accounts guid

Example of trigger condition:

`@not(equals(triggerOutputs()?['body/_modifiedby_value'], '269592a8-5ef6-ef11-9341-7c1e52168ba1'))`
