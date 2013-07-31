XINU can be easily understood as consisting of conceptual "components," or subsystems. Most components have their own initialization function that sets up global data structures necessary to function properly. The subsystems currently within XINU include:

-   Loader
-   System
    -   Process management
    -   Semaphores
    -   <Memory> allocation
    -   Interrupt subsystem

-   Devices
    -   [UART driver](UART driver "wikilink")
    -   [TTY driver](TTY driver "wikilink")
    -   [Flash driver](Flash driver "wikilink")
    -   [Backplane driver](Backplane driver "wikilink")

-   <Shell> (xsh)
-   Mailbox
-   Testsuite
-   Libraries
    -   [ Standard C library](Standard_library "wikilink")
    -   Pthread (minimal)


