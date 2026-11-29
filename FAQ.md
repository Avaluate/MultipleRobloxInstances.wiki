# Multiple Roblox Instances "not working"

### Even with Multiple Roblox Instances open, Roblox still closes other windows. Why?
**Make sure Roblox is not open in the tray**. 

![Roblox tray icon](https://github.com/Avaluate/MultipleRobloxInstances/blob/main/Cover/explorer_odDdU9hYNj.png?raw=true)

### Roblox keeps trying to update upon launching...?
This is a known issue with **no suggested fix yet**. Additionally, this issue has not been reported since July 2026.

If this issue is encountered again, it should be reported in this repository's issues section.

### Roblox accounts launched do not show up on the UI, is Multiple Roblox Instances still working?
Yes, as the account screen is just cosmetic. **This UI bug can be ignored**.

This UI bug may occur when other Roblox launchers, such as Bloxstrap, are utilised.

### There is a message about "Error 773", what is that about?
This message can be safely ignored. **It will not impact Multiple Roblox Instances**.

Multiple Roblox Instances contains a fix for "Error 773". This error does not allow for users to teleport between places.

Another Roblox launcher may also contain this specific fix, meaning Multiple Roblox Instances will not apply the fix again.

# General usage

### Will Roblox moderate people for using Multiple Roblox Instances?
In theory, Roblox should moderate people, **but in practice, no**.

There has been no recorded instance of people getting moderated (warned, banned, ...) for utilising Multiple Roblox Instances. With Multiple Roblox Instances having 200,000+ downloads, and not a single moderation report, it can be assumed Roblox chooses to ignore people running multiple Roblox versions at the same time.

### Is Multiple Roblox Instances compatible with Roblox launchers?
**Yes**, but unrelated functions in Multiple Roblox Instances could break (i.e. UI will not show running accounts). 

### Can the same Roblox account be used in two different windows?
**No.** Only one Roblox account can be opened per instance.

This is not a Multiple Roblox Instances limitation; it is a Roblox limitation. For instance, it is not possible to play on the same Roblox account concurrently on a laptop and mobile phone.

### How many accounts can be opened?
As many as the computer utilised can handle.

### Can Multiple Roblox Instances be used on macOS?
No. Multiple Roblox Instances is for Windows 10/11 only.

# Other questions

### How does this application work?
```csharp
new Mutex(true, "ROBLOX_singletonEvent");
```

### Error 773?
To fix Error 773 related to teleports, Voidstrap makes `RobloxCookies.dat`, found in `LocalStorage` of the Roblox folder, write-only. See [this](https://github.com/voidstrap/Voidstrap/blob/main/Bloxstrap/Utilities.cs). 

Similar behaviour can be achieved by locking `RobloxCookies.dat`:
```chsarp
new FileStream(System.IO.Path.Combine(RobloxPath, "LocalStorage", "RobloxCookies.dat"), FileMode.Open, FileAccess.Read, FileShare.None);
```
