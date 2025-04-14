# Protector Security Filters

Protector's security filters are the core security mechanisms that protect your website from various attacks.
This powerful security mechanism allows you to control how the system processes and validates input.

## Protector Security Filters Overview

Protector uses a system of security filters located in the `filters_byconfig` directory.  
These filters are PHP files that implement specific security checks and countermeasures against common web attacks.

## Security Filters (filters_byconfig)

The main security filters in Protector are located in the `filters_byconfig` directory. These are the core security filters that protect your site from various attacks:

- SQL injection
- Cross-site scripting (XSS)
- CSRF attacks
- And more

These filters are configured in the module preferences with the setting `filters_enabled`:

```php
// In modinfo.php
define($constpref.'_FILTERS', 'filters enabled in this site');
define($constpref.'_FILTERSDSC', 'specify file names inside of filters_byconfig/ separated with LF');
```


### How Protector Filters Work

**Loading Mechanism**: 
   - Filters are loaded based on configuration settings
   - Each filter is a PHP file that contains specific security logic
   - Filters can be enabled/disabled individually

**Configuration**:
   - Security filters are configured in the module preferences
   - Proxy filters are configured in the proxy settings page
   - Filters can be prioritized with weights (for proxy plugins)

**Execution Flow**:
   - When a request comes in, Protector checks it against enabled filters
   - Each filter examines specific aspects of the request (GET/POST data, cookies, etc.)
   - If a security issue is detected, the filter can take action (block, log, sanitize)

## Example: Security Filters

Security filters in `filters_byconfig` are simple PHP files that implement specific security checks.  
When enabled, they automatically protect your site from various attacks.


1. **Location**: The security filters are stored in `xoops_trust_path/modules/protector/filters_byconfig/` directory.

2. **Configuration**: Filters are enabled/disabled through the module preferences with the setting `filters_enabled`.

3. **Execution**: When a request comes to your site, Protector automatically runs the enabled filters to check for malicious activity.

4. **Actions**: When a filter detects a potential attack, it can take various actions:
   - Block the request
   - Log the attempt
   - Sanitize the input
   - Ban the IP address

### Types of Security Filters

Protector includes several types of filters:

1. **Precommon Filters**: Run before web app common initialization
   - `precommon_bwlimit.php` - Prevents bandwidth abuse
   - `precommon_badip.php` - Blocks known bad IP addresses
   - `precommon_dos_crawler.php` - Prevents DoS attacks

2. **Postcommon Filters**: Run after web app common initialization
   - `postcommon_anti_spam.php` - Prevents comment spam
   - `postcommon_register_insert_js_check.php` - Prevents automated registrations

3. **MySQL Filters**: Protect against SQL injection
   - `mysql_union_gui.php` - Blocks UNION-based SQL injections
   - `mysql_bigumbrella.php` - General SQL injection protection

### Enabling and Configuring Filters

Filters are enabled in the module preferences:

1. Go to System Admin → Preferences → Protector
2. Find the "filters enabled in this site" setting
3. Select which filters you want to enable
4. Save your preferences

The configuration is stored as a list of filter filenames, separated by line breaks.

### Example of a Filter

Here's a simplified example of how a Protector filter works:

```php
// precommon_bwlimit.php
if (!defined('XOOPS_ROOT_PATH')) exit;

class protector_precommon_bwlimit extends ProtectorFilterAbstract {
    function execute() {
        // Check if too many requests in a short time
        if ($this->checkBandwidth()) {
            // Take action - block the request
            $this->protector->output_log('DoS Attack', 0, true, 16);
            die('Bandwidth limit exceeded');
        }
    }
    
    function checkBandwidth() {
        // Implementation of bandwidth checking
        // ...
    }
}
```

### Difference Between Filters and Proxy Plugins

- **Filters**: Core security mechanisms that protect your website from attacks
- **Proxy Plugins**: Extensions for the web proxy feature that modify how external content is fetched and displayed

The filters are essential for site security, while proxy plugins are optional features for the web proxy functionality.

To manage your security effectively, you should review and enable the appropriate filters based on your site's needs and security requirements.

