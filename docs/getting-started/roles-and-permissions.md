---
title: Roles and permissions
sidebar_position: 4
---

This page explains each role in Fluent and what each role can see and do. Read it if you want to know why you can or cannot see a button or page.

## Two kinds of roles

- **Organization roles** apply to a whole organization: Org Owner and Org Manager. These people can see every project in the organization.
- **Project roles** apply to one project at a time: Project Manager, Translator, and Observer. A person can have different roles on different projects.

Every person in an organization is also an **Org Member**. This is the starting membership. If an Org Member has no other role, they have no work to do yet.

SuperAdmin is a special role for Fluent administrators. SuperAdmin works across all organizations.

## What each role can do

| Role | Level | Main job | Menu items shown |
| --- | --- | --- | --- |
| SuperAdmin | All organizations | Manages organizations and their users | Dashboard, Users, Organizations |
| Org Owner | Organization | Manages the organization, its people, and its projects | Dashboard, Projects, Users |
| Org Manager | Organization | Manages people and projects in the organization | Dashboard, Projects, Users |
| Project Manager | One project | Manages that project and its team | Dashboard, Projects |
| Translator | One project | Translates and checks chapters assigned to them | Dashboard, Projects |
| Observer | One project | Follows progress; does not change anything | Dashboard, Projects |
| Org Member | Organization | Belongs to the organization; no project work yet | Dashboard |

## Details by role

### SuperAdmin

- Opens on the Organizations page after signing in.
- Can see the list of organizations and manage them.
- Does not see the **Projects** menu item.
- Can use the manager controls on any project.

### Org Owner and Org Manager

- Can see all projects in the organization, and [create a project](../projects/create-project.md).
- Can see the **Users** page to [manage users](../organizations/managing-users.md) and send [invitations](../organizations/invitations.md).
- Have the manager controls on every project: [milestones](../projects/milestones.md), [project users](../projects/project-users.md), [assigning chapters](../projects/assign-chapters.md), and [exporting](../projects/export-project.md).
- On the Users page, you can set a person's organization role to Org Manager or Org Member.

:::note
In the app, Org Owner and Org Manager see the same menu items and controls.
:::

### Project Manager

- Sees the **Projects** page with the projects they manage.
- Can create a project. The creator of a project becomes its Project Manager.
- On their own project, can add milestones, add users, and [assign chapters](../projects/assign-chapters.md).
- Is the role that can [manage the workflow](../projects/manage-workflow.md) stages of a project.
- Does not see the **Users** page.

### Translator

- Sees the **Projects** page and a translator home page with their assigned chapters. See [Home page](../translating/home-page.md).
- Opens a chapter to write a draft or complete a check. See [Drafting page](../translating/drafting-page.md).
- Cannot create projects or manage other people.

### Observer

- Sees an Observer Dashboard that lists the projects they were added to.
- Can open a project to see its progress.
- Cannot change projects or translate.

### Org Member

- Sees a message that says they have not been assigned to any projects yet. They should contact their project manager.

## Switching between roles

If you have more than one role, or belong to more than one organization, you can choose which one you are using. See [Finding your way](finding-your-way.md). The menu items and pages change to match the role you pick.

:::tip
If a menu item or button is missing, you probably have a different role than you expect. Ask your Org Manager or Project Manager to check your role.
:::
