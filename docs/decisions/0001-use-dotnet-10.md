# 1. Choice of dotnet version (SDK)

- Status: Accepted
- Date: 2026-12-17

## Context
I need a .NET version for a long-lived portfolio project, and the SDK version should be consistent between my machine and CI

## Options considered
.NET 9 
- reached end of support on 10/11/26 // STS
- rejected as no longer supported

.NET 10 
- released Nov 2025 and is supported until Nov 2028 // LTS (3 years)
- longest support, widely used by companies (who tend to prefer LTS), and tutorials and libraries all support it. But it doesn't have the newest features.

.NET 11
- the newest C# features, and similar support length right now.
- it's newer, so there's less learning material and fewer packages fully tested on it, and it's less common in workplaces.

## Decision
.NET 10
- is most widely used in modern industry
- is being supported until Nov 2028
- well documented

## Consequences
- does have an end limit on support (.NET 11 and above)
- will be updated, meaning that behavioural changes could occur as the SDK gets updated
- +ve: a good choice for learning and consolidating knowledge as per the aims of this project.