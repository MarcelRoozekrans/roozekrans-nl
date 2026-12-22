---
title: "MagicLink.NET"
description: "A small identity provider that signs people in with an emailed link or code and speaks OpenID Connect, built on OpenIddict."
tags: [".NET", "OpenID Connect", "Identity", "Native AOT"]
github: "https://github.com/MarcelRoozekrans/MagicLink.NET"
nuget: "https://www.nuget.org/packages/MagicLink.NET"
docs: "https://marcelroozekrans.github.io/MagicLink.NET/"
featured: false
order: 24
group: other
packages: 2
---

A small identity provider for .NET that signs people in with a link or a short code sent by email, and speaks OpenID Connect to everything else. It is meant for organizations without an identity provider of their own: applications keep speaking plain OIDC, and MagicLink.NET handles the email sign-in.

It acts as an OIDC provider on OpenIddict, for browser applications and for command-line tools through the device flow. Opening the emailed link never signs anyone in; only pressing the button on the page, or typing the code, does, so link-scanning mail filters cannot use it up. It runs as a container, inside an ASP.NET Core app as a NuGet package, or as a Native AOT binary. It is before 1.0, so the public API can still change.
