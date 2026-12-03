VA lab exam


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




