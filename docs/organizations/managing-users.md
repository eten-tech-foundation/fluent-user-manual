---
title: Managing users
sidebar_position: 2
---

This page shows Org Managers how to see the people in their organization, add new people, change a person's role, and remove someone.

## Who can open the Users page

The **Users** page is in the main menu for people whose current role is Org Manager, Org Owner, or SuperAdmin. Other roles do not see it.

The page always shows the people of the organization you are working in. If you belong to more than one organization, switch first. See [Organizations](./organizations.md).

## Read the user list

Open the main menu and select **Users**. The list is sorted by name. Each row shows:

- **Name**: the person's display name
- **Role**: their role in this organization. A person with no manager role shows as **Org Member**.
- **Email**
- **Status**: **invited** or **verified**

Status meanings:

- **invited**: Fluent sent the invitation, but the person has not set up their account yet.
- **verified**: the person has an account and can sign in.

Select a row to edit that person.

## Add a user

1. On the **Users** page, select **Add User**.
2. Type the person's **Email**.
3. Type a **Display Name**. All Fluent users can see this name.
4. If you want, type a **First Name** and **Last Name**.
5. Choose a **Role**.
6. Select **Add User**.

Fluent sends the person an invitation by email. See [Invitations](./invitations.md) for what happens next.

The email, display name, and role are required. If the email belongs to someone already in your organization, Fluent says **This person is already in your organization.** and you cannot add them again.

:::note
Project roles (Project Manager, Translator, Observer) are not chosen here. You give those on each project. See [Project users](../projects/project-users.md).
:::

## Edit a user

1. On the **Users** page, select the person's row.
2. Change the **Display Name**, **First Name**, **Last Name**, or **Role**.
3. Select **Save User**.

Fluent shows that the user was updated. You cannot change the email address.

## Roles on the Users page

The **Role** list has two choices:

- **Org Manager**: can manage people and projects in the organization.
- **Org Member**: belongs to the organization but has no manager rights. Choosing this for a manager takes away their manager role. It does not remove them from the organization or from their projects.

Rules:

- You cannot change your own role. Your **Role** box is greyed out.
- A new person's role cannot be left empty.
- Only **Org Manager** and **Org Member** appear in the list. The Org Owner and SuperAdmin roles are not set from this page.

## Remove a user from the organization

1. On the **Users** page, find the person's row.
2. Select the trash can icon (**Remove user from organization**).
3. Read the question that appears: **Remove (name) from this organization?**
4. Select **Remove**, or select **Cancel** to keep them.

Fluent confirms that the person was removed from the organization.

:::warning
If the person has chapters assigned in this organization, the window warns **Their chapter assignments will be removed.** Reassign their work first if you want to keep it moving. See [Assign chapters](../projects/assign-chapters.md).
:::

- You cannot remove yourself. There is no trash can icon on your own row.
- If Fluent cannot check the person's chapters, it shows **Could not load chapter assignments.** with a **Retry** link. The **Remove** button stays off until the check works.
