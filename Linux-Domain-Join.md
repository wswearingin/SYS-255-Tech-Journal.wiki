### Overview
Realmd is a tool that allows for the easy configuration of identity domains in RHEL.

### Configuration
1. Install realmd and dependencies
    > yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
2. Join domain
    > realm join --user=domainadmin domain.tld
