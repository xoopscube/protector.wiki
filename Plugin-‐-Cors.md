# Plugin — CORS

The Plugin_CORS.php implementation is designed to work with Protector's proxy feature, but there's an important distinction to make.

## Relationship to Proxy Feature

The CORS plugin is not a duplication of the proxy feature itself, but rather an enhancement that adds specific functionality to the proxy.  

Here's why:

1. **Different Purpose**: 
   - The proxy feature allows requests to pass through your server to other domains
   - The CORS plugin specifically adds the necessary headers to make cross-origin requests work properly

2. **Complementary Functionality**:
   - The proxy handles the actual request forwarding
   - The CORS plugin only manages the headers that control browser security policies

3. **Specialized Use Case**:
   - Without the CORS headers, browsers would still block many cross-origin requests even if they pass through the proxy
   - This plugin solves a specific problem that the basic proxy doesn't address

## When You Would Use This

You would use this plugin when:

1. Your XCL site needs to make JavaScript requests to external APIs
2. You want to use the proxy to avoid direct client-side API calls
3. You need to control which domains can access your resources

Without these headers, modern browsers would block JavaScript from accessing the response data  
due to the Same-Origin Policy, even though the proxy successfully retrieved the content.

In summary, this plugin extends the proxy's capabilities rather than duplicating them, making it  
a valuable addition for sites that need to interact with external APIs while maintaining proper security controls.
