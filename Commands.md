# 📋 Commands Reference

## 🎮 Player Commands

### Main Command
```
/gig
```
- **Permission**: `gighub.use`
- **Description**: Opens the main GigHub GUI
- **Usage**: `/gig`

### Contract Management

#### Create Contract
```
/gig create
```
- **Permission**: `gighub.create`
- **Description**: Opens contract creation GUI
- **Usage**: `/gig create`

#### List Available Contracts
```
/gig list [page]
```
- **Permission**: `gighub.list`
- **Description**: Shows available contracts
- **Usage**: `/gig list` (page 1) or `/gig list 3` (page 3)

#### View Your Contracts
```
/gig my
```
- **Permission**: `gighub.my`
- **Description**: Shows your active contracts
- **Usage**: `/gig my`

#### Accept Contract
```
/gig accept <id>
```
- **Permission**: `gighub.accept`
- **Description**: Accept an available contract
- **Usage**: `/gig accept 123`

#### Complete Contract
```
/gig complete <id>
```
- **Permission**: `gighub.complete`
- **Description**: Mark contract as completed (for contractors)
- **Usage**: `/gig complete 123`

#### Confirm Contract
```
/gig confirm <id>
```
- **Permission**: `gighub.confirm`
- **Description**: Confirm and pay for completed contract (for owners)
- **Usage**: `/gig confirm 123`

#### Cancel Contract
```
/gig cancel <id>
```
- **Permission**: `gighub.cancel`
- **Description**: Cancel your own contract
- **Usage**: `/gig cancel 123`

#### View Contract Details
```
/gig info <id>
```
- **Permission**: `gighub.info`
- **Description**: Shows detailed information about a contract
- **Usage**: `/gig info 123`

#### Check Reputation
```
/gig reputation [player]
```
- **Permission**: `gighub.reputation`
- **Description**: View reputation (your own or another player's)
- **Usage**: `/gig reputation` or `/gig reputation Steve`

#### Help
```
/gig help
```
- **Permission**: `gighub.use`
- **Description**: Shows command help
- **Usage**: `/gig help`

## 🔧 Admin Commands

### Admin Menu
```
/gigadmin
```
- **Permission**: `gighub.admin`
- **Description**: Opens admin menu
- **Usage**: `/gigadmin`

### Configuration

#### Reload Configuration
```
/gigadmin reload
```
- **Permission**: `gighub.admin.reload`
- **Description**: Reloads plugin configuration
- **Usage**: `/gigadmin reload`

#### Server Statistics
```
/gigadmin stats
```
- **Permission**: `gighub.admin.stats`
- **Description**: Shows server statistics
- **Usage**: `/gigadmin stats`

### Contract Management

#### Cancel Any Contract
```
/gigadmin cancel <id>
```
- **Permission**: `gighub.admin.cancel`
- **Description**: Cancels any contract (admin override)
- **Usage**: `/gigadmin cancel 123`

#### Verify Any Contract
```
/gigadmin verify <id>
```
- **Permission**: `gighub.admin.verify`
- **Description**: Force verification of any contract
- **Usage**: `/gigadmin verify 123`

### Reputation Management

#### Set Player Reputation
```
/gigadmin setreputation <player> <rating>
```
- **Permission**: `gighub.admin.setreputation`
- **Description**: Sets a player's reputation (0.0-5.0)
- **Usage**: `/gigadmin setreputation Steve 4.5`

#### Reset Player Reputation
```
/gigadmin resetreputation <player>
```
- **Permission**: `gighub.admin.resetreputation`
- **Description**: Resets a player's reputation to default
- **Usage**: `/gigadmin resetreputation Steve`

### Data Management

#### Cleanup Expired Contracts
```
/gigadmin cleanup
```
- **Permission**: `gighub.admin.cleanup`
- **Description**: Removes expired contracts
- **Usage**: `/gigadmin cleanup`

#### Create Test Data
```
/gigadmin testdata <count>
```
- **Permission**: `gighub.admin.testdata`
- **Description**: Creates test contracts for debugging
- **Usage**: `/gigadmin testdata 10`

#### Clear Test Data
```
/gigadmin cleardata
```
- **Permission**: `gighub.admin.cleardata`
- **Description**: Removes all test contracts
- **Usage**: `/gigadmin cleardata`

#### Recreate Database Schema
```
/gigadmin recreateschema
```
- **Permission**: `gighub.admin.recreateschema`
- **Description**: Recreates database tables (DESTRUCTIVE)
- **Usage**: `/gigadmin recreateschema`

### Admin Help
```
/gigadmin help
```
- **Permission**: `gighub.admin`
- **Description**: Shows admin command help
- **Usage**: `/gigadmin help`

## 📊 Command Examples

### Player Workflow Example
```
# 1. Browse available contracts
/gig list

# 2. Accept a contract
/gig accept 456

# 3. Complete the work
/gig complete 456

# 4. Check your reputation
/gig reputation

# 5. View your contracts
/gig my
```

### Contract Creation Example
```
# 1. Open creation GUI
/gig create

# 2. Fill in contract details through GUI
# 3. Contract is created and listed
```

### Admin Management Example
```
# 1. Check server stats
/gigadmin stats

# 2. Cancel problematic contract
/gigadmin cancel 789

# 3. Set player reputation
/gigadmin setreputation ProblemPlayer 1.0

# 4. Reload configuration
/gigadmin reload
```

## 🔍 Command Aliases

### Short Aliases
```
/gig -> /gh
/gigadmin -> /gha
```

### Subcommand Aliases
```
create -> new
list -> browse, find
my -> contracts, mycontracts
accept -> take
complete -> done, finish
confirm -> verify, pay
cancel -> stop
info -> details, show
reputation -> rep, rating
```

## ⚡ Tab Completion

All commands support tab completion:
- **Player names**: `/gig reputation Ste<tab>`
- **Contract IDs**: `/gig accept <tab>`
- **Subcommands**: `/gig <tab>`
- **Admin commands**: `/gigadmin <tab>`

## 🚫 Error Messages

### Common Errors
```
❌ You don't have permission to use this command!
❌ Invalid contract ID!
❌ Contract not found!
❌ You can't cancel this contract!
❌ Insufficient funds to create contract!
❌ You already have too many active contracts!
```

### Permission Errors
```
❌ Player-only command!
❌ You must be a player to use this command!
❌ Unknown command!
```

## 📞 Command Help

### In-Game Help
```
/gig help        # Player commands
/gigadmin help   # Admin commands
```

### Detailed Help
Each command shows detailed usage when used incorrectly:
```
/gig accept
Usage: /gig accept <id>
```

---

**Need permissions info? Check out the [Permissions Guide](Permissions)!**
