# akshita
exam
exp 2: line 5
exp 3: line 66
exp 7: line 132
exp 8: line 210
exp 9: line 283

EXPERIMENT 2: NETWORK SCANNING AND ENUMERATION USING NMAP


1. AIM
To perform network scanning, port enumeration, service version detection, OS fingerprinting, and stealth SYN scanning on a target system using Nmap.
2. THEORY
Nmap (Network Mapper) is an open-source network discovery and security auditing tool used to examine computer networks and identify potential security weaknesses. It works by sending specially crafted network packets to target hosts and analyzing their responses. Nmap helps security professionals identify active hosts, open and closed ports, running services, software versions, operating system details, and firewall configurations. It is widely used in network administration, vulnerability assessment, penetration testing, and security auditing.

Network scanning is an important process in cybersecurity because it provides information about the services exposed by a target system. Nmap supports multiple scanning techniques, including TCP Connect Scan, SYN Scan, Service Version Detection, Host Discovery, and Aggressive Scanning. Each technique uses a different approach to collect network information. By analyzing the responses received from the target, administrators can identify unnecessary open ports, outdated services, and possible security risks. These techniques help improve network visibility and strengthen system security.

Important concepts:
1. Nmap: An open-source tool used for network discovery, port scanning, and security auditing.
2. Host Discovery (-sn): Identifies active devices on a network without performing a port scan.
3. Port Scanning: Examines TCP and UDP ports to determine whether they are open, closed, or filtered.
4. TCP Connect Scan (-sT): Establishes a complete TCP three-way handshake to determine whether a port is accepting connections.
5. SYN Scan (-sS): Sends SYN packets and analyzes responses without completing the full TCP handshake.
6. Service Version Detection (-sV): Identifies applications and software versions running on open ports.
7. OS Fingerprinting (-O): Analyzes TCP/IP responses to estimate the operating system of a target machine.
8. Aggressive Scan (-A): Combines OS detection, service version detection, NSE scripts, and traceroute.
9. Firewall Detection: Helps identify whether ports are open, closed, or filtered by firewall rules.
10. Network Enumeration: Collects detailed information about hosts, ports, services, and network configurations.
3. CODE / PROGRAM
A. Installation and Target Setup
sudo apt update
sudo apt install -y nmap

docker run -d -p 8080:80 --name scan_target nginx

docker ps


B. Host Discovery
nmap -sn 127.0.0.1


C. Default TCP Port Scan
nmap 127.0.0.1


D. TCP Connect Scan
nmap -sT -p 8080 127.0.0.1


E. Service Version Detection
nmap -sV -p 8080 127.0.0.1


F. Stealth TCP SYN Scan
sudo nmap -sS -p 80,8080 127.0.0.1


G. Aggressive Scan
nmap -A -p 8080 127.0.0.1


Source: Uploaded journal, Experiment 2, pages 9–13. VA_Lab_Journal_Updated.pdf




EXPERIMENT 3: CRACKING PASSWORD HASHES USING JOHN THE RIPPER AND HASHCAT
1. AIM
To study cryptographic hash generation and perform password recovery auditing using John the Ripper and Hashcat with custom wordlists.
2. THEORY
Password hashing is a cryptographic technique used to securely store passwords in computer systems. A hashing algorithm converts an input password into a fixed-length string known as a hash value. Unlike encryption, hashing is designed to be a one-way process, meaning the original password cannot normally be obtained directly from its hash. Common hashing algorithms include MD5, SHA-1, SHA-256, and bcrypt. Password hashing is an important security mechanism because it prevents applications from storing actual passwords in plain text.

Password recovery auditing is the process of evaluating the strength of stored password hashes by attempting to identify their original passwords. Tools such as John the Ripper and Hashcat perform dictionary attacks and other password-testing techniques by generating hashes of possible passwords and comparing them with the target hash. These tools help security professionals identify weak passwords and improve authentication security. Strong password policies, unique salts, and computationally expensive password hashing algorithms help protect against unauthorized password recovery.

