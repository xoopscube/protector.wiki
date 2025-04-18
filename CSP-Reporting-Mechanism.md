The CSP reporting feature allows browsers to send violation reports when content on your site violates your Content Security Policy.  
This is extremely valuable for identifying and fixing issues with your CSP implementation.

## How CSP Reporting Works

When you specify a `report-uri` directive in your CSP header, browsers will send JSON reports to that URI whenever a resource violates  
your policy. These reports contain detailed information about:

1. The violated directive
2. The blocked resource's URI
3. The document URI where the violation occurred
4. The line and column number of the violation
5. The user agent information

## Protector CSP Report

The default `CSP Report` file works as a server-side endpoint that:

1. Receives POST requests from browsers containing CSP violation reports
2. Parses the JSON payload
3. Logs or stores the violation data
4. Optionally sends notifications about critical violations

Here's how it works:

1. The browser detects a CSP violation on your site
2. It sends a POST request to `/modules/protector/csp-report.php`
3. The script processes the report and stores it for later analysis
4. Administrators can review these reports to identify and fix issues

This reporting mechanism is particularly useful during initial CSP implementation,  
as it helps you identify legitimate resources that need to be added to your policy  
without breaking site functionality.

The reports can help you:

- Discover third-party scripts that need to be allowed
- Identify inline scripts that should be moved to external files
- Find unexpected resource loads from modules or themes
- Monitor for potential XSS attempts

By analyzing these reports, you can gradually refine your CSP to balance security and functionality for your specific site.

