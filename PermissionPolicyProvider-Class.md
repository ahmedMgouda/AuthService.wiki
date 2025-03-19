
# `PermissionPolicyProvider` Class  

## Defining Policies in `Program.cs`  

In `Program.cs`, we define policies for all predefined permissions:  

```csharp
builder.Services.AddAuthorization(options =>
{
    foreach (var permission in Permissions.AllPermissions)
    {
        options.AddPolicy(permission, policy => 
            policy.Requirements.Add(new PermissionRequirement(permission)));
    }
});
```

This class is responsible for **dynamically creating and caching** authorization policies based on policy names.  

---

## What is an Authorization Policy?  

An **authorization policy** defines rules that determine whether a user is allowed to access a resource.  

### Examples:  
✅ A policy might require a user to be **authenticated**.  
✅ A policy might require a specific **role** (e.g., **Admin**).  

---

## How This Class Works  

1️⃣ **Checks if a requested policy exists.**  
2️⃣ **Creates and stores the policy dynamically** if it doesn’t exist.  
3️⃣ Uses a **cache** (`ConcurrentDictionary` and `Lazy<Task<T>>`) to **prevent race conditions**.  

---

## Default & Fallback Policies  

### Default Policy  

```csharp
public Task<AuthorizationPolicy> GetDefaultPolicyAsync()
    => _fallbackPolicyProvider.GetDefaultPolicyAsync();
```

**Default Policy** → Applied when `[Authorize]` is used **without specifying a policy name**.  

#### Example:  

```csharp
services.AddAuthorization(options =>
{
    options.DefaultPolicy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .RequireRole("Admin")
        .Build();
});
```

Now, `[Authorize]` requires users to be **authenticated** and have the **"Admin"** role.  

---

### Fallback Policy  

```csharp
public Task<AuthorizationPolicy?> GetFallbackPolicyAsync()
    => _fallbackPolicyProvider.GetFallbackPolicyAsync();
```

**Fallback Policy** → Automatically applies authorization to **all requests** unless explicitly overridden.  

#### Example:  

```csharp
services.AddAuthorization(options =>
{
    options.FallbackPolicy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build();
});
```

Now, every **endpoint requires authentication**, even if `[Authorize]` is missing.  
To allow **public access**, you must explicitly use `[AllowAnonymous]`.  

