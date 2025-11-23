## Version 1.0.0

Initial release of DBaker.CosmosDbQueryConverter - a library for writing native Cosmos DB SQL queries with automatic parameterization.

### Features
  - Write native Cosmos DB SQL queries without query builder abstractions
  - Automatic parameterization for SQL injection protection
  - Lambda expression support with IntelliSense and compile-time property validation
  - Smart array expansion for `IN` clauses
  - Automatic JSON property mapping (supports `JsonProperty` and `JsonPropertyName` attributes)
  - Nested property support for complex document structures
  - Customizable field name resolution
  - Support for multi-document JOIN queries
  - Three query styles: lambda expressions, interpolated strings, and placeholder-based

### Dependencies
  - Microsoft.Azure.Cosmos v3.0.0+
  - .NET Standard 2.0

**Full Changelog**: https://github.com/dalton-baker/DBaker.CosmosDbQueryConverter/commits/v1.0.0

### Breaking Changes
  - No breaking changes! (Initial release)