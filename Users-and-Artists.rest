There are three linked tables involved in determining:
- Which **members** are classified as **artists**
- Which **user** can manage which **artists**

Before we look at the details of defining who is an artist in the system, we need to look at the required structure of a registered user since these are the only people that can manage artist data.

![Required user/member record structure](http://g.origamistructures.com/w_img/RequiredUseMember.png)

**Role of the User record**
***
The **user** record carries sensitive information specific to a registered users subscription to the service. It contains just enough contact information to allow the system operators to identify and contact the user. Under no circumstances should this data be accessible to anyone except the user herself and the system administrator. The `user_id to id` link will be present in every record of every kind that was created by the use. It establishes ownership for all system data.

**Role of the Member record that hasOne User**
***
Though system subscribers may create any number of **member** records, the **member** record linkage illustrated is unique. The **user** record carries a `member_id` column. This must be populated to link to the one **member** that carries all the user address and contact data they wish to record. The `member_id to id` link establishes this connection.

_**Policy needed:** Do we want to allow system managers access to this personal user data?_

![Self Managing Aritst](http://g.origamistructures.com/w_img/SelfManagingAritst.png)

## From issue 120

We may need a switch that can turn on edit-logging for a user. This came up in a consideration of an artist manager who is working on records of an artist who is also a registered system user (and so, an editor of their own records).

A limit-check system must control how many Artist records a given user can create or link. See the discussion in issuer 120's **Problem 1: Associating Manager to Managed Artists** section

In addition to `SystemState::aritstId()` which responds returns a registered artist/user's id, and a artist manager's chosen set of managed artist's IDs, well also need a method that always returns the full set of managed artist's IDs. The reasons are described in issue 120's **Insuring access to managed artists** section.

