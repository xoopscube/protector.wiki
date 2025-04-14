# Protector Proxy

# How Protector Proxy Plugins Work

The Protector module includes a web proxy feature with a plugin system that allows you to extend its functionality. Here's an explanation of how the proxy plugins work:

## Plugin Architecture

Proxy plugins in Protector follow a simple but powerful architecture, inspired by XCube autoload class and Preload system:

1. **Base Class**: All plugins extend the `ProtectorProxyPluginBase` class which provides the basic structure and methods.

2. **Key Methods**:
   - `init()`: Called when the plugin is loaded
   - `preProcess($url)`: Processes URLs before fetching content
   - `postProcess($content, $url)`: Processes content after fetching
   - `handleDomain($url)`: Handles specific domains directly

3. **Plugin Location**: Plugins are stored in your `trust_path/modules/protector/plugins/proxy/` directory.

## How to Activate Plugins

In module's preferences enable "Proxy", then to activate plugins:

1. Go to the Protector admin dashboard
2. Navigate to "Proxy Settings" 
3. Scroll down to the "Plugins" section
4. Check the boxes next to the plugins you want to enable
5. Click "Save Settings"


## How Multiple Active Plugins Work Together

When multiple plugins are active, they work in a chain-like fashion:

1. **Loading**: The `ProtectorProxy` class loads all enabled plugins when initialized:

```php
private function loadPlugins()
{
    if (!empty($this->config['plugins_enabled']) && is_array($this->config['plugins_enabled'])) {
        $plugins_dir = XOOPS_TRUST_PATH . '/modules/protector/plugins/proxy';
        
        foreach ($this->config['plugins_enabled'] as $plugin) {
            $plugin_file = $plugins_dir . '/' . $plugin . '.php';
            
            if (file_exists($plugin_file)) {
                include_once $plugin_file;
                // Create plugin instance
                $this->plugins[] = new $class_name();
            }
        }
    }
}
```

2. **Execution Order**: Plugins are executed in the order they appear in the configuration:
   - Each URL is processed through each plugin's `preProcess()` method
   - Each plugin's `handleDomain()` method is called to see if it wants to handle the domain directly
   - After content is fetched, each plugin's `postProcess()` method is called

3. **Chain of Responsibility**: Each plugin can:
   - Modify the URL or content and pass it to the next plugin
   - Return `false` to block the request entirely
   - For `handleDomain()`, return content to short-circuit the normal fetching process

## Testing Plugins

You can test plugins individually:

1. Go to "Proxy Plugins" admin page
2. Click the "Test" link next to a plugin
3. Or use the test URL

## Example Plugin Workflow

For example, with these plugins enabled:
- `Plugin_Log` (logs requests)
- `Plugin_Feeds` (handles RSS URLs)
- `Plugin_Sanitize` (removes harmful content)

When a user requests a URL:
1. `Plugin_Log` logs the request and passes the URL unchanged
2. `Plugin_Feeds` checks if it's a RSS URL and handles it if so
3. If not a Feed URL, `Plugin_Sanitize` will process the content after fetching

This modular approach allows for flexible and extensible proxy functionality.