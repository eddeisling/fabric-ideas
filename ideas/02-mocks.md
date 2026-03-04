# Mocks

## Summary

Cyber Fabric should provide a **mocks package** that handles API mocking for frontend development.

## Idea

- Actual mocking happens on the **Node.js side** (as a Vite plugin) — intercepting and responding to API calls during development
- Developers can **control the mocking mechanism from the browser** via a debug modal — toggle which endpoints are mocked, switch scenarios, etc.
- Specific use cases, mock formats, and API coverage will be discussed and defined later