Important concepts:
1. Cryptographic Hashing: Converts input data into a fixed-length hash value using a mathematical algorithm.
2. One-Way Function: A hash function is designed to be computationally difficult to reverse and recover the original input.
3. MD5 Algorithm: Generates a 128-bit hash value. It is considered cryptographically broken and unsuitable for secure password storage.
4. SHA-256 Algorithm: Generates a 256-bit hash value and is commonly used for data integrity and cryptographic applications.
5. Password Hashing: Stores passwords in hashed form instead of storing them as readable plain text.
6. Dictionary Attack: Tests possible passwords from a predefined wordlist against a target hash.
7. John the Ripper: An open-source password auditing tool that supports multiple hash formats and password recovery techniques.
8. Hashcat: A high-performance password recovery tool that supports different hashing algorithms and hardware acceleration.
9. Wordlist: A text file containing commonly used passwords or candidate strings that are tested during dictionary attacks.
10. Password Security: Strong passwords, unique salts, and secure password hashing algorithms help prevent unauthorized password recovery.
3. CODE / PROGRAM
A. Software Installation
sudo apt update

sudo apt install -y john hashcat


B. Create a Custom Wordlist
cat << 'EOF' > wordlist.txt
password
123456
admin
welcome
secret123
EOF


C. Generate SHA-256 Hash
echo -n "secret123" | sha256sum | awk '{print $1}' > hash_sha256.txt


To view the generated hash:
cat hash_sha256.txt


D. Password Auditing Using John the Ripper
john --format=raw-sha256 --wordlist=wordlist.txt hash_sha256.txt


Display recovered password:
john --show --format=raw-sha256 hash_sha256.txt


E. Password Auditing Using Hashcat
hashcat -m 1400 -a 0 hash_sha256.txt wordlist.txt


Display recovered password:
hashcat -m 1400 --show hash_sha256.txt


Source: Uploaded journal, Experiment 3, pages 14–16. VA_Lab_Journal_Updated.pdf


EXPERIMENT 7: TO EXECUTE SQL INJECTION ON A VULNERABLE WEBSITE
1. AIM
To deploy a vulnerable Damn Vulnerable Web Application (DVWA) environment in Docker, perform database initialization, execute SQL Injection (SQLi) authentication bypass testing, and analyze parameterized query defenses.
2. THEORY
SQL Injection (SQLi) is a web application security vulnerability that occurs when an application inserts untrusted user input directly into database queries without proper validation or parameterized binding. It allows malicious input to modify the structure and behavior of SQL statements. SQL Injection can be used to bypass authentication, retrieve unauthorized database records, modify information, or delete database contents. It commonly occurs in applications that dynamically construct SQL queries using user-provided data.

SQL Injection testing is performed by submitting specially crafted inputs into application fields and observing how the database responds. One common technique involves using Boolean conditions that always evaluate to true, thereby modifying the original query logic. Vulnerable applications may return records that should otherwise remain inaccessible. To prevent SQL Injection, developers should use prepared statements, parameterized queries, strict input validation, and appropriate database permissions. DVWA provides a controlled environment for studying these vulnerabilities and understanding their prevention.

Important concepts:
1. SQL Injection: A security vulnerability that allows untrusted input to modify the structure of SQL queries.
2. Dynamic SQL Queries: SQL statements constructed at runtime using application variables and user-provided input.
3. Input Validation: The process of checking user input to ensure that it follows the expected format and type.
4. Authentication Bypass: Occurs when manipulated SQL conditions allow access without valid authentication credentials.
5. Tautological Boolean Condition: A condition that always evaluates to true, such as 1=1, which can alter the behavior of a vulnerable query.
6. SQL Comment Operator: Symbols such as -- can make the database ignore the remaining portion of a query, depending on SQL syntax.
7. Database Enumeration: The process of identifying and retrieving information from database tables and records.
8. DVWA: Damn Vulnerable Web Application is an intentionally insecure PHP/MySQL application designed for security training.
9. Prepared Statements: A secure database programming technique that separates SQL commands from user-supplied values.
10. SQL Injection Prevention: Includes parameterized queries, input validation, least-privilege database access, and secure error handling.
3. CODE / PROGRAM
A. Deploy DVWA Container
docker run -d -p 8082:80 \
--name dvwa_target vulnerables/web-dvwa


Verify container:
docker ps


