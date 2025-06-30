AobaForms: Project Definitions
This document provides refined definitions for key components within the AobaForms platform, specifically focusing on the structure and relationships within Project 2 (AobaForms Form Instances).

1. Refined Definitions for Project 2: AobaForms Form Instances
To provide clarity and consistency, we'll use the following terms and definitions within the context of an AobaForms instance:

Collection (or Form Collection):

Definition: A logical container within an AobaForms instance used to organize a set of related forms and their collected data. A user can create and manage one or multiple Collections within their instance.

Relationship: One AobaForms instance can contain multiple Collections.

Form:

Definition: A structured template designed by users to collect specific data. Each Form belongs to exactly one Collection.

Relationship: One Collection can contain multiple Forms.

Collection Database / Data Storage:

Definition: All data collected by Forms within a single Collection (or indeed, within a single AobaForms instance) will be stored within a shared underlying database. This database is logically partitioned to ensure data isolation between different Collections and instances. For dedicated instances, this might translate to a physically separate database, but the principle of shared storage within that instance/collection remains.

Clarification: This means that while data is logically separated, it resides within a common database infrastructure for that instance, optimizing resource utilization.

Form Workflow:

Definition: A predefined sequence of steps, rules, and actions associated with a specific Form. Each Form can be linked to a single, distinct workflow that dictates how its data is processed, routed, and acted upon after submission.

Relationship: Each Form has one associated Form Workflow.

Collection Users & Permissions:

Definition: Users invited to an AobaForms instance (managed by Project 1) can be granted specific permissions that apply across all Forms within a particular Collection. These permissions determine their ability to create, edit, manage, and delete Forms, as well as add, edit, view, and delete data, and configure dashboards within that specific Collection.

Relationship: Users and their rights are shared at the Collection level within an instance, allowing for collaborative work on all Forms inside that Collection.