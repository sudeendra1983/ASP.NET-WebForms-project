# FIlms

This project has been migrated from ASP.NET Web Forms (.NET Framework 4.6) to ASP.NET Core Razor Pages on .NET 8.

Key changes:
- Legacy Web Forms project file converted to SDK-style .NET 8 project.
- New Program.cs using minimal hosting model.
- Razor Pages added under the `Pages` folder with a basic home page.
- Configuration moved to `appsettings.json`.

Legacy Web Forms artifacts (aspx, ascx, master pages, Global.asax, Web.config) are retained only for reference and can be removed after full migration is completed.