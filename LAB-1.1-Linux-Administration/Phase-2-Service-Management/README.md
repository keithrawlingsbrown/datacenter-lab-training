# Phase 2: Service Management

**Status:** ⏳ In Progress (40%)  
**Started:** January 2026  
**Estimated Completion:** January 2026  
**Time Invested:** 2 hours (estimated 4 hours total)

---

## Objectives

1. Understand systemd service architecture
2. Manage services (start, stop, restart, reload)
3. Enable/disable services at boot
4. Monitor service status and health
5. Analyze service logs
6. Configure service dependencies
7. Troubleshoot service failures

---

## What I'm Learning

### Systemd Fundamentals
- Systemd as init system
- Service unit files
- Service states (active, inactive, failed)
- Service types (service, socket, timer)

### Service Management Commands
- `systemctl start/stop/restart/reload`
- `systemctl enable/disable`
- `systemctl status`
- `systemctl list-units`
- `systemctl list-dependencies`

### Log Analysis
- `journalctl` for viewing logs
- Filtering logs by service
- Time-based log filtering
- Following logs in real-time
- Log priority levels

---

## Skills Being Developed

⏳ **Service Control** (In Progress)
```bash
# Start service
sudo systemctl start servicename

# Stop service
sudo systemctl stop servicename

# Restart service
sudo systemctl restart servicename

# Reload configuration
sudo systemctl reload servicename
```

⏳ **Service Status** (In Progress)
```bash
# Check service status
systemctl status servicename

# List all services
systemctl list-units --type=service

# List failed services
systemctl list-units --state=failed
```

⏳ **Service Configuration** (Upcoming)
```bash
# Enable at boot
sudo systemctl enable servicename

# Disable at boot
sudo systemctl disable servicename

# Check if enabled
systemctl is-enabled servicename
```

⏳ **Log Analysis** (In Progress)
```bash
# View service logs
sudo journalctl -u servicename

# Follow logs
sudo journalctl -u servicename -f

# Filter by time
sudo journalctl -u servicename --since "1 hour ago"
```

---

## Lab Exercises (In Progress)

1. **Service Status Monitoring** ✅
   - Checked status of multiple services
   - Identified active vs inactive services
   - Found failed services
   - Understood service states

2. **Service Control** ✅
   - Started stopped services
   - Stopped running services
   - Restarted services
   - Tested reload functionality

3. **Log Analysis** ⏳
   - Viewing logs with journalctl
   - Filtering by service name
   - Understanding log entries
   - Identifying errors

4. **Service Configuration** ⏳ (Upcoming)
   - Enable services at boot
   - Disable unnecessary services
   - Configure service dependencies
   - Create custom service files

---

## Key Concepts

### Service States
- **active (running)** - Service is currently running
- **active (exited)** - Service completed successfully
- **inactive (dead)** - Service is not running
- **failed** - Service failed to start
- **activating** - Service is starting

### Service Types
- **service** - Standard service
- **socket** - Socket-based activation
- **timer** - Time-based activation
- **mount** - File system mount
- **target** - Group of services

---

## Time Breakdown

| Activity | Status | Time |
|----------|--------|------|
| Systemd basics | ✅ Complete | 0.5 hours |
| Service control | ✅ Complete | 0.5 hours |
| Status monitoring | ✅ Complete | 0.5 hours |
| Log analysis | ⏳ In Progress | 0.5 hours |
| Service configuration | ⏳ Upcoming | 1.5 hours |
| Troubleshooting | ⏳ Upcoming | 0.5 hours |
| **Total** | **40% Complete** | **2/4 hours** |

---

## Challenges Encountered

### Challenge 1: Understanding Service Dependencies
**Issue:** Service failed to start, unclear why  
**Solution:** Used `systemctl list-dependencies` to trace  
**Learning:** Services have complex dependency trees that must be satisfied

### Challenge 2: Log Analysis Overwhelm
**Issue:** Too much log output to parse  
**Solution:** Used filters (`-u`, `--since`, `-p`)  
**Learning:** journalctl has powerful filtering options

---

## Next Steps

1. **Complete Log Analysis** (0.5 hours)
   - Master journalctl filtering
   - Understand log priority levels
   - Practice troubleshooting from logs

2. **Service Configuration** (1.5 hours)
   - Enable/disable services at boot
   - Configure service dependencies
   - Create custom service unit files

3. **Troubleshooting Practice** (0.5 hours)
   - Intentionally break services
   - Diagnose and fix issues
   - Document solutions

---

## Career Application

**Data Center Technician Role:**
- Monitoring service health
- Restarting failed services
- Analyzing logs for issues
- Configuring services for production
- Troubleshooting service failures

**Real-World Scenarios:**
- Web server service down
- Database service restart
- Log analysis for security incidents
- Service configuration for new applications

---

## Completion Target

**Target Completion:** January 14, 2026  
**Remaining Time:** 2 hours  
**Confidence Level:** High

---

**Status:** ⏳ 40% Complete - Log Analysis In Progress

