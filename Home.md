# Welcome to the WAM wiki

## What is WAM?

WAM started life as a Workload Allocation Modeller, although it is now developing to have other features intended to provide support for Academic Schools and Departments. WAM is Free and Open Source, and is designed to be flexible to the needs of many Higher Education Providers.

## The Problem

Ensuring a fair and transparent allocation of work to Academic Teams can be hard work, and is often managed in spreadsheets which eventually get distributed, or on paper or similar media. WAM is designed to help with this task, and let you design and implement a Model for your staff workload. The results are easy for all team members to see and to understand, and are intended to make it easy for all the important contributions of team members to be recognised to produce a fair and equitable environment.

## Key Aims and Features

WAM offers features in a few key areas.

### Contribution / Workload Features

WAM is designed to help staff understand their, and other team member's contribution to the work of the Department or School.

* Show workloads across peer groups to those members;
* Part time staff can be compared easily with Full Time staff as their contributions are upscaled;
* Reduce workload for Academic Management in allocating teaching;
* Help to give staff an understanding of the year ahead and their contribution to the team;
* Show how hours are allocated against different activities;
* Enables staff to see how their time is spent, and help their development and focus on student centred activities;
* Addresses common Student Survey concerns about assessment and feedback by causing staff to consider those hours spend explicitly.

### Task Management

WAM can help staff be aware of Task priorities, manage their time, and self certify completion. Busy Academic teams often have many diverse tasks and goals and demands on their time. It can be hard to even remember which tasks need to happen, when, and when we did them.

* Tasks can be set with deadlines to help team members plan their time;
* Weekly emails help staff plan ahead for the week;
* Optional daily emails provide reminders for urgent tasks;
* Staff can self certify completion, so that they will receive no more reminders for that task.
* Staff members can see when they completed past tasks and help them prepare for promotion or other advancement.

### Assessment Handling

* Allows Exams, Coursework, Solutions and other assessment items to be securely uploaded.
* Provides download access only to necessary stakeholders.
* Allows workflow for Moderation by other team members, and External Examination to Quality Assure materials.
* Notifies key stakeholders when they can take another step within the workflow.

## Basics

The process of download and installing WAM will be discussed elsewhere. Supposing you have it installed, with a Superuser account, you now need to configure it. Much of the detailed configuration is tucked away in the _Admin Interface_ at the bottom.

### Work Packages

You will need to create a WorkPackage. This allows you to segment activity both to collections of people, and to time periods. Mostly a package will be used to define the work of an individual department for an individual academic year. More detailed help on Work Packages can be found [here](https://github.com/profcturner/WAM/wiki/Work-Packages).

### Staff Groups and Members

You will then want to define one or more staff groups. This could be, for instance "Engineering Academic Staff" or "Computing Technical Staff" or really, whatever you need. Try to use Groups that are aligned with Work Packages. For instances, Work Packages could be "Engineering 2017/2018" or "Computing 2016/2017". The same groups of staff may be used across packages, but it is suggested you do this only chronologically.

You can also add staff members to your Work Package. WAM supports most external authentication that would be typically used in Universities to work with your institutions single sign on.

### Programmes and Modules

You will then want to add your Courses / Programmes, and the Modules. It's likely you will use Programmes and Modules in subsequent years, but with tweaks. Don't worry, you can "clone" one year's Work Package to the next and then modify, add and delete as necessary. More detailed help on Programmes and Modules can be found [here](https://github.com/profcturner/WAM/wiki/Programmes-and-Modules).

### External Examiners

You might then wish to add External Examiners. If you are using remote authentication (single sign-on), you will need to have your External Examiners added to that system too.

## Next steps

Once you have configured the basics of your system, you will want to begin to get it to work for you. You might want to explore next:

* [Working with Staff Workloads](https://github.com/profcturner/WAM/wiki/Staff-Workload)
* [Setting and Managing Task Reminders](https://github.com/profcturner/WAM/wiki/Task-Reminders)
* [Working with Assessments](https://github.com/profcturner/WAM/wiki/Handling-Assessments-and-Sign-offs)