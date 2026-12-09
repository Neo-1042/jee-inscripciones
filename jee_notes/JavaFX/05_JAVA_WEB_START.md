# Java Web Start and JNLP

JWS = Java Web Start is a client-side launcher framework designed specifically for this scenario: deploying and running standalone Java desktop applications (including JavaFX) over HTTP/HTTPS outside the web browser.

JWS operates using **JNLP** = **Java Network Launch Protocol** files. In a WAS + IHS setup, the launch and update cycle works in 5 steps:

1. **Server Hosting**: WAS ND (inside a web module of an EAR) or the IHS hosts a `*.jnlp` descriptor alongside **cryptographically signed client** `*.jar` files.

2. **Triggering the Launch**: The user clicks a desktop shortcut or an intranet link; the OS passes the `*.jnlp` file to the local Web Start Launcher (`javaws`).

3. **Download & Signature Verification**: The launcher downloads the listed JARs over HTTP/HTTPS, verifies their code-signing certificates against the desktop's truststore and stores them in a local cache.

4. **Local Window Execution**: Web Start spawns a local JVM process that opens the native JavaFX desktop window and establishes sessions with `EARAppA` and `EARAppB`.

5. **Zero-Touch Auto-Updates**: When the team desploys an updated `EARAppA.ear` on WAS ND, the next time a user opens the desktop shortcut, Web Start compares server timestamps/versions against its local cache and downloads only the modified JARs before launching.