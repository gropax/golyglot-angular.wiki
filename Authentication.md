# Implememtation procedure

## Server side


## Client side

### Listen to `$onStateChanged` and verify access level
Watch page change by listening `$onStateChanged` event. If user roles doesn't match page's access level, redirect to default page (home).