## Prerequisites

* The server works correctly.

## Basic structure
Every user has an individual mailbox for incoming messages. This mailbox is not connected directly to the user so the server has no mapping mailbox->user. Each mailbox has a large (pseudo)random Id that can be used to receive the content of the mailbox.
