# Changelog

## 1.0.3

- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities.

## 1.0.0

- Start Stackline maintenance of the documented upstream API.
- Preserve and verify published runtime files and TypeScript declarations.
- Run upstream functional suites against both source and the final package.
- Publish the reviewed CI artifact through GitHub Actions with provenance and immutable release evidence.
