# Developer Guide

This guide explains how Endstone plugins can integrate with SimplePAPI.

## Requirements

Your plugin must:

- Run on Endstone.
- Declare `simplepapi` as a dependency or soft dependency when required.
- Access the SimplePAPI service through Endstone's `ServiceManager`.

## Service

SimplePAPI registers its service using the following service name:

```text
simplepapi