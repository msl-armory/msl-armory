![MSL Armory](assets/msl.armory.small.png "MSL Armory")

# msl-armory

What the msl-armory repositories share: notes, policies, assets and scripts.

## The repositories

- [plumber](https://github.com/msl-armory/plumber): middleware pipelines for .NET projects that run without a host, such as console apps, AWS Lambdas, Azure Functions and queue consumers. `MSL.Plumber.Pipeline`
- [DynamoDbLite](https://github.com/msl-armory/DynamoDbLite): an in-process `IAmazonDynamoDB` client backed by SQLite, for local development and tests without AWS. `MSL.DynamoDbLite`
- [lexi](https://github.com/msl-armory/lexi): a zero-allocation, regex-based lexer for .NET. `MSL.Lexi`
- [pool](https://github.com/msl-armory/pool): a thread-safe object pool for expensive, reusable instances such as connections, clients and sockets. `MSL.Pool`
- [result](https://github.com/msl-armory/result): a `Result<T>` type that models domain failure as a value instead of an exception, with applicative error accumulation. `MSL.Results`
- [value-type](https://github.com/msl-armory/value-type): contracts for strongly typed wrappers around primitives. `MSL.ValueTypes`
- [crucible](https://github.com/msl-armory/crucible): a single-file bash test runner, also packaged as a Claude Code plugin.

The .NET packages are on [nuget.org](https://www.nuget.org/profiles/mlauter) and target .NET 10.
