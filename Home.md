# Pyzano Wiki
![pyzano](http://cliparts.co/cliparts/riL/xGR/riLxGR6eT.svg)
  
Welcome to the PyzanoFSIC wiki. This will describe the project goals, setup, and various possible use cases. This software is a cross-platform File System Integrity Checker. It is mostly used to monitor the changes made to a system through Malware infection. It can also be used as a supplement to System Triage.  

# History
The inspiration for Pyzano came from a desire to have a versatile, cross-platform, remotely stored, way to track certain behaviors of malicious software. The first proof-of-concept code written was a simple script to take the hash value of every file. From there, changed files could be identified between runs. From that point the concept of a fingerprint database was developed. Then, the core code for the pyzano_multi_filescan.py was updated and integrated from Michael Ligh's 2010 project. The email and cleanup features rounded out the final form for the GtHub release.  

# Current Development
Currently development is focused on making the project more stable across different platforms. The next plan major feature release is planned to include registry monitoring, System Triage through PyzanoTriager (an extension of RapidTriage)  

# Notable Uses 
