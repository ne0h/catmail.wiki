# Roadmap

1. Implementation of basic server & Client
As a first milestone, a simple single-server system will be implemented.
  * Server
    * User Management (create, delete, update)
    * simple unencrypted contact list: contacts are added without asking for permission
    * Encrypted messaging
    * Multi-client client support
    * Multi-chat support
    * Polling only
  * Client

2. Server to Server
  * Store additional fields in contact list encrypted on server
  * Add s2s communication
  * Stuff like online status and client device identification
  * Password-protected multi chats
  * Extend getMessages to return specific version interval
  * New query to check if something was updated to reduce traffic on mobile clients
3. [ to be continued... (from whishlist)]