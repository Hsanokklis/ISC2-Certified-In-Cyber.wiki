## What is a Security Control? 

## A control is a safeguard or countermeasure designed to preserve Confidentiality,
Integrity and Availability of data. 

* **Access control** involves limiting what objects can be available to what subjects according to what rule

## Controls Overview

![image](https://github.com/user-attachments/assets/1908fa6d-d07e-40fa-b687-4a7c7cdb3fdd)

### Subjects 

**A subject can be defined as any entity that requests access to assets** 

* Is a user, a process, a procedure, a client (or a server), a program, or a device such as an endpoint, workstation, smartphone or removable storage device with onboard firmware.
* Is active: It initiates a request for access to resources or services.
* Requests a service from an object.
* Should have a level of clearance (permissions) that relates to its ability to successfully access services or resources.

### Objects 

**Anything that a subject attempts to access is referred to as an object** 

* An object is a device, process, person, user, program, server, client, or other entity that responds to a request for service. 

* Whereas a subject is active in that it initiates a request for a service, an
object is passive in that it takes no action until called upon by a subject. 
   * When requested, an object will respond to the request it receives, and if the request is wrong, the response will probably not be what the subject really wanted either. 

* An object has an owner, and the owner has the right to determine who or what should
be allowed access to their object. Quite often the rules of access are recorded in a
rule base or access control list. 

* Is a building, a computer, a file, a database, a printer or scanner, a server, a communications resource, a block of memory, an input/output port, a person, a software task, a thread, or a process.
* Is anything that provides service to a user.
* Is passive.
* Responds to a request.
* May have a classification.

### Rules

**An access rule is an instruction developed to allow or deny access to an object by comparing the validated identity of the subject to an access control list.**

One example of a rule is a firewall access control list. By default, firewalls deny access from any address to any address, on any port. For a firewall to be useful, however, it needs more rules. A rule might be added to allow access from the inside network to the outside network. Here we are describing a rule that allows access to the object “outside network” by the subject having the address “inside network.” In another example, when a user (subject) attempts to access a file (object), a rule validates the level of access, if any, the user should have to that file

**A rule can:** 

* Compare multiple attributes to determine appropriate access.
* Allow access to an object.
* Define how much access is allowed.
* Deny access to an object.
* Apply time-based access

## Controls and Risks 

### A control serves to reduce the risk according to where it falls within the risk tolerance of the individual or organization.

![image](https://github.com/user-attachments/assets/be060c70-8931-4607-9bc5-bfd82e567356)

## Controls Assessments 

### Risk reduction depends on the effectiveness of the control. It must apply to the current situation and adapt to a changing environment.

## Role-Based Access Control 

* Allow access based on the role 
   * works well in a high-staff turnover and similar access requirements environment. 

