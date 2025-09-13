# Audit-report
# Audit Plan for Pam’s Barber Shop

## Items and Observations

**Auditor:** Phu Pham  
**Date:** 04/21/2025

| Item # | Description | Expected Findings / Pass Criteria | Observations | Pass (Yes/No) |
|--------|-------------|-----------------------------------|--------------|----------------|
| 1 | Verify wireless network encryption | The Wi-Fi is secured with WPA3 or at minimum, WPA2-AES encryption | The Wi-Fi is using WPA2-AES encryption | Yes |
| 2 | Check regular anti-malware scans | Anti-malware scans are scheduled weekly | The anti-malware is set to scan monthly | No |
| 3 | Check automatic lock screen and timeout | Timeout set (less than 5 mins) for automatic screen lock on all devices | Automatic screen lock timeout on the main computer is set at 1 hour | No |
| 4 | Check for password strength | Strong password: not a dictionary word | The password uses a dictionary word | No |
| 5 | Scan ports using ShieldsUp | All ports are in stealth or closed | No port is open, most ports respond closed, some respond stealth | Yes |
| 6 | Verify for missing updates | The computer is up to date, with automatic updates enabled | Automatic updates aren’t enabled. Last update was 9/3/2024, 11:58am | No |
| 7 | Ensure regular data backups | Data backup plans are in place | Data is backed up to cloud | Yes |
| 8 | Secure computer location with controlled access | Access is limited to people with permission | The main computer is placed behind the desk |  |
| 9 | Review computer files for malware | No malware detected | No malware found | Yes |
| 10 | Set access controls on personal files | Only the barber shop owner can access all files in the computer | Only the barber shop owner and one co-owner have password access | Yes |
| 11 | Check for malware protection software | Malware protection is active | Malware protection is active but it’s a free version | Yes |
| 12 | Check for surge protection on power supply | There is a surge protection tool present | No surge protection | No |
| 13 | Check for router placed in a well-ventilated area | Area is well ventilated; temperature is less than 90°F | The area is decently ventilated, temperature is around 70°F | Yes |
| 14 | Restrict physical access to router | Access is limited to only people with permission | In the back room where its door is limited to customers to access | Yes |
| 15 | Set a strong, unique password for router | Password is active | Password active | Yes |
| 16 | Check for access control on all business systems | Access is controlled | Access to computer and iPad are controlled and password is set up | Yes |
| 17 | Inquire about a security plan | Security policies present | No security plan | No |
| 18 | Identify other connected digital devices | No other devices | One iPad | Yes |
| 19 | Check for two-factor authentication | Ensure critical accounts are secured with 2FA | 2FA is active for the shop management software | Yes |
| 20 | Verify firewall configuration on computer | Firewall is enabled | Firewall is active | Yes |
| 21 | Check on backup | Backup plan is in place | There is no backup in place | No |

---

## What Did I Do

On 04/21/2025, I conducted an IT audit at the barber shop, beginning with an in-person visit at 10:00 AM. The owner welcomed me and provided a tour of the facility, introducing two staff members and explaining the layout and operations. With her approval, I started by evaluating physical security.

The router was found in a secure, staff-only backroom, which also serves as a lunch area. This room was organized, restricted from customer access, and maintained at a stable 70°F, which is suitable for electronic devices. The shop has two access points: a customer entrance and a staff back door.

Next, I was given permission to examine the computer systems. I used pre-established audit criteria to evaluate device configurations, password strength, network security, and adherence to cybersecurity best practices. This approach ensured a comprehensive review of both physical and digital security.

---

## What Are the Results

The shop’s Wi-Fi is secured using WPA2-AES encryption, providing a strong defense against wireless intrusions. The primary computer runs Malwarebytes; however, only the free version is installed, with automatic scans scheduled monthly, which is insufficient. This should be increased to at least weekly scans.

The laptop’s screen lock is set to one hour, which increases the risk of unauthorized access when left unattended. ShieldsUp scans revealed no open ports, with most closed or stealth—an indication of good network hygiene. The firewall is also active and working as intended.

However, Windows automatic updates were disabled, with the last update applied on September 3, 2024. This delay in security patches creates significant vulnerabilities. Additionally, there is no surge protection in place, leaving electronics at risk of power-related damage.

---

## What Are My Recommendations

To enhance cybersecurity and reduce vulnerabilities, the following actions are recommended:

### 1. **Password Security**
- Replace the laptop’s dictionary-based password with a strong one (minimum 12 characters, including uppercase, lowercase, numbers, and symbols).
- Implement a policy to change passwords at least every 6 months.

### 2. **Device Lock Policy**
- Reduce the screen lock timeout from 1 hour to no more than 15 minutes.

### 3. **Anti-Malware Software**
- Upgrade Malwarebytes to a paid version to access real-time protection and ransomware defense.
- Set anti-malware scans to run weekly or daily.

### 4. **System Updates**
- Enable automatic Windows updates to ensure critical patches are applied promptly.

### 5. **Network Security**
- Maintain WPA2-AES but periodically review and update router settings.
- Create a guest Wi-Fi network for customer use to isolate traffic from operational systems.

### 6. **Surge Protection**
- Invest in quality surge protectors to prevent hardware damage from electrical fluctuations.

### 7. **IT Security Policy**
- Establish formal IT security policies covering password management, software updates, device use, and access control.
- Include training for staff on phishing prevention, password hygiene, and secure data handling.

### 8. **Regular Audits**
- Schedule IT audits every 6–12 months to ensure that security measures remain effective and up to date.

### 9. **Endpoint and Network Monitoring**
- Consider using endpoint protection and network monitoring tools for real-time alerts on suspicious activities.

### 10. **Data Backup Strategy**
- Implement a 3-2-1 backup policy:  
  - **3** copies of data  
  - **2** stored locally (e.g., laptop and external drive)  
  - **1** stored offsite or in the cloud  
- Use services like Google Drive, OneDrive, Dropbox, Backblaze, or Carbonite.
- Ensure backups are encrypted, access-restricted, and tested monthly.

---

## What Is Their Risk Posture

The barber shop falls under a **moderate-risk category**, exhibiting both strengths and vulnerabilities.

### Strengths:
- Network equipment is physically secured.
- WPA2-AES encryption is active.
- Firewall is functioning.
- No open network ports were detected via ShieldsUp scan.

### Weaknesses:
- Weak laptop password using a dictionary word.
- Screen lock timeout is too long.
- Anti-malware scans are infrequent and running on a free version.
- Automatic Windows updates are disabled.
- No surge protection devices.
- No guest Wi-Fi network for customers.

Despite foundational protections, the shop is exposed due to weak access controls, outdated systems, and lack of hardware safeguards. Proactively addressing these issues would significantly reduce risks to operations, finances, and reputation.

