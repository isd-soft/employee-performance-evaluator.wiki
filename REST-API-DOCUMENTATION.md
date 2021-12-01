# REST API DOCUMENTATION
## Endpoints overview tables
### AuthetificationController - /api/auth
<table>
   <tr>
      <th>Endpoint</th><th>Method</th><th>Security</th><th>Parameters</th> <th>Response status</th><th>Response body</th> 
   </tr>
   <tr>
      <td>/register</td><td>POST</td><td>public</td><td>Body:{email, firstname, lastname, birthDate, employmentDate,<br> phoneNumber, jobPosition, bio, password, passwordConfirmation}</td><td>200</td><td>User dto</td> 
   </tr>
   <tr>
      <td>/jobs</td><td>GET</td><td>public</td><td></td><td>200</td><td>Job titles list</td> 
   </tr>
   <tr>
      <td>/login</td><td>POST</td><td>public</td><td>Body:{email, password}</td><td>200</td><td>User dto</td> 
   </tr>
</table>

### UserController - /api/users
<table>
   <tr>
      <th>Endpoint</th><th>Method</th><th>Security</th><th>Parameters</th> <th>Response status</th><th>Response body</th> 
   </tr>
   <tr>
      <td></td><td>GET</td><td>private</td><td></td><td>200</td><td>All users dtos list</td> 
   </tr>
   <tr>
      <td>/{id}/buddies</td><td>GET</td><td>private</td><td></td><td>200</td><td>All buddies dtos list</td> 
   </tr>
   <tr>
      <td>/{id}/teams</td><td>GET</td><td>private</td><td></td><td>200</td><td>List of teams dtos</td> 
   </tr>
   <tr>
      <td></td><td>POST</td><td>private</td><td>Body:{email, firstname, lastname, birthDate, employmentDate,<br> phoneNumber, jobPosition, bio, password, passwordConfirmation}</td><td>200</td><td>User dto</td> 
   </tr>
   <tr>
      <td>/{id}</td><td>GET</td><td>private</td><td></td><td>200</td><td>User dto</td> 
   </tr>
   <tr>
      <td>/{id}</td><td>PUT</td><td>private</td><td>Body:{email, firstname, lastname, birthDate, employmentDate,<br> phoneNumber, jobPosition, bio, imageBytes, buddyId, password, passwordConfirmation}</td><td>200</td><td>User dto</td> 
   </tr>
   <tr>
      <td>/{id}</td><td>DELETE</td><td>private</td><td></td><td>200</td><td>User dto</td> 
   </tr>
   <tr>
      <td>/password/{id}</td><td>PUT</td><td>private</td><td>Body: {oldPassword, newPassword, newPasswordConfirmation}</td><td>200</td><td>Password dto</td> 
   </tr>
   <tr>
      <td>/{id}/assignedUsers</td><td>GET</td><td>private</td><td></td><td>200</td><td>List of users dtos</td> 
   </tr>

</table>

### AssessmentController /api/

<table>
   <tr>
      <th>Endpoint</th><th>Method</th><th>Security</th><th>Parameters</th> <th>Response status</th><th>Response body</th> 
   </tr>
   <tr>
      <td>users/{id}/assessments</td><td>POST</td><td>private</td><td>Body:{id, evaluatedUserFullName, evaluatorFullName, title, description, jobTitle, overalScore, status, isTemplate, cancellationReason, startDate, endDate, userId, startedById, evaluationGroups, personalGoals, departmentGoals, feedbacks}</td><td>200</td><td>Assessment dto</td> 
   </tr>
   <tr>
      <td>users/{id}/assessments</td><td>GET</td><td>private</td><td></td><td>200</td><td>Assessment dto</td> 
   </tr>
   <tr>
      <td>/assessments</td><td>GET</td><td>private</td><td></td><td>200</td><td>List of assessments dtos</td> 
   </tr>
   <tr>
      <td>/assessments/{id}</td><td>GET</td><td>private</td><td></td><td>200</td><td>Assessment dto</td> 
   </tr>
   <tr>
      <td>/assessments/{id}</td><td>PUT</td><td>private</td><td>Body:{id, evaluatedUserFullName, evaluatorFullName, title, description, jobTitle, overalScore, status, isTemplate, cancellationReason, startDate, endDate, userId, startedById, evaluationGroups, personalGoals, departmentGoals, feedbacks}</td><td>200</td><td>Assessment dto</td> 
   </tr>
   <tr>
      <td>users/{userId}/assessments/{assessmentId}/feedbacks</td><td>POST</td><td>private</td><td>Body:{id, authorId, authorFullName, context, assessmentId}</td><td>200</td><td>Feedback dto</td> 
   </tr>

   <tr>
      <td>users/{userId}/assessments/{assessmentId}/feedbacks</td><td>PUT</td><td>private</td><td>Body:{id, evaluatedUserFullName, evaluatorFullName, title, description, jobTitle, overalScore, status, isTemplate, cancellationReason, startDate, endDate, userId, startedById, evaluationGroups, personalGoals, departmentGoals, feedbacks}</td><td>200</td><td>Assessment dto</td> 
   </tr>
   <tr>
      <td>assessments/{id}</td><td>DELETE</td><td>private</td><td></td><td>200</td><td>Assessment dto</td> 
   </tr>
   <tr>
      <td>assessments-information</td><td>GET</td><td>private</td><td></td><td>200</td><td>List of assessment information dtos</td> 
   </tr>
</table>

### AssessmentTemplateController /api/assessments-templates/

<table>
   <tr>
      <th>Endpoint</th><th>Method</th><th>Security</th><th>Parameters</th> <th>Response status</th><th>Response body</th> 
   </tr>
   <tr>
      <td></td><td>POST</td><td>private</td><td>Body:{id,title, description, jobTitle, status, isTemplate, CreationDate, evaluationGroupDto}</td><td>200</td><td>Assessment template dto</td> 
   </tr>
   <tr>
      <td></td><td>GET</td><td>private</td><td></td><td>200</td><td>List of assessment template dtos</td> 
   </tr>
   <tr>
      <td>/{id}</td><td>GET</td><td>private</td><td></td><td>200</td><td>Assessment template dto</td> 
   </tr>
   <tr>
      <td>/{id}</td><td>PUT</td><td>private</td><td>Body:{id,title, description, jobTitle, status, isTemplate, creationDate, evaluationGroupDto}</td><td>200</td><td>Assessment template dto</td> 
   </tr>
   <tr>
      <td>/{id}</td><td>DELETE</td><td>private</td><td</td><td>200</td><td>Assessment template dto</td> 
   </tr>
</table>

### ExportController /api/export
<table>
   <tr>
      <th>Endpoint</th><th>Method</th><th>Security</th><th>Parameters</th> <th>Response status</th><th>Response body</th> 
   </tr>
</table>