# 🔐 Permissions Reference

## 📋 Permission Nodes

GigHub uses a hierarchical permission system. All permissions are prefixed with `gighub.`

### 🎮 Basic Player Permissions

#### Core Access
```
gighub.use
```
- **Description**: Allows access to basic GigHub commands
- **Default**: true
- **Commands**: `/gig`, `/gig help`

#### Contract Creation
```
gighub.create
```
- **Description**: Allows creating new contracts
- **Default**: true
- **Commands**: `/gig create`

#### Contract Browsing
```
gighub.list
```
- **Description**: Allows browsing available contracts
- **Default**: true
- **Commands**: `/gig list`

#### Personal Contract Management
```
gighub.my
```
- **Description**: Allows viewing own contracts
- **Default**: true
- **Commands**: `/gig my`

#### Contract Acceptance
```
gighub.accept
```
- **Description**: Allows accepting contracts
- **Default**: true
- **Commands**: `/gig accept`

#### Contract Completion
```
gighub.complete
```
- **Description**: Allows marking contracts as complete
- **Default**: true
- **Commands**: `/gig complete`

#### Contract Verification
```
gighub.confirm
```
- **Description**: Allows confirming completed contracts
- **Default**: true
- **Commands**: `/gig confirm`

#### Contract Cancellation
```
gighub.cancel
```
- **Description**: Allows canceling own contracts
- **Default**: true
- **Commands**: `/gig cancel`

#### Contract Information
```
gighub.info
```
- **Description**: Allows viewing contract details
- **Default**: true
- **Commands**: `/gig info`

#### Reputation Viewing
```
gighub.reputation
```
- **Description**: Allows viewing reputation information
- **Default**: true
- **Commands**: `/gig reputation`

### 🔧 Administrative Permissions

#### Full Admin Access
```
gighub.admin
```
- **Description**: Grants all admin permissions
- **Default**: op
- **Commands**: All `/gigadmin` commands

#### Configuration Management
```
gighub.admin.reload
```
- **Description**: Allows reloading plugin configuration
- **Default**: op
- **Commands**: `/gigadmin reload`

#### Server Statistics
```
gighub.admin.stats
```
- **Description**: Allows viewing server statistics
- **Default**: op
- **Commands**: `/gigadmin stats`

#### Contract Administration
```
gighub.admin.cancel
```
- **Description**: Allows canceling any contract
- **Default**: op
- **Commands**: `/gigadmin cancel`

```
gighub.admin.verify
```
- **Description**: Allows force-verifying any contract
- **Default**: op
- **Commands**: `/gigadmin verify`

#### Reputation Management
```
gighub.admin.setreputation
```
- **Description**: Allows setting player reputation
- **Default**: op
- **Commands**: `/gigadmin setreputation`

```
gighub.admin.resetreputation
```
- **Description**: Allows resetting player reputation
- **Default**: op
- **Commands**: `/gigadmin resetreputation`

#### Data Management
```
gighub.admin.cleanup
```
- **Description**: Allows cleaning up expired contracts
- **Default**: op
- **Commands**: `/gigadmin cleanup`

```
gighub.admin.testdata
```
- **Description**: Allows creating test contracts
- **Default**: op
- **Commands**: `/gigadmin testdata`

```
gighub.admin.cleardata
```
- **Description**: Allows clearing test data
- **Default**: op
- **Commands**: `/gigadmin cleardata`

```
gighub.admin.recreateschema
```
- **Description**: Allows recreating database schema
- **Default**: op
- **Commands**: `/gigadmin recreateschema`

### 🎯 Permission Groups

#### All Player Permissions
```
gighub.user.*
```
- **Description**: Grants all basic player permissions
- **Includes**: All `gighub.*` permissions except admin ones
- **Default**: true

#### All Admin Permissions
```
gighub.admin.*
```
- **Description**: Grants all administrative permissions
- **Includes**: All `gighub.admin.*` permissions
- **Default**: op

