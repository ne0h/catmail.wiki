## Goal

Nobody knows which users communicate with each other, except the users themselves.

## Prerequisites

* The server works correctly.
* Servers do never store information about these queries in any way.

## Basic structure
Every user has an individual mailbox for incoming messages. This mailbox is not connected directly to the user so the server has no mapping mailbox->user. Each mailbox has a large (pseudo)random Id that can be used to receive the content of the mailbox.

## Live cycle

### User creation
During the user creation process newly created users create there mailbox on the server with a large Id. The server only stores a binary value that indicates that this user has a mailbox (to make sure users cannot create multiple mailboxes).

## Pairing with other users
Every user has a list with asymmetrically encrypted contact-requests. If a user wants to add another user to his contactlist he uses the public key of the corresponding user and sends his encrypted username and his own mailboxId to his list of contact-requests. This makes sure that the server gets now knowledge about the contact-requests. When the correspong user accepts the requests, he sends an initial message back to the mailbox.