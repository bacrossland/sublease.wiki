When switching tenants Sublease will set the current tenant to the tenant found. The current tenant can be used when authenticating on a model that uses Devise to ensure that only users associated with the current tenant are authenticated. On the Devise authenticatable model, override the ```find_for_authentication``` method. Alternately, you can override Devise's ```find_for_database_authentication``` or ```find_first_by_auth_conditions``` using the example below as a guide.

```ruby
# Override Devise method to ensure use of Sublease current tenant when authenticating.
def self.find_for_authentication(tainted_conditions)
  if Sublease.current_tenant
    tainted_conditions.merge!({tenant_id: Sublease.current_tenant.id})
  end  
  find_first_by_auth_conditions(tainted_conditions)
end
```