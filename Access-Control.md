# Access control involves limiting what objects can be available to what subjects according to what rule

## Role-Based Access Control (RBAC) 

### Role-based access control provides each worker privileges based on what role they have in the organization 

Only Human Resources has access to personnel files, for example; only Finance has access to bank accounts; each manager has access to their own direct reports and their own department. Very high-level system administrators may have access to everything; new employees would have very limited access, the minimum required to do their job


Monitoring these role-based permissions is important because if one person’s permissions are expanded for a specific reason—say, a junior worker’s permissions might be expanded so they can temporarily act as the department manager—but their permissions aren’t changed back when the new manager is hired, then the next person to come in at that junior level might inherit those permissions when it is not appropriate for them to have them. This is called **privilege creep or permission creep.** 

## Mandatory Access Control (MAC) 

### Mandatory access control is determined by the owner of the assets on an across-the-board basis, with little individual decision-making about who gets access. 

* For example, at certain government agencies, personnel must have a certain type of security clearance to get access to certain areas. 
* In general, this level of access is set by government policy and not by an individual giving permission based on their own judgment.

A **mandatory access control (MAC)** policy is one that is uniformly enforced across all subjects and objects within the boundary of an information system. 

In simplest terms, this means that only properly designated security administrators, as trusted subjects, can modify any of the security rules that are established for subjects and objects within the system. 

This also means that for all subjects defined by the organization (that is, known to its integrated identity management and access control system), the organization assigns a subset of total privileges for a subset of objects, such that the subject is constrained from doing any of the following: 

* Passing the information to unauthorized subjects or objects
* Granting its privileges to other subjects
* Changing one or more security attributes on subjects, objects, the information system or system components
* Choosing the security attributes to be associated with newly created or modified objects
* Changing the rules governing access control

![image](https://github.com/user-attachments/assets/ec9c6d27-c784-467f-ae11-f1c40e0e3912)

## Discretionary Access Control (DAC) 

### Discretionary access control (DAC) is a specific type of access control policy that is enforced over all subjects and objects in an information system

* Discretionary access control systems allow users to establish or change these permissions on files they create or otherwise have ownership of.
* DACs are not very scalable; they rely on the access control decisions made by each individual object owner, and it can be difficult to find the source of access control issues when problems occur.
* Most information systems are DAC systems. In a DAC system, a user who has access to a file is able to share that file with or pass it to someone else. 
  * It is at the discretion of the asset owner whether to grant or revoke access for a user. 
  * For access to computer files, this can be shared file or password protection. 



![image](https://github.com/user-attachments/assets/829a1e1b-671c-4e9b-a5ab-02ec64794bfb)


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
   * If the user is authorized, the file is deleted. If the user is not authorized, an error message is displayed, and the file is left untouchable

## How users are provisioned 

### Situations that call for provisioning new user accounts or changing privileges include: 

### A New Employee 

When a new employee is hired, the hiring manager sends a request to the security administrator to create a new user ID. This request authorizes creation of the new ID and provides instructions on appropriate access levels. Additional authorization may be required by company policy for elevated permissions. 

### Change of Position 

When an employee has been promoted, their permissions and access rights might
change as defined by the new role, which will dictate any added privileges and
updates to access. At the same time, any access that is no longer needed in the new job will be removed. 

### Separation of Employment 

When employees leave the company, depending on company policy and procedures, their accounts must be disabled after the termination date and time. It is recommended that accounts be disabled for a period before they are deleted to preserve the integrity of any audit trails or files that may be owned by the user. Since the account will no longer be used, it should be removed from any security roles or additional access profiles. This protects the company, as the separated employee is unable to access company data after separation; it also protects them because their account cannot be used by others to access data

![image](https://github.com/user-attachments/assets/f7477e24-b571-4603-9a5c-f9abc054ce23)

## Privileged Accounts 

### Privileged accounts are those with permissions beyond those of normal users, such as managers and administrators. 

###  Broadly speaking, these accounts have elevated privileges and are used by many different classes of users, including: 

* **System administrators:** 
   * Have the principal responsibilities for operating systems, application deployment, and performance management. 

* **Help desk or IT support Staff** 
    * Often need to view or manipulate enpoints, servers, and application platforms by using privileged or restricted operations. 

* **Security Analysts** 
   * Who may require rapid access to the entire IT infrastructure, systems, endpoints, and data environment or the organization. 

* Other classes of privileged user accounts may be created on a per-client or per- project basis, to allow a member of that project or client service team to have greater control over data and applications.
* These few examples indicate that organizations often need to delegate the capability to manage and protect information assets to various managers, supervisors, leadership, or support staff with differing levels of authority and responsibility. 
* This delegation, of course, should be contingent upon trustworthiness, since misuse or abuse of these privileges could lead to harm for the organization and its stakeholders.

### Typical measures used for moderating the potential for elevated risks from misues or abuse of privileged accounts include the following: 

* More extensive and detailed logging than regular user accounts 
* More stringent access control than regular user accounts 
* deeper trust verification than regular user accounts. 
* More auditing than regular user accounts. 