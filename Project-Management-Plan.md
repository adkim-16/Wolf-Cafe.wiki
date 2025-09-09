# Introduction

## Goals & Benefits: 
What are the goals of the enhancements, maintenances, and configuration issues that you’re expected to complete for the project? What would a finished solution look like? What are the benefits to the solution?

Our goal is to enhance the existing CoffeeMaker functionalities to allow for certain user roles to have certain permission for accessing their specific actions described in the use cases listed in the [Requirements](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/wiki/Requirements). We will categorize permission for particular functionalities under different roles. The finished solution should include the following enhancements to the CoffeeMaker application:

*Customer* shall be able to select one or more recipes to order, with a specified number for each ordered recipe. The customer's order total will show price of beverages order as well as sales tax, and tips if provided. The *Staff* is able to see the orders submitted by the users and selects orders to fulfill, and once an order is fulfilled, the customer's display will be updated to show that their order has been completed so they can pick up their order.

The configuration of permissions within an instance of the CoffeeMaker application will be accessible to a *Staff* user with the *Administrator* permissions. The updated application will permit *Administrators* with the *Staff* role to create users with the *Staff* role and edit, and delete users with the *Staff* and *customer* role. The *Administrator* will also be able to set the sales tax rate for the system depending on local standards.

The complete project will also include a **developers' guide** that describes the steps for adding new functionality into the existing system, which will provide instructions for creating a new user. It will also include a **users' guide** that describes how all users interact with the updated use cases. Both the Developers' Guide and Users' Guide will be listed in our team's wiki. We will also specify a **privacy policy** that will be abided to by WolfCafe.

These new added features and configurations to the CoffeeMaker application will allow for a fully integrated Coffee order fulfillment system. New configurations based on user roles will provided different views and access based on the role permissions. After implementing the new system, a coffee order initiated by a user with the customer role will be able to move through the system to a user with the Staff role, and on completion, will be returned back to the user with the customer role, marking the completion of an order "in process" and demonstrating a fully integrated beverage order fulfillment system.

(There are other optional elements for extra credit that can be included below)

# Feature-based Roles

Discuss how you will break into feature-based subteams for the project. Identify who will be on each sub-team and how subteams may change between Iteration 1 and 2 so that team members can gain experience in various roles.
* Admin (All actions allowed)
* Staff (add delete items and same permissions as customers, cannot order)
* Customer (create user with customer and order)

As part of this discussion, you may want to identify a team leader and sub-team leaders.

## Subteam 1 - Customer Roles Updated Functionalities
**Requires Enhancement*
* Scope:
    * Use Case 6: Request Order*
    * Use Case 13: Register User (Provided?)
    * Use Case 14: Login*
    * Use Case 15: Logout*
    * Use Case 19: Pickup Order*
* Iteration 1:
    * Leader: Frank
    * Members:
        * Frank Lin
        * Dennis Chen
        * Ellie Liang
* Iteration 2:
    * Leader: Frank
    * Members:
        * Frank Lin
        * Dennis Chen
        * Ellie Liang

## Subteam 2 - Staff Role Updated Functionalities
**Requires Enhancement*
* Scope:
    * Use Case 2: Add Recipe
    * Use Case 3: Delete Recipe
    * Use Case 4: Edit Recipe
    * Use Case 5: Update Inventory 
    * Use Case 7: Add Ingredients
    * Use Case 11: Fulfill Order*
    * Use Case 16: Add Item*
    * Use Case 17: Edit Item*
    * Use Case 18: Delete Item*
* Iteration 1:
    * Leader: Dennis Chen
    * Members:
        * Dennis Chen
        * Kevin Lin
        * Alyssa Kim
* Iteration 2:
    * Leader: Dennis Chen
    * Members:
        * Dennis Chen
        * Kevin Lin
        * Alyssa Kim

## Subteam 3 - Administrator privileges Updated Functionalities
**Requires Enhancement*
* Scope:
    * Use Case 8: Add Staff User*
    * Use Case 9: Edit User*
    * Use Case 10: Delete User*
    * Use Case 12: Edit Tax Rate*
* Iteration 1:
    * Leader: Kevin Lin
    * Members:
        * Dennis Chen
        * Kevin Lin
        * Ellie Liang
* Iteration 2:
    * Leader: Kevin Lin
    * Members:
        * Dennis Chen
        * Kevin Lin
        * Ellie Liang

# Process Plan

Outline how your team will follow the required processes and any team-specific processes.
(Best practices for working on the project such as pull request, commit messages tied to issue numbers, bug reports, ...)

