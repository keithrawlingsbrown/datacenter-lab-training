# Phase 3: SSH Security

**Status:** ⏳ Not Started  
**Planned Start:** January 2026  
**Estimated Time:** 2 hours

---

## Objectives

1. Configure SSH server securely
2. Implement key-based authentication
3. Disable password authentication
4. Change default SSH port
5. Configure firewall rules
6. Implement fail2ban for brute force protection
7. Understand SSH security best practices

---

## Planned Learning

### SSH Server Configuration
- `/etc/ssh/sshd_config` file structure
- Security-focused configuration options
- Port configuration
- Protocol version settings
- Access control (AllowUsers, DenyUsers)

### Key-Based Authentication
- SSH key pair generation
- Public key distribution
- Private key security
- Key-based login process
- Multiple key management

### Security Hardening
- Disable root login
- Disable password authentication
- Change default port (22 → custom)
- Limit login attempts
- Configure idle timeout
- Implement fail2ban

---

## Planned Skills

🎯 **SSH Configuration**
```bash
# Edit SSH config
sudo nano /etc/ssh/sshd_config

# Test configuration
sudo sshd -t

# Reload SSH service
sudo systemctl reload sshd
```

🎯 **Key Generation**
```bash
# Generate key pair
ssh-keygen -t ed25519 -C "email@example.com"

# Copy public key to server
ssh-copy-id user@server

# Test key-based login
ssh user@server
```

🎯 **Security Hardening**
```bash
# Disable password auth
PasswordAuthentication no

# Disable root login
PermitRootLogin no

# Change port
Port 2222

# Limit login attempts
MaxAuthTries 3
```

---

## Planned Lab Exercises

1. **SSH Server Configuration**
   - Edit `/etc/ssh/sshd_config`
   - Apply security settings
   - Test configuration
   - Reload service

2. **Key-Based Authentication**
   - Generate SSH key pair
   - Distribute public keys
   - Test key-based login
   - Remove password authentication

3. **Security Hardening**
   - Disable root login
   - Change default port
   - Configure firewall
   - Implement fail2ban

4. **Remote Access Management**
   - Test remote connections
   - Verify security settings
   - Document configuration
   - Create backup access method

---

## Expected Time Breakdown

| Activity | Estimated Time |
|----------|----------------|
| SSH server configuration | 0.5 hours |
| Key-based authentication | 0.75 hours |
| Security hardening | 0.5 hours |
| Testing and documentation | 0.25 hours |
| **Total** | **2 hours** |

---

## Security Best Practices (To Implement)

1. **Disable Password Authentication**
   - Use key-based auth only
   - Eliminates brute force risk
   - More secure than passwords

2. **Change Default Port**
   - Move from port 22
   - Reduces automated attacks
   - Still accessible with port specification

3. **Disable Root Login**
   - Force sudo usage
   - Better audit trail
   - Reduces attack surface

4. **Implement Fail2ban**
   - Automatic IP blocking
   - Brute force protection
   - Configurable ban duration

5. **Firewall Configuration**
   - Allow only necessary ports
   - Block default SSH port if changed
   - Restrict source IPs if possible

---

## Career Application

**Data Center Technician Role:**
- Secure remote server access
- Managing SSH keys for team
- Troubleshooting SSH connection issues
- Implementing security policies
- Monitoring SSH access logs

**Real-World Scenarios:**
- Setting up secure server access
- Troubleshooting "Permission denied" errors
- Managing SSH keys for multiple servers
- Responding to security incidents
- Configuring jump hosts

---

## Prerequisites

- ✅ Phase 1: User Management (Complete)
- ⏳ Phase 2: Service Management (In Progress)
- ✅ LAB 0.5: Terminal Basics (Complete)

---

## Completion Target

**Planned Start:** After Phase 2 completion  
**Target Completion:** January 15, 2026  
**Estimated Time:** 2 hours

---

## Next Steps After Completion

**LAB 1.1 Complete:**
- All three phases finished
- Linux administration foundation solid
- Ready for advanced labs
- Portfolio updated with screenshots

**Future Labs:**
- LAB 1.2: Network Configuration
- LAB 2.1: Storage Management
- LAB 2.2: Backup and Recovery

---

**Status:** ⏳ Not Started - Waiting for Phase 2 Completion

