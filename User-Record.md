## From issue 120

We may need a switch that can turn on edit-logging for a user. This came up in a consideration of an artist manager who is working on records of an artist who is also a registered system user (and so, an editor of their own records).

A limit-check system must control how many Artist records a given user can create or link. See the discussion in issuer 120's **Problem 1: Associating Manager to Managed Artists** section

In addition to `SystemState::aritstId()` which responds returns a registered artist/user's id, and a artist manager's chosen set of managed artist's IDs, well also need a method that always returns the full set of managed artist's IDs. The reasons are described in issue 120's **Insuring access to managed artists** section.