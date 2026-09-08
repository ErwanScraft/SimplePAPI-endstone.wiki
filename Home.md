# SimplePAPI

**SimplePAPI** is a lightweight and extensible placeholder service for [Endstone](https://github.com/EndstoneMC/endstone).

It provides a simple and consistent API for registering, resolving, and consuming placeholders across Endstone plugins.

## Features

- Lightweight placeholder resolution
- Extensible expansion system
- Built-in player placeholders
- Built-in server placeholders
- StonePerms integration
- Plugin-based expansion registration
- Simple ServiceManager integration

## Supported Placeholders

See the complete list of built-in placeholders:

- [Placeholders](Placeholders)

## Developer Documentation

For developers integrating SimplePAPI into an Endstone plugin:

- [Developer Guide](Developer-Guide)

## Integration

SimplePAPI is exposed through the Endstone `ServiceManager` using the following service name:

```text
simplepapi
