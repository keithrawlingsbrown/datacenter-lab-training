# Phase 1: User Management

**Status:** ✅ Complete  
**Completion Date:** January 2026  
**Time Invested:** 2 hours

---

## Objectives

1. Create and manage user accounts
2. Configure groups and group membership
3. Understand and manage file permissions
4. Configure sudo access appropriately
5. Understand Linux user authentication

---

## What I Learned

### User Account Management
- User creation with `useradd`
- User modification with `usermod`
- User deletion with `userdel`
- Password management
- User environment configuration

### Group Administration
- Group creation and management
- Adding users to groups
- Primary vs secondary groups
- Group permissions

### File Permissions
- Understanding rwx (read, write, execute)
- Octal notation (755, 644, etc.)
- Symbolic notation (u+x, g-w, etc.)
- `chmod`, `chown`, `chgrp` commands
- Special permissions (setuid, setgid, sticky bit)

### Sudo Configuration
- Sudoers file structure
- Granting sudo access
- Restricting sudo commands
- Password vs NOPASSWD
- Security best practices

---

## Skills Demonstrated

✅ **User Account Operations**
```bash
# Create user
sudo useradd -m -s /bin/bash username

# Modify user
sudo usermod -aG groupname username

# Delete user
sudo userdel -r username
```

✅ **Group Management**
```bash
# Create group
sudo groupadd groupname

# Add user to group
sudo usermod -aG groupname username

# View group membership
groups username
```

✅ **File Permissions**
```bash
# Change permissions (octal)
chmod 755 script.sh

# Change permissions (symbolic)
chmod u+x script.sh

# Change ownership
sudo chown user:group file.txt
```

✅ **Sudo Configuration**
```bash
# Edit sudoers file
sudo visudo

# Test sudo access
sudo whoami
```

---

## Lab Exercises Completed

1. **User Creation**
   - Created 5 test user accounts
   - Configured home directories
   - Set default shells
   - Assigned to appropriate groups

2. **Group Management**
   - Created development, operations, and admin groups
   - Assigned users to multiple groups
   - Verified group membership

3. **Permission Management**
   - Created shared directory with proper permissions
   - Configured group write access
   - Tested permission enforcement
   - Used both octal and symbolic notation

4. **Sudo Configuration**
   - Granted sudo access to admin group
   - Restricted specific commands for operations group
   - Tested sudo functionality
   - Documented security considerations

---

## Key Files & Directories

- `/etc/passwd` - User account information
- `/etc/group` - Group information
- `/etc/shadow` - Encrypted passwords
- `/etc/sudoers` - Sudo configuration
- `/home/username` - User home directories

---

## Challenges Overcome

### Challenge 1: Understanding Permission Notation
**Issue:** Confused by octal vs symbolic notation  
**Solution:** 
- Octal: `chmod 755` = rwxr-xr-x
- Symbolic: `chmod u+x` = add execute for user
- Practiced both until comfortable

### Challenge 2: Sudoers File Syntax
**Issue:** Syntax errors when editing sudoers  
**Solution:** 
- Always use `visudo` (validates syntax)
- Tested changes carefully
- Documented common patterns

---

## Time Breakdown

| Activity | Time |
|----------|------|
| User account creation | 0.5 hours |
| Group management | 0.5 hours |
| File permissions | 0.75 hours |
| Sudo configuration | 0.25 hours |
| **Total** | **2 hours** |

---

## Completion Status

✅ **All Objectives Met**
- User accounts created and managed
- Groups configured properly
- File permissions understood and applied
- Sudo access configured securely
- Documentation complete

---

## Next Steps

**Immediate:** Proceed to Phase 2 - Service Management  
**Focus:** Systemd service management  
**Goal:** Build on user management with system services

---

## Career Application

**Data Center Technician Role:**
- Managing user access to servers
- Configuring permissions for shared resources
- Granting appropriate sudo access
- Maintaining security through proper user management

**Real-World Scenarios:**
- New employee onboarding (user creation)
- Access control for shared directories
- Privilege escalation management
- Security audit preparation

---

**Status:** ✅ Complete - Ready for Phase 2