Adhere to these [Technical Process Guidelines](https://pages.github.ncsu.edu/engr-csc326-staff/326-course-page/team-project/tp-process) while working on the Team Project.

## Requirements
Requirements for *each* Use Case must fulfil the **Done Criteria** as defined below:
* Wiki page describing the use case including:
  * Use Case Name
  * Preconditions
  * Main Flow
  * Subflows/Extensions
  * Alternative/Error Flows
  * Acceptance Scenarios

## Design
Design changes must fulfil the **Done Criteria** as defined below:
* Static design
  * 1 class diagram highlighting units added for full functionality of CoffeeMaker enhancements covering all use cases 
  * 1 wireframe for each frontend use case 
* Dynamic design
  * 1 Sequence diagram for *each* use case correlating to an *enhancement* to CoffeeMaker
  * 1 connected wireframes for each frontend use case indicating UI state changes
* Endpoint design
  * 1 wiki page describing the REST API calls for *each* use case correlating to an *enhancement* to CoffeeMaker
* All backend static and dynamic designs (class diagram, sequence diagrams) must be added to the "Diagrams" folder in WolfCafe backend of the main branch
* All frontend static and dynamic designs (connected wireframes) must be added to the "Diagrams" folder in WolfCafe frontend of the main branch

## Development
Development for *each* Use Case must fulfil the **Done Criteria** as defined below:
* **Issue** opened on GitHub for use case assigned to an owner, labelled as **"enhancement"**, and associated with the respective **"Milestone"**
* Code changes for developing a use case made on **feature branch** tied to an **owner** (i.e. "unityID/branchName")
* Code changes are accompanied by proper **Javadoc** comments
* **Commit message** uses **keyword** "Close/Closes/Closed/Fixes/Fixed" follow by the issue # associated with the use case (e.g. "Closes #10: Completes backend implementation for Use Case 8") 
* Code changes PRed into main branch by a team member other than the creator of the PR

## Testing
Tests for *each* Use Case must fulfil the **Done Criteria** as defined below:
* **Issue** opened on GitHub for testing a use case assigned to an owner, labelled as **"testing"**, and associated with the respective **"Milestone"**
* Code changes for testing a use case made on **feature branch** tied to an **owner** (i.e. "unityID/branchName")
* Code changes are accompanied by proper **Javadoc** comments
* **Commit message** uses **keyword** "Close/Closes/Closed/Fixes/Fixed" follow by the issue # associated with testing the use case (e.g. "Closes #10: Completes backend implementation for Use Case 8") 
* Code changes PRed into main branch by a team member other than the creator of the PR
* For **backend** tests, ensure passing **unit tests** with 70% statement coverage
* For **backend** tests, ensure passing **backend system tests** documented in a wiki page called "Backend System Tests" listing the test name/id, description, the used HTTP request with endpoint URL, and both expected and actual results 
* For **frontend** tests, ensure passing **acceptance tests** (link system test plan) documented in a wiki page called "Frontend System Test" listing the test name/id, description, preconditions, steps to replicate test, and both expected and actual results.

## Deliverables to Management
Deliverables for *each* Use Case must fulfil the **Done Criteria** as defined below:
* **Backend**: working demos of the backend through API calls shown in Postman
* **Frontend**: working demos of the frontend through the user interface shown in the browser


# Development Plan

You will deliver completed requirements across several iterations.

[Task Breakdown](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/wiki/Tasks)

[Kanban Board](https://github.ncsu.edu/orgs/engr-csc326-spring2025/projects/20/views/1)

## Iteration 0: *3/6/25 → 3/19/25*
Team Project Setup
* Team Ground Rules
* Project Management Plan
* Requirements and Use Cases
* System Test Plan
* CoffeeMaker Inspection
* GitHub Setup

## Iteration 1
The completion of iteration 1 will deliver an updated design, a system test plan, and developed enhancements for the use cases listed below.
### Subteam 1 - Customer Role Functionalities
**Customer Enhancement**
* Use Case 14: Login
* Use Case 15: Logout

### Subteam 2 - Staff Role Functionalities
**Staff Enhancement**
* Use Case 16: Add Item
* Use Case 17: Edit Item
* Use Case 18: Delete Item

### Subteam 3 - Administrator privileges Functionalities
**Administrator Enhancements**
* Use Case 8: Add Staff User
* Use Case 9: Edit User
* Use Case 10: Delete User

## Iteration 1A: *3/20/25 → 3/26/25*
Create Design and System Test Plan for designated enhancements

### Subteam Tasks
Each Subteam will create **Feature-based Role Designs**, documented for:
* **Static designs elements**
    * <ins>Backend</ins>: *class diagram* for the modified system's backend classes, their state, and behaviors, and the relationships between classes (inheritance and composition)
    * <ins>Frontend</ins>: *wireframes* for the modified system's static user interface for new/updated use cases with planned changes to UI elements
* **Dynamic design elements**
    * <ins>Backend</ins>: *sequence diagrams* for the modified system's backend flow of control for use cases starting from the REST API
    * <ins>Frontend</ins>: *connecting wireframes* into flow/navigation map for UI state transitions
* **REST API (Team)**
    * Determine *endpoints* that need to be *added, edited, or deleted* for new/updated use cases

**Design Decisions**: Explain changes to design in order to achieve new functionalities at all layers of the system 
* What's reused? What's kept the same? What's new?
* Why changes? Why no changes?  
* What are limitations and constraints of the design?

For Reference: [Sample Design Documents](https://pages.github.ncsu.edu/engr-csc326-staff/326-course-page/team-project/files/SampleDesign.pdf)

### Peer Review
* Inspect *requirements* and *system test plan* of other subteam
    * List issues found and/or what worked well
* Subteams will respond to inspection report feedback

For Reference: [Sample Inspection](https://pages.github.ncsu.edu/engr-csc326-staff/326-course-page/team-project/files/SampleInspection.pdf)

### Optional (Recommended)
* Implementation and unit testing for Subteam Uses Cases

## Iteration 1B: *3/27/25 → 4/2/25*
Implement, unit test, and automate system tests for designated enhancements to meet requirements and design

### Subteam Tasks
Each Subteam will develop **Feature-based Role Designs** for:
* WolfCafe System **Backend**
    * Implement/modify the backend to support enhancements based on the updated class diagrams and sequence diagrams for each use case.
    * Unit test implemented enhancements
    * Automate system tests
* WolfCafe System **Frontend**
    * Implement/modify the frontend to support enhancements based on the updated wireframe flow maps for each use case.

**Implementation Decisions**: Discuss changes made to requirements, design, system tests, and/or issues during implemention, or reflect on how implementation went without changes


### Peer Review
* Inspect *design* of other subteam
    * List issues found and/or what worked well
* Subteams will respond to inspection report feedback

For Reference: [Sample Inspection](https://pages.github.ncsu.edu/engr-csc326-staff/326-course-page/team-project/files/SampleInspection.pdf)

## Iteration 2
The completion of iteration 2 will deliver an updated design, a system test plan, and developed enhancements for the use cases listed below.
### Subteam 1 - Customer Role Functionalities
**Customer Enhancement**
* Use Case 6: Request Order
* Use Case 19: Pickup Order

### Subteam 2 - Staff Role Functionalities
**Staff Enhancement**
* Use Case 11: Fulfill Order

### Subteam 3 - Administrator privileges Functionalities
**Administrator Enhancement**
* Use Case 12: Edit Tax Rate

## Iteration 2A: *4/3/25 → 4/9/25*
Create Design and System Test Plan for designated enhancements

### Subteam Tasks
Each Subteam will create **Feature-based Role Designs**, documented for:
* **Static designs elements**
    * <ins>Backend</ins>: *class diagram* for the modified system's backend classes, their state, and behaviors, and the relationships between classes (inheritance and composition)
    * <ins>Frontend</ins>: *wireframes* for the modified system's static user interface for new/updated use cases with planned changes to UI elements
* **Dynamic design elements**
    * <ins>Backend</ins>: *sequence diagrams* for the modified system's backend flow of control for use cases starting from the REST API
    * <ins>Frontend</ins>: *connecting wireframes* into flow/navigation map for UI state transitions
* **REST API (Team)**
    * Determine *endpoints* that need to be *added, edited, or deleted* for new/updated use cases

**Design Decisions**: Explain changes to design in order to achieve new functionalities at all layers of the system 
* What's reused? What's kept the same? What's new?
* Why changes? Why no changes?  
* What are limitations and constraints of the design?

For Reference: [Sample Design Documents](https://pages.github.ncsu.edu/engr-csc326-staff/326-course-page/team-project/files/SampleDesign.pdf)

### Peer Review
* Inspect *code* and *automated tests* of other subteams
    * List issues found and/or what worked well
* Subteams will respond to inspection report feedback

For Reference: [Sample Inspection](https://pages.github.ncsu.edu/engr-csc326-staff/326-course-page/team-project/files/SampleInspection.pdf)

### Optional (Recommended)
* Implementation and unit testing for Subteam Uses Cases

## Iteration 2B: *4/10/25 → 4/16/25*
Implement, unit test, and automate system tests for designated enhancements to meet requirements and design

### Subteam Tasks
Each Subteam will develop **Feature-based Role Designs** for:
* WolfCafe System **Backend**
    * Implement/modify the backend to support enhancements based on the updated class diagrams and sequence diagrams for each use case.
    * Unit test implemented enhancements
    * Automate system tests
* WolfCafe System **Frontend**
    * Implement/modify the frontend to support enhancements based on the updated wireframe flow maps for each use case.

**Implementation Decisions**: Discuss changes made to requirements, design, system tests, and/or issues during implemention, or reflect on how implementation went without changes

### Peer Review
* Inspect *design* of other subteam
    * List issues found and/or what worked well
* Subteams will respond to inspection report feedback

For Reference: [Sample Inspection](https://pages.github.ncsu.edu/engr-csc326-staff/326-course-page/team-project/files/SampleInspection.pdf)

## Final Project Delivery: *4/17/25 → 4/19/25*
**Team Demo**: *4/17/25 (during lab)*
Team Tasks
* Create Presentation including: (10-15 min)
    * Introduction of team and project
    * Description of team process
    * Contributions of each team member
    * Demo of team's updated functionalites from main branch
* Deliver Product including: (merged to main)
    * Required enhancements and associated tests
    * Bonus elements
    * Technical documents

**Reflection** due (Pending release of updated deadline)

**Team Member Peer Evaluation 1 & 2** due *4/21/25 (11:45 pm)*