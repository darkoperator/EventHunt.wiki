To do list of functions to create.


**Name:**

Get-EvtSuccessfulLogon

**Synopsis:**

Retrieve from a local or remote host Logon Events.

**Parameters:**

LogonID

    * Mandatory: false
    * Type: String

ComputerName

    * Mandatory: false
    * Type: String

Credential

    * Mandatory: false
    * Type: PSCredential

EventType:

    * Mandatory: true
    * Type: String
    * Validation Set:

        - UserInitiated
        - Successful

LogonType:

    * Mandatory: true
    * Type: String
    * Validation Set:

        - Interactive
        - Network
        - Batch
        - Service
        - Unlock
        - ClearText
        - RDP
        - Cached


