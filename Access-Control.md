# Access control involves limiting what objects can be available to what subjects according to what rule

## Role-Based Access Control (RBAC) 

### Role-based access control provides each worker privileges based on what role they have in the organization 

Only Human Resources has access to personnel files, for example; only Finance has access to bank accounts; each manager has access to their own direct reports and their own department. Very high-level system administrators may have access to everything; new employees would have very limited access, the minimum required to do their job


Monitoring these role-based permissions is important because if one person’s permissions are expanded for a specific reason—say, a junior worker’s permissions might be expanded so they can temporarily act as the department manager—but their permissions aren’t changed back when the new manager is hired, then the next person to come in at that junior level might inherit those permissions when it is not appropriate for them to have them. This is called **privilege creep or permission creep.** 

## Privileged Access Management 

### Privileged access management provides the first and perhaps most familiar use case. Consider a human user identity that is granted various create, read, update, and delete privileges on a database. 

![image](https://github.com/user-attachments/assets/74ef1ea4-00bd-4c9a-b1cd-66743a799819)


## Authroized Versus Unauthorized Personnel 

### Subjects are given authorized access to objects after they have been authenticated. 

### Authentication is confirming the identity of the subject.

### Once a subject has been authenticated, the system checks its authorization to see if it is allowed to complete the action it is attempting

* This is usually done via a security matrix accessed by the system controlling the access, based on pre-approved levels. 
 * For example, when a person presents an ID badge to the data center door, the system
checks the ID number, compares that to a security matrix within the system, and unlocks the door if the ID is authorized. 
* If the ID is not authorized to unlock the door, it will remain locked. 
   * In another example, a user attempts to delete a file. 
   * The file system checks the permissions to see if the user is authorized to delete the file. 
   * If the user is authorized, the file is deleted. If the user is not authorized, an error message is displayed, and the file is left untouch

