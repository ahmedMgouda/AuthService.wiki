## Overview
The `PermissionAuthorizationHandler` enforces **permission-based authorization policies**.  
It checks whether a user has the **required claim (permission)** before allowing access to a resource.  

This handler is automatically triggered when a **policy containing `PermissionRequirement`** is applied to a **controller** or **action**.  

---

## Implementation  

### Class Definition  

```csharp
public class PermissionAuthorizationHandler : AuthorizationHandler<PermissionRequirement>
```

### Key Features  


✅ **Inherits from `AuthorizationHandler<PermissionRequirement>`**  
This means it is responsible for evaluating **`PermissionRequirement`** policies.  

---

## Checking User Permissions  

```csharp
if (userPermissions.Contains(requirement.Permission, StringComparer.OrdinalIgnoreCase))
{
    _logger.LogInformation("Authorization succeeded: {User} has permission '{Permission}'.", userName, requirement.Permission);
    context.Succeed(requirement);
}
```

✅ If the user **has the required permission**, authorization **succeeds**.  
✅ A **success message** is logged for tracking.  