B. DVWA Database Setup
1. Open the browser.
2. Visit http://127.0.0.1:8082.
3. Open the DVWA Setup page.
4. Click on Create / Reset Database.
5. Log in using the default credentials.
Username: admin
Password: password


C. SQL Injection Testing
1. Navigate to DVWA Security.
2. Set the security level to Low.
3. Open the SQL Injection module.
4. Enter the following test input in the User ID field of your local DVWA instance.
1' OR '1'='1


5. Click Submit and observe the database response.

D. SQL Injection Prevention – Parameterized Query Example
<?php

$conn = new PDO(
    "mysql:host=localhost;dbname=testdb",
    "root",
    ""
);

$id = $_POST['id'];

$stmt = $conn->prepare(
    "SELECT * FROM users WHERE user_id = :id"
);

$stmt->execute(['id' => $id]);

$result = $stmt->fetchAll();

print_r($result);

?>


In this example, the prepared statement treats user input as data rather than executable SQL syntax.

Source: Uploaded journal, Experiment 7, pages 24–29. VA_Lab_Journal_Updated.pdf


EXPERIMENT 8: STUDYING CROSS-SITE SCRIPTING (XSS) MECHANICS AND DEFENSES
1. AIM
To restart the local target web application container, execute Cross-Site Scripting (XSS) input testing inside the DVWA web interface, and analyze contextual output encoding mitigations.
2. THEORY
Cross-Site Scripting (XSS) is a web application security vulnerability that occurs when an application accepts untrusted user input and displays it in a browser without proper sanitization or output encoding. This vulnerability allows injected JavaScript code to execute within the context of a user's browser session. XSS attacks can affect website integrity, expose sensitive information, manipulate web page content, and perform unauthorized actions using the victim's browser privileges.

XSS vulnerabilities are generally classified into three major categories: Reflected XSS, Stored XSS, and DOM-based XSS. Reflected XSS occurs when malicious input is immediately returned in a server response, whereas Stored XSS occurs when malicious input is permanently saved in a database and executed when another user views the affected page. DOM-based XSS occurs when client-side JavaScript processes untrusted data and modifies the Document Object Model unsafely. These vulnerabilities can be prevented through contextual output encoding, secure input handling, Content Security Policy (CSP), and safe JavaScript programming practices.

Important concepts:
1. Cross-Site Scripting: A web security vulnerability that allows injected client-side scripts to execute in a user's browser.
2. JavaScript Injection: Occurs when untrusted input is interpreted as executable JavaScript code by the browser.
3. Reflected XSS: A non-persistent vulnerability in which malicious input is immediately reflected in the server response.
4. Stored XSS: A persistent vulnerability in which malicious input is stored in a database and executed whenever the affected content is displayed.
5. DOM-Based XSS: Occurs when client-side JavaScript processes untrusted input and modifies the page in an unsafe manner.
6. HTML Injection: Occurs when untrusted input is interpreted as HTML markup instead of ordinary text.
7. Output Encoding: Converts special characters into safe representations so that browsers do not interpret them as executable code.
8. htmlspecialchars(): A PHP function that converts special HTML characters such as <, >, &, and quotation marks into HTML entities.
9. Content Security Policy (CSP): A browser security mechanism that restricts the sources from which scripts and other resources can execute or load.
10. XSS Prevention: Includes contextual output encoding, safe DOM manipulation, input validation, and avoiding unsafe script execution methods.
3. CODE / PROGRAM
A. Start the DVWA Container
docker start dvwa_target


Verify the container:
docker ps


If the container does not exist, create it:
docker run -d -p 8082:80 \
--name dvwa_target vulnerables/web-dvwa


B. Reflected XSS Testing
1. Open http://127.0.0.1:8082.
2. Log in using the DVWA credentials.
3. Navigate to DVWA Security and select Low.
4. Open the XSS (Reflected) module.
5. Enter the following harmless JavaScript alert test in the input field.
<script>alert('XSS Test Successful!')</script>


6. Click Submit and observe the browser alert.

C. Stored XSS Testing
1. Open the XSS (Stored) module.
2. Enter the following test payload in the Message field.
<script>alert('Stored XSS Triggered!')</script>


3. Click Submit.
4. Observe the browser alert when the stored message is rendered.
D. XSS Prevention Using PHP
<?php

$user_input = $_POST['message'];

$safe_output = htmlspecialchars(
    $user_input,
    ENT_QUOTES,
    'UTF-8'
);

echo $safe_output;

?>


This code converts HTML special characters into safe HTML entities, preventing user input from being interpreted as executable markup in an HTML text context.

Source: Uploaded journal, Experiment 8, pages 30–32. VA_Lab_Journal_Updated.pdf


EXPERIMENT 9: TO EXECUTE OS COMMAND INJECTION USING BUGGY WEB APP (DVWA)
1. AIM
To study OS Command Injection vulnerability mechanics, execute controlled system command injection tests on a vulnerable web application (DVWA), and evaluate input sanitization and command separation defenses.
2. THEORY
OS Command Injection, also known as Shell Injection, is a security vulnerability that occurs when a web application passes untrusted user input directly to an operating system shell without proper validation or sanitization. Many web applications use system-level functions such as system(), exec(), and shell_exec() to execute operating system commands. If user input is directly combined with these commands, an attacker may manipulate the command structure and execute additional instructions with the privileges of the web server process.

Command Injection commonly occurs when applications accept user input for operations such as network diagnostics, file processing, and system administration. Special shell characters such as semicolons, pipes, and logical operators can be used to separate or combine commands. For example, an application that executes a ping command using an unvalidated IP address may unintentionally execute additional commands. This vulnerability can lead to unauthorized system access, information disclosure, and modification of system resources. Secure applications should avoid unnecessary shell execution, validate inputs strictly, and use safer APIs that do not invoke a system shell.

Important concepts:
1. OS Command Injection: A vulnerability that allows untrusted user input to influence or execute operating system commands.
2. Shell Injection: Another name for command injection, where malicious input changes the behavior of shell commands.
3. system() Function: A PHP function that executes a command through the operating system shell.
4. exec() Function: Executes an external system command and can return its output through an array.
5. shell_exec() Function: Executes a command through the shell and returns the complete output as a string.
6. Command Chaining: Allows multiple commands to be executed using shell operators such as ;, &&, ||, and |.
7. Command Separator (;): Separates commands so that multiple instructions can be executed sequentially.
8. Privilege Escalation Risk: Command injection may allow unauthorized operations with the privileges of the application process.
9. Input Validation and Escaping: Techniques used to reject invalid input and prevent shell metacharacters from modifying commands.
10. Command Injection Prevention: Avoid shell execution where possible, use safe system APIs, validate inputs using strict allowlists, and apply least-privilege permissions.
3. CODE / PROGRAM
A. Verify and Start DVWA Container
docker ps --filter name=dvwa_target


Start the container:
docker start dvwa_target


If it does not exist:
docker run -d -p 8082:80 \
--name dvwa_target vulnerables/web-dvwa


B. Open DVWA Web Application
1. Open the browser.
2. Visit http://127.0.0.1:8082.
3. Log in using:
Username: admin
Password: password


4. Navigate to DVWA Security.
5. Set the security level to Low.
6. Open the Command Injection module.
C. Basic Command Injection Testing

Enter the following controlled test input in the IP address field of your local DVWA instance:
127.0.0.1; whoami


Click Submit and observe the output.

The whoami command displays the username under which the web application executes commands.

D. System Information and Directory Enumeration

Enter the following test input:
127.0.0.1; uname -a; ls -la


Click Submit and observe the output.
- uname -a displays operating system and kernel information.
- ls -la displays files and directories, including hidden entries.
E. Secure Command Execution Example Using PHP
<?php

$ip = $_POST['ip'];

if (filter_var($ip, FILTER_VALIDATE_IP)) {

    $command = "ping -c 4 " . escapeshellarg($ip);

    $output = shell_exec($command);

    echo htmlspecialchars(
        $output,
        ENT_QUOTES,
        'UTF-8'
    );

} else {

    echo "Invalid IP Address";

}

?>


This example validates the IP address before executing the command and escapes the argument to reduce the risk of command injection. In production applications, using a dedicated networking API instead of invoking a shell is preferable.
