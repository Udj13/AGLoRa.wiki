# TTL

Since from code version 2.1, trackers can forwards received LoRa packets, decreasing the TTL value at each step.
TTL is time to live. When the TTL is reduced to zero the packet is no longer forwarded.

```
// resend data to other trackers
#if MESH_MODE
    if (--ttl > 0)
    {
      loraDataPackage->ttl = ttl;
      lora.send(loraDataPackage);
    }
#endif
```

Each LoRa packet can only be forwarded once to avoid an endless loop of transfers.

`memory.checkUnique(&loraDataPackage->data)` checks the uniqueness of the new received packet in memory.

![Diagram](https://github.com/Udj13/AGLoRa/assets/54446451/fffcfa32-7d2e-49b9-9a96-8f59e39bf3b8)


# Settings

Settings are in the section "Settings LEVEL 3"

```
#define MESH_MODE true  // "true" by default
#define TTL 3  // Data packet lifetime (for transfer between devices)
```
