# CRM Development

CRM was a fork of vtiger CRM. It is an HMVC (Hierarchical Model View Controller)  app.  It is modularization so it has several standard modules such as Contacts, Products, Invoices and Vendors. This App can be expanded and customized to match any business requirements by adding  modules (Custom Modules), workflows and several other functionalities

## Modules

Modules are grouped "Entities" in this App. Example Student is an entity in a Student Management System (consider ER Diagram concepts).  modules are classified as

 * Entity module - Just to store entity information such as Contacts, Student etc..
 * Extension module - Just to add a functionality to the app. Eg, Email, SMS, Print,  Generate PDF etc

## Creating custom module

To add new modules with a specific business requirements, follow steps in below video.  In this video a sample module named "test" and rename it to "Branches". The idea here is to create a module under "Organization" module as branches.

[How to create a basic module](https://drive.google.com/file/d/1kPZgr2-8RYTls0Jug9AmKYejZKBokO4w/view?usp=sharing)

### Adding fields to module
Any number of fields can be created under each module

[How to add a custom field](https://drive.google.com/file/d/1hoAOF8rXYhHw_WeftzqwqL4jF_YIulsq/view?usp=sharing)

[How to add a custom picklist field](https://drive.google.com/file/d/1Rss3dS017HD_0N-Nbu7lLwi5_MKWLI7A/view?usp=sharing)

### Set Related module (Related Tab) to a module
[How to add a Related Modules](https://drive.google.com/file/d/1CBvD-f4bWTIUvCWUrhg5AnCrrOfpb9ze/view?usp=sharing)

## Workflows
Create workflows :  Settings > Automation > Workflows,  Choose module, then click "Add Workflow" button
### Update fields
[How to add a workflow - Update field](https://drive.google.com/file/d/13R3TJDuqfn4kKl0-bpwXt7x7RW4QJHiM/view?usp=sharing)

### Send email
[How to add a Workflow - Send email](https://drive.google.com/file/d/11VUR5o1IauQcrV47S6I-k3EZtP25WeJw/view?usp=sharing)

### Create Entity
// update content
### Custom function
Use below script to register a custom function
https://github.com/radus28/vt.training/tree/master/register-customfunctions