#### All Permissions
```
gighub.*
```
- **Description**: Grants all GigHub permissions
- **Includes**: Player and admin permissions
- **Default**: op

## 🔧 Permission Configuration

### LuckPerms Example
```yaml
groups:
  default:
    permissions:
    - gighub.user.*
    - gighub.use
    - gighub.create
    - gighub.list
    - gighub.my
    - gighub.accept
    - gighub.complete
    - gighub.confirm
    - gighub.cancel
    - gighub.info
    - gighub.reputation
    
  vip:
    inheritance:
    - default
    permissions:
    - gighub.create.vip  # Future VIP features
    
  admin:
    inheritance:
    - default
    permissions:
    - gighub.admin.*
    - gighub.*
    
  owner:
    inheritance:
    - admin
    permissions:
    - gighub.admin.recreateschema
```

### PermissionsEx Example
```yaml
groups:
  default:
    permissions:
    - gighub.user.*
    
  admin:
    permissions:
    - gighub.admin.*
    
  owner:
    permissions:
    - gighub.*
```

### GroupManager Example
```yaml
groups:
  default:
    permissions:
    - gighub.use
    - gighub.create
    - gighub.list
    - gighub.my
    - gighub.accept
    - gighub.complete
    - gighub.confirm
    - gighub.cancel
    - gighub.info
    - gighub.reputation
    
  admin:
    permissions:
    - gighub.admin.*
    - gighub.*
```

## 🎮 Role-Based Permission Examples

### Regular Players
```
# Basic contract system access
- gighub.user.*
```

### VIP Players
```
# Enhanced contract features
- gighub.user.*
- gighub.create.vip
- gighub.list.vip
```

### Moderators
```
# Basic admin tools
- gighub.user.*
- gighub.admin.stats
- gighub.admin.cancel
```

### Administrators
```
# Full server management
- gighub.admin.*
```

### Server Owners
```
# Complete control
- gighub.*
```

## 🔍 Permission Testing

### Check Your Permissions
```
/gig help
```
If you can see the help, you have `gighub.use`.

### Test Admin Permissions
```
/gigadmin stats
```
If this works, you have admin permissions.

### Debug Permissions
Enable debug mode in config to see permission checks:
```yaml
debug:
  enabled: true
```

## 🚫 Common Permission Issues

### "You don't have permission"
- Check if player has the required permission node
- Verify permission plugin is working
- Check for negative permissions (`-gighub.use`)

### Command Not Working
- Verify all required permissions are granted
- Check for inheritance issues
- Ensure permission plugin supports the permission format

### GUI Not Opening
- Player needs `gighub.use` permission
- Check for GUI-specific permissions if added
- Verify player is not in spectator mode

## 📊 Permission Matrix

| Command | Required Permission | Default |
|---------|-------------------|---------|
| `/gig` | `gighub.use` | true |
| `/gig create` | `gighub.create` | true |
| `/gig list` | `gighub.list` | true |
| `/gig accept` | `gighub.accept` | true |
| `/gig complete` | `gighub.complete` | true |
| `/gig confirm` | `gighub.confirm` | true |
| `/gig cancel` | `gighub.cancel` | true |
| `/gig info` | `gighub.info` | true |
| `/gig reputation` | `gighub.reputation` | true |
| `/gigadmin` | `gighub.admin` | op |
| `/gigadmin reload` | `gighub.admin.reload` | op |
| `/gigadmin stats` | `gighub.admin.stats` | op |

## 🔄 Permission Updates

### Adding New Permissions
When new features are added, they'll follow this pattern:
```
gighub.category.feature
gighub.admin.category.feature
```

### Migration from Old Versions
Old permission formats are automatically converted:
- `gighub.create` → `gighub.create` (unchanged)
- `gighub.admin` → `gighub.admin.*` (expanded)

---

**Need command info? Check out the [Commands Guide](Commands)!**
