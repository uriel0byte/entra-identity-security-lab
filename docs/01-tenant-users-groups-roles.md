# Phase 1: Tenant, Users, Groups and Roles

**Status:** Not started

## What I did

(Short summary, written after the phase.)

## Why it matters

(One or two plain sentences.)

## Steps

(Numbered, short. Each step links to its screenshot in `evidence/screenshots/`.)

## Learning notes

(Complex concepts explained in my own words, after I've done the phase.)

**Tenant and subscription.** An instance of identity directory (Entra ID) for managing identity and access. It holds the users, groups and roles, and decides who can sign in and what they can do. A subscription is where Azure resources live and where their cost is billed, and it trusts one tenant for its identities. In this lab the tenant holds the people, and the subscription will hold the Sentinel workspace that costs money if I leave it running.

**Roles and least privilege.** A role is a bundle of permissions. Assigning it to a user gives them that access. Least privilege means each person gets only the roles their job needs, so a mistake or a stolen account can't do much damage. Just enough access limits the permissions, and just-in-time access limits how long a privileged role stays active. Just-in-time activation needs Privileged Identity Management, which is a P2 feature, so every assignment in this lab is permanent.

**Groups.** Groups let me manage many users at once instead of one by one, which matters as an organization grows. The free tier is limited. Assigning roles to a group needs a role-assignable group, which requires P1 or P2. Dynamic membership groups need P1, and group-based licensing needs a paid or trial P1 or above. Here, groups organize users and scope policies, and roles go directly to users.

**The owner account.** Whoever creates the tenant becomes Global Administrator, the highest-privilege role. Highly privileged accounts are frequent targets of attackers, so I use this one only for administration. That limits its exposure, keeps admin actions easy to find in the logs, and avoids accidental changes. A bad policy could lock everyone out of the tenant, which is why I build an emergency access account.

## Mistakes and fixes

(What went wrong, how I found it, how I fixed it.)

## Evidence

(Screenshots and saved query results.)
