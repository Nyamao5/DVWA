# DVWA (Damn Vulnerable Web Application) Setup and Configuration Report

## Executive Summary

This report details the setup and configuration of the Damn Vulnerable Web Application (DVWA) using Docker containerization, with specific focus on enabling traffic interception through Burp Suite for penetration testing and security analysis. The document covers the rationale behind using Docker for this deployment and the technical modifications required to enable proxy-based traffic analysis.

## Table of Contents

1. [Introduction to DVWA](#introduction-to-dvwa)
2. [Docker Setup and Configuration](#docker-setup-and-configuration)
3. [Why Docker is Recommended for DVWA](#why-docker-is-recommended-for-dvwa)
4. [URL Configuration for Burp Suite Interception](#url-configuration-for-burp-suite-interception)
5. [Technical Implementation](#technical-implementation)
6. [Security Considerations](#security-considerations)
7. [Testing Workflow](#testing-workflow)
8. [Conclusion](#conclusion)

---

## 1. Introduction to DVWA

The Damn Vulnerable Web Application (DVWA) is a PHP/MariaDB web application intentionally designed with security vulnerabilities for educational and testing purposes. It serves as a controlled environment for:

- **Security professionals** to test their skills and tools
- **Web developers** to understand web application security processes
- **Students and educators** to learn about web application security

DVWA includes both documented and undocumented vulnerabilities across various difficulty levels, making it an ideal platform for comprehensive security testing and learning.

---

## 2. Docker Setup and Configuration

### 2.1 Architecture Overview

The DVWA Docker setup consists of two primary services orchestrated through Docker Compose:

```yaml
services:
  dvwa:
    build: .
    image: ghcr.io/digininja/dvwa:latest
    environment:
      - DB_SERVER=db
    depends_on:
      - db
    networks:
      - dvwa
    ports:
       - 127.0.0.1:8081:80
    restart: unless-stopped

  db:
    image: docker.io/library/mariadb:10
    environment:
      - MYSQL_ROOT_PASSWORD=dvwa
      - MYSQL_DATABASE=dvwa
      - MYSQL_USER=dvwa
      - MYSQL_PASSWORD=p@ssw0rd
    volumes:
      - dvwa:/var/lib/mysql
    networks:
      - dvwa
    restart: unless-stopped
```

### 2.2 Service Components

#### 2.2.1 DVWA Web Application Container
- **Base Image**: `ghcr.io/digininja/dvwa:latest`
- **Port Mapping**: Host port 8081 → Container port 80
- **Network**: Isolated Docker network named "dvwa"
- **Dependencies**: Requires database service to be running

#### 2.2.2 Database Container
- **Database Engine**: MariaDB 10
- **Credentials**: 
  - Root password: `dvwa`
  - Database name: `dvwa`
  - Username: `dvwa`
  - Password: `p@ssw0rd`
- **Data Persistence**: Docker volume for data storage
- **Network**: Same isolated "dvwa" network

### 2.3 Network Configuration

The setup utilizes Docker's internal networking capabilities:
- **Custom Network**: `dvwa` network isolates the application stack
- **Service Discovery**: Containers communicate using service names
- **Port Binding**: Only web service exposed to host system

---

## 3. Why Docker is Recommended for DVWA

### 3.1 Security Isolation

**Primary Benefit**: Complete isolation from the host system

- **Containerization**: DVWA runs in an isolated container environment
- **Network Isolation**: Application traffic contained within Docker networks
- **File System Isolation**: Container file system separate from host
- **Process Isolation**: Application processes cannot affect host system

**Risk Mitigation**: Since DVWA is intentionally vulnerable, Docker prevents:
- Host system compromise
- Unauthorized access to host files
- Interference with host services
- Lateral movement to other systems

### 3.2 Consistent Environment

**Standardization Benefits**:
- **Operating System Agnostic**: Runs identically on Windows, macOS, and Linux
- **Dependency Management**: All required components bundled in containers
- **Version Control**: Specific versions of PHP, MariaDB, and dependencies
- **Configuration Consistency**: Identical setup across different machines

### 3.3 Easy Deployment and Management

**Operational Advantages**:
- **Single Command Deployment**: `docker-compose up` starts entire stack
- **Quick Cleanup**: `docker-compose down` removes all components
- **Resource Management**: CPU and memory limits can be enforced
- **Backup and Recovery**: Simple volume backup procedures

### 3.4 Educational Benefits

**Learning Environment Advantages**:
- **Safe Testing**: No risk to student/researcher machines
- **Reproducible Results**: Consistent environment for all users
- **Quick Reset**: Fresh environment with single command
- **Multiple Instances**: Can run multiple isolated instances

### 3.5 Professional Testing Environment

**Penetration Testing Benefits**:
- **Controlled Scope**: Clearly defined testing boundaries
- **Documentation**: Infrastructure as code approach
- **Compliance**: Meets requirements for isolated testing environments
- **Scalability**: Easy to replicate for team training

---

## 4. URL Configuration for Burp Suite Interception

### 4.1 The Localhost Interception Problem

#### 4.1.1 Browser Proxy Bypass Behavior

Modern web browsers implement automatic proxy bypass for localhost addresses:

**Affected URLs**:
- `http://localhost:8081`
- `http://127.0.0.1:8081`
- `http://[::1]:8081` (IPv6 localhost)

**Technical Reason**: Browsers assume localhost traffic should not be proxied to:
- Prevent proxy loops
- Ensure local development tools remain accessible
- Maintain system stability

#### 4.1.2 Impact on Security Testing

**Interception Failure**: When using localhost URLs:
- Burp Suite receives no traffic
- Security testing tools cannot analyze requests/responses
- Manual testing becomes impossible
- Automated scanning tools fail

### 4.2 Solution Implementation

#### 4.2.1 Custom Hostname Approach

**Strategy**: Replace localhost with custom hostname that browsers will proxy

**Implementation Steps**:

1. **Modify Docker Compose Port Binding**:
   ```yaml
   ports:
     - 127.0.0.1:8081:80  # Bind to localhost interface only
   ```

2. **Add Custom Hostname to System Hosts File**:
   ```
   # Windows: C:\Windows\System32\drivers\etc\hosts
   # Linux/macOS: /etc/hosts
   127.0.0.1    dvwa.local
   ```

3. **New Accessible URL**:
   ```
   http://dvwa.local:8081
   ```

#### 4.2.2 Why This Solution Works

**DNS Resolution Process**:
1. Browser requests `dvwa.local`
2. System checks hosts file first
3. Finds `127.0.0.1` mapping for `dvwa.local`
4. Resolves to localhost IP
5. **But** browser doesn't recognize this as "localhost"
6. Traffic gets sent through configured proxy

**Security Maintained**:
- Still resolves to `127.0.0.1` (localhost)
- No external network exposure
- Custom hostname only works on local machine
- Docker port binding remains secure

### 4.3 Alternative Hostname Options

**Recommended Custom Hostnames**:
- `dvwa.local` (most common convention)
- `dvwa.test` (RFC 6761 reserved TLD)
- `vulnerable.app`
- `hack.me`
- `pentest.local`

**Selection Criteria**:
- Must not conflict with real domains
- Should be descriptive of purpose
- Easy to remember and type

---

## 5. Technical Implementation

### 5.1 Initial Setup Process

#### 5.1.1 Prerequisites
- Docker Desktop installed and running
- Administrator/root access for hosts file modification
- Burp Suite or other proxy tool installed

#### 5.1.2 Step-by-Step Implementation

**Step 1: Clone and Prepare DVWA**
```bash
git clone https://github.com/digininja/DVWA.git
cd DVWA
```

**Step 2: Modify Hosts File**
```bash
# Windows (Run as Administrator)
notepad C:\Windows\System32\drivers\etc\hosts

# Add line:
127.0.0.1    dvwa.local
```

**Step 3: Start DVWA Stack**
```bash
docker-compose up -d
```

**Step 4: Verify Deployment**
- Access: `http://dvwa.local:8081`
- Should display DVWA login page

### 5.2 Burp Suite Configuration

#### 5.2.1 Proxy Listener Setup
- **Interface**: `127.0.0.1:8080` (default)
- **Status**: Ensure listener is running
- **Certificate**: Import Burp CA certificate if testing HTTPS

#### 5.2.2 Browser Configuration Options

**Option A: Direct Proxy Configuration**
- Set browser proxy to `127.0.0.1:8080`
- **Pros**: Simple setup
- **Cons**: All traffic goes through Burp

**Option B: FoxyProxy Extension**
- Create rule for `dvwa.local:8081` → `127.0.0.1:8080`
- **Pros**: Selective proxying, normal browsing unaffected
- **Cons**: Additional extension required

### 5.3 Verification and Testing

#### 5.3.1 Connection Test
1. Configure proxy settings
2. Navigate to `http://dvwa.local:8081`
3. Verify traffic appears in Burp Suite HTTP history
4. Confirm request/response interception working

#### 5.3.2 Common Troubleshooting

**Issue**: "Site can't be reached"
- **Solution**: Verify hosts file entry and Docker containers running

**Issue**: "No traffic in Burp Suite"
- **Solution**: Check proxy configuration and localhost bypass settings

**Issue**: "Database connection error"
- **Solution**: Wait for database container to fully initialize

---

## 6. Security Considerations

### 6.1 Isolation Boundaries

#### 6.1.1 Network Security
- **Docker Network**: Isolated from host network stack
- **Port Binding**: Only necessary ports exposed
- **Firewall**: Host firewall still protects external access

#### 6.1.2 Data Security
- **Temporary Data**: Database data stored in Docker volumes
- **Easy Cleanup**: Complete removal with `docker-compose down -v`
- **No Persistent Threats**: Vulnerabilities contained within containers

### 6.2 Testing Environment Security

#### 6.2.1 Best Practices
- **Dedicated Machine**: Use isolated testing machine when possible
- **Network Isolation**: Disconnect from production networks during testing
- **Regular Cleanup**: Remove containers after testing sessions
- **Documentation**: Maintain records of testing activities

#### 6.2.2 Risk Management
- **Scope Limitation**: Testing confined to DVWA application
- **Access Control**: Limit who can access the testing environment
- **Monitoring**: Log all testing activities for audit purposes

---

## 7. Testing Workflow

### 7.1 Standard Testing Procedure

#### 7.1.1 Environment Preparation
1. Start Docker containers: `docker-compose up -d`
2. Configure proxy tools (Burp Suite, OWASP ZAP, etc.)
3. Set up browser proxy configuration
4. Verify connectivity to `http://dvwa.local:8081`

#### 7.1.2 DVWA Initial Setup
1. Access DVWA setup page
2. Configure database connection
3. Create/reset database
4. Set security level (Low, Medium, High)
5. Log in with default credentials (admin/password)

#### 7.1.3 Vulnerability Testing Process
1. **Reconnaissance**: Map application structure
2. **Authentication Testing**: Test login mechanisms
3. **Input Validation**: Test for injection vulnerabilities
4. **Session Management**: Analyze session handling
5. **Access Control**: Test authorization mechanisms
6. **Error Handling**: Analyze error messages
7. **Data Validation**: Test client-side controls

### 7.2 Documentation and Reporting

#### 7.2.1 Evidence Collection
- **Screenshots**: Capture vulnerability demonstrations
- **HTTP Requests/Responses**: Save from proxy tools
- **Payload Documentation**: Record successful exploits
- **Impact Assessment**: Document potential business impact

#### 7.2.2 Report Structure
- **Executive Summary**: High-level findings
- **Technical Details**: Detailed vulnerability descriptions
- **Proof of Concept**: Step-by-step exploitation
- **Remediation**: Recommended fixes
- **Risk Assessment**: CVSS scores and impact analysis

---

## 8. Conclusion

### 8.1 Key Benefits Achieved

The Docker-based DVWA setup with custom hostname configuration provides:

1. **Secure Isolation**: Complete containment of vulnerable application
2. **Effective Testing**: Full proxy interception capabilities for security analysis
3. **Professional Environment**: Industry-standard setup suitable for training and assessment
4. **Easy Management**: Simple deployment, management, and cleanup procedures
5. **Consistent Results**: Reproducible environment across different systems

### 8.2 Technical Success Factors

**Critical Implementation Elements**:
- Docker containerization for security isolation
- Custom hostname configuration for proxy interception
- Proper network configuration for both security and functionality
- Comprehensive documentation for reproducible setup

### 8.3 Educational and Professional Value

This setup provides:
- **Safe Learning Environment**: Students can practice without risk
- **Professional Training**: Industry-standard tools and procedures
- **Research Platform**: Controlled environment for security research
- **Assessment Tool**: Standardized platform for skill evaluation

### 8.4 Future Considerations

**Potential Enhancements**:
- SSL/TLS configuration for HTTPS testing
- Additional vulnerable applications in the same Docker network
- Automated testing tool integration
- Performance monitoring and resource optimization

---

## Appendix A: Configuration Files

### Docker Compose Configuration (compose.yml)
```yaml
volumes:
  dvwa:

networks:
  dvwa:

services:
  dvwa:
    build: .
    image: ghcr.io/digininja/dvwa:latest
    pull_policy: always
    environment:
      - DB_SERVER=db
    depends_on:
      - db
    networks:
      - dvwa
    ports:
       - 127.0.0.1:8081:80
    restart: unless-stopped

  db:
    image: docker.io/library/mariadb:10
    environment:
      - MYSQL_ROOT_PASSWORD=dvwa
      - MYSQL_DATABASE=dvwa
      - MYSQL_USER=dvwa
      - MYSQL_PASSWORD=p@ssw0rd
    volumes:
      - dvwa:/var/lib/mysql
    networks:
      - dvwa
    restart: unless-stopped
```

### Hosts File Entry
```
# Windows: C:\Windows\System32\drivers\etc\hosts
# Linux/macOS: /etc/hosts
127.0.0.1    dvwa.local
```

---

## Appendix B: Troubleshooting Guide

### Common Issues and Solutions

**Issue**: Docker containers won't start
- **Check**: Docker Desktop is running
- **Check**: No port conflicts on 8081
- **Solution**: `docker-compose down` then `docker-compose up`

**Issue**: Cannot access dvwa.local
- **Check**: Hosts file entry is correct
- **Check**: No DNS caching issues
- **Solution**: Flush DNS cache (`ipconfig /flushdns` on Windows)

**Issue**: Burp Suite not intercepting traffic
- **Check**: Proxy configuration in browser
- **Check**: Burp proxy listener is running
- **Solution**: Verify hostname is not in proxy bypass list

---

*This report provides comprehensive documentation for implementing a secure, functional DVWA testing environment with proper proxy interception capabilities for security assessment and educational purposes.*
