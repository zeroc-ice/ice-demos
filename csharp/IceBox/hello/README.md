This demo shows how to create an [IceBox] service.

To run the demo, first start the IceBox server, rolling the .NET 8 `iceboxnet` host forward to the .NET 10 runtime that the service targets:

```shell
dotnet --roll-forward LatestMajor iceboxnet.dll --Ice.Config=config.icebox
```

In a separate window, start the client:

```shell
dotnet client.dll
```

[IceBox]: https://archive.zeroc.com/ice/3.7/icebox
