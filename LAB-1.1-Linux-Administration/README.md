# LAB 1.1: Linux Administration

**Status:** ⏳ In Progress (60%)  
**Started:** January 2026  
**Estimated Completion:** January 2026  
**Time Invested:** 6 hours (estimated 10 hours total)

---

## Overview

Comprehensive Linux administration lab covering user management, service management, and SSH security. This lab builds directly on LAB 0.5 terminal skills and prepares for data center technician responsibilities.

---

## Lab Phases

### Phase 1: User Management ✅ **Complete**

**Status:** ✅ Complete  
**Time:** 2 hours

**Topics Covered:**
- User account creation and deletion
- Group management
- File permissions (chmod, chown)
- Sudo configuration
- Password policies
- User environment configuration

**Skills Demonstrated:**
- `useradd`, `usermod`, `userdel`
- `groupadd`, `groupmod`, `groupdel`
- `chmod`, `chown`, `chgrp`
- `/etc/passwd`, `/etc/group`, `/etc/shadow` understanding
- Sudoers file configuration

**Deliverables:**
- Multiple user accounts created
- Groups configured with proper permissions
- Sudo access granted appropriately
- Documentation complete

---

### Phase 2: Service Management ⏳ **In Progress**

**Status:** ⏳ In Progress (40%)  
**Time:** 2 hours (estimated 4 hours total)

**Topics Covered:**
- Systemd service management
- Service status checking
- Service enable/disable
- Service restart/reload
- Log analysis with journalctl
- Service dependencies

**Skills Demonstrated:**
- `systemctl start/stop/restart/reload`
- `systemctl enable/disable`
- `systemctl status`
- `journalctl` for log viewing
- Service unit file understanding

**Current Progress:**
- Systemd basics mastered
- Service status monitoring working
- Log analysis in progress
- Service configuration upcoming

---

### Phase 3: SSH Security ⏳ **Not Started**

**Status:** ⏳ Not Started  
**Estimated Time:** 2 hours

**Planned Topics:**
- SSH server configuration
- Key-based authentication
- SSH security hardening
- Remote access management
- Port configuration
- Firewall integration

**Planned Skills:**
- `/etc/ssh/sshd_config` configuration
- SSH key pair generation
- Public key authentication
- Disable password authentication
- Change default port
- Fail2ban integration

---

## Time Breakdown

| Phase | Status | Time Invested | Estimated Total |
|-------|--------|---------------|-----------------|
| Phase 1: User Management | ✅ Complete | 2 hours | 2 hours |
| Phase 2: Service Management | ⏳ In Progress | 2 hours | 4 hours |
| Phase 3: SSH Security | ⏳ Not Started | 0 hours | 2 hours |
| Documentation | ⏳ Ongoing | 2 hours | 2 hours |
| **Total** | **60% Complete** | **6 hours** | **10 hours** |

---

## Skills Demonstrated

### Completed Skills ✅
- Linux user administration
- Group management
- File permissions
- Sudo configuration
- Systemd basics
- Service status monitoring

### In Progress ⏳
- Log analysis (journalctl)
- Service configuration
- Service dependencies

### Upcoming 🎯
- SSH server configuration
- Key-based authentication
- Security hardening

---

## Lab Environment

- **VM:** Ubuntu 22.04 LTS (VirtualBox)
- **Resources:** 2GB RAM, 1 CPU, 20GB disk
- **Network:** Bridged adapter
- **Access:** Local console + SSH (after Phase 3)

---

## Deliverables

### Phase 1 Deliverables ✅
- [x] User accounts created and configured
- [x] Groups configured with proper permissions
- [x] Sudo access configured
- [x] Documentation complete

### Phase 2 Deliverables ⏳
- [x] Systemd service management working
- [x] Service status monitoring
- [ ] Service configuration complete
- [ ] Log analysis proficiency
- [ ] Documentation complete

### Phase 3 Deliverables ⏳
- [ ] SSH server configured
- [ ] Key-based authentication working
- [ ] Security hardening applied
- [ ] Documentation complete

---

## Challenges & Solutions

### Challenge 1: Understanding File Permissions
**Issue:** Confused by octal vs symbolic notation  
**Solution:** Practiced with both, understood when to use each  
**Learning:** Octal (755) for scripts, symbolic (u+x) for quick changes

### Challenge 2: Systemd Service Dependencies
**Issue:** Service failed to start due to dependency  
**Solution:** Used `systemctl list-dependencies` to trace  
**Learning:** Services have complex dependency trees

---

## Next Steps

1. **Complete Phase 2** (2 hours remaining)
   - Finish service configuration
   - Master log analysis
   - Complete documentation

2. **Start Phase 3** (2 hours)
   - Configure SSH server
   - Implement key-based auth
   - Apply security hardening

3. **Final Documentation**
   - Complete all phase READMEs
   - Capture screenshots
   - Update main README

---

## Career Relevance

**Data Center Technician Role Requirements:**
- ✅ Linux/Unix administration (this lab)
- ✅ User management (Phase 1)
- ✅ Service management (Phase 2)
- ✅ Remote access (Phase 3)
- ✅ Security best practices (Phase 3)

**Direct Application:**
- Managing user access to systems
- Monitoring and managing services
- Secure remote access configuration
- Troubleshooting service issues

---

## Completion Target

**Target Completion Date:** January 15, 2026  
**Remaining Time:** 4 hours  
**Confidence Level:** High

---

**Status:** ⏳ 60% Complete - Phase 2 In Progress

