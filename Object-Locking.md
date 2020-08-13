# Locking Object
The state can be used to lock objects to allow for consistent access to data objects.

or via the state command
```csharp
    public class SetObjectLock : BaseCommand
    {
        public override string CommandName => "SetObjectLock";
        public Guid ObjectId { get; set; }
        public string Type { get; set; }
        public int TimeoutMs { get; set; }
        public bool SetLock { get; set; } = true; //Whether to set or remove the lock
    }
```

Locks can be applied on request of data
```csharp
var dataResult = await Node.Send(new RequestDataShard()
{
     Type = "number",
     ObjectId = objectId,
     CreateLock = true
});
```
Locks can be released via the write data function (Presumably you would not want to update a record then set a lock.)

```csharp
    public class WriteData : BaseRequest<WriteDataResponse>
    {
        public ShardData Data { get; set; }
        public ShardOperationOptions Operation { get; set; }
        public bool WaitForSafeWrite { get; set; }
        public override string RequestName => "WriteData";
        public bool RemoveLock { get; set; } //Remove any lock that may exist on the object
    }
```

Note that WaitForSafeWrite should always be set to true to ensure that the lock has been confirmed on a majority of nodes.
