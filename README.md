# Boba-Bliss-Milk-Tea-Shop
Boba Bliss Milk Tea Shop — Secure Web System

FEATURES
- Responsive home, registration, login, account recovery, customer, and admin pages.
- Registration includes mobile number, favorite drink, preferred sweetness, and optional delivery notes.
- Recovery question IDs and salted answer hashes are stored in the normalized answers table.
- Refreshable six-character CAPTCHA images on registration, login, and password recovery; answers are checked server-side.
- Password + email OTP login, email verification, password recovery, one-time codes, progressive lockout, and IP blocking.
- Password strength meter and history checks; security-question answers and passwords are stored as hashes.
- Mobile numbers are encrypted with AES-256-GCM using a random IV.
- CSRF protection, output escaping, prepared SQL, security headers, honeypot fields, and hardened idle sessions.
- Admin order management and a security dashboard with read-only event logs, event filters, recent activity, attack findings, lockout data, and IP block controls.
- CLI monitoring scan flags IP thresholds, account targeting, OTP guessing, and off-hours log-ins.

SEEDED VALUES
Using the supplied student-number digits, D1 (last digit) = 4 and D2 (second-to-last digit) = 5:
- Username length: 7–16; letters and digits, beginning with a letter.
- ID Number format: xxxx-xxxx; ID Number is the primary key.
- Password length: 9–64; at least Medium strength. Strong means 12+ characters and all four character classes.
- Maximum name length: 25.
- Show the “Forgot Password?” link after 2 failed log-ins.
- Progressive account/IP lockout delays at 3, 6, and 9 failures: 19, 38, and 76 seconds.
- OTP expiration: 5 minutes; three incorrect entries cancel that code.
- OTP resend: 60-second cooldown, at most 3 codes per 15 minutes.
- Idle session timeout: 9 minutes.
- Automatic IP block: 13 authentication failures in 10 minutes; block duration is 10 minutes. Admins can manually block or extend an IP for 1-1440 minutes and unblock it early.
- Recovery questions: Q6, Q1, and Q3 from the question bank.
- Shop-specific registration fields: mobile number, favorite drink, preferred sweetness, and delivery notes (phone, select, and multiline text input types).

INSTALL ON XAMPP
1. Copy the project folder under C:\xampp\htdocs\ and start Apache and MySQL.
2. For a new database, import database\database.sql in phpMyAdmin.
3. For an existing installation that has not been migrated before, run database\migrate_requirements.sql once. For an installation that already completed that migration, run database\migrate_missing_features.sql once instead. Do not run both migrations on the same database.
4. From the project folder, run:
       C:\xampp\php\php.exe scripts\generate_field_key.php
   The AES key is created outside the web root under the XAMPP installation's private\BobaBliss folder. Back it up securely. Losing it makes encrypted mobile numbers unreadable.
5. Configure database, email, and owner-alert settings in Apache's configuration outside the project/web root (for example, httpd-xampp.conf), using SetEnv. Use actual private values locally; the config/config.sample.php file contains fake, nonworking examples only:
       SetEnv BOBA_DB_USER "root"
       SetEnv BOBA_DB_PASS ""
       SetEnv BOBA_BASE_URL "http://localhost/Boba_Bliss_Milk_Tea_Shop"
       SetEnv BOBA_OWNER_EMAIL "owner@example.invalid"
       SetEnv BOBA_SMTP_ENABLED "true"
       SetEnv BOBA_SMTP_HOST "smtp.example.invalid"
       SetEnv BOBA_SMTP_PORT "587"
       SetEnv BOBA_SMTP_USER "sender@example.invalid"
       SetEnv BOBA_SMTP_PASS "REPLACE_WITH_PROVIDER_APP_PASSWORD"
       SetEnv BOBA_SMTP_FROM "sender@example.invalid"
   Replace the SMTP placeholders with a real provider-issued app password and sender address. Never put real credentials in project files or commit them. Restart Apache after changing its configuration.
6. Registration verification OTPs, login OTPs, password-recovery OTPs, and security alerts use PHPMailer SMTP with STARTTLS when SMTP is configured. For local development without email delivery, set BOBA_SMTP_ENABLED to "false" and BOBA_MAIL_TRANSPORT to "log"; OTP mail is then written to the PHP error log. The application currently defaults BOBA_SMTP_ENABLED to "true", so explicitly configure this setting. Production delivery requires valid SMTP settings and BOBA_OWNER_EMAIL.
7. Test a configured mail server from a CLI environment that has the same BOBA_SMTP_* variables:
       C:\xampp\php\php.exe scripts\test_smtp.php recipient@example.com
8. Visit http://localhost/Boba_Bliss_Milk_Tea_Shop/php/index.php and register.

ADMIN ACCOUNT
Customer and administrator sign-in use separate pages. Administrators use php\admin_login.php and customers use php\login.php. Register and verify an authorized account, then promote it directly in phpMyAdmin:
       UPDATE milktea_shop.users SET role='admin' WHERE username='your-username';
Administrator sign-in requires an account with role='admin' and a verified email, followed by password and OTP. Never expose admin registration publicly. Rotate any administrator password that was previously stored in plaintext project documentation.

SAMPLE RECORDS
Run the following command to add five clearly marked synthetic records to users, answers, otp_codes, activity_logs, security_flags, password_history, and ip_blocks:
       C:\xampp\php\php.exe scripts\seed_demo_records.php
The fixture accounts are unverified, use reserved .invalid email addresses, have random undisclosed passwords, and use expired IP blocks. The script is idempotent.

MONITORING
Run from the project folder:
       C:\xampp\php\php.exe scripts\monitor.php
The script is CLI-only and scans recent activity. It detects four patterns: IP failure threshold, account targeting from multiple IPs, repeated failed OTPs, and successful log-ins between midnight and 5 AM. Admin > Security monitoring shows daily-deduplicated findings and the latest events. IP blocks can be managed on that page; event logs remain read-only, and automatic protection may block an IP again if its failure threshold is reached.
For automated scans, create a Windows Task Scheduler task that runs C:\xampp\php\php.exe with the full path to scripts\monitor.php as its argument.

PRIVACY / DEPLOYMENT
- Apache deny rules protect config, database, include, script, Composer, and vendor directories from direct web access.
- Database and SMTP credentials must be configured outside the web root. The field-encryption key is stored outside the web root and is never part of the project.
- Use a dedicated database account, HTTPS, and a real SMTP provider for deployment. Do not use the development mail logger in production.
- The mobile number is encrypted at rest; passwords, recovery answers, and OTPs are hashed.
- The system stores activity timestamps, IP addresses, browser details, and security events for auditing.
- The project is a classroom/demo shop, not a payment processor; it does not collect card details.

DEMO CHECKLIST
[ ] Register with invalid and valid values; verify field-specific errors and username availability.
[ ] Verify the account OTP, then log in with password and OTP.
[ ] Check the 3/6/9 lockout delays and the 13-failure IP block.
[ ] Try a wrong, expired, reused, and exhausted OTP; test resend cooldown and limit.
[ ] Recover an account with all three answers, OTP, and a new password; test password history.
[ ] Place an order and update its status as admin.
[ ] Review the security dashboard and run the CLI monitor.
[ ] Confirm secrets are not served by Apache and encrypted mobile values are unreadable in MySQL.

DOCUMENTATION SUBMISSION
Draft proposal, threat model, design decisions, privacy note, error-message mapping, development journal, and demo-account checklist are in docs\. The proposal needs the student's signature. The design decisions must be checked against the assignment handout, and the journal must be completed from the actual weekly history. Demo accounts require inboxes the presenter can access; never commit inbox or SMTP passwords.




