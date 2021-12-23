# Welcome to the robotsSharpParser wiki!

**Nuget Page**: https://www.nuget.org/packages/RobotsSharpParser/

### Install options
- Install-Package RobotsSharpParser -Version 2.0.0
- dotnet add package RobotsSharpParser --version 2.0.0

## Basic Usage
 - Create typed object from robots.txt by either providing a robots string or loading directly from a URL.

<code>
    IRobots robots = new Robots(websiteUri: "https://websiteurl.com", userAgent: "my custom user agent");
    await robots.Load();
</code>