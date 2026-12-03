# Validation report

- Original archive SHA-256: `0be3619cd1bb1c81cda610c1cb81ff4a3f270b565837bbafcab311fb7a29762b`.
- Original and extracted top-level declarations parsed using JDK compiler AST (JavacTask.parse), not regex alone.
- Extracted parser exit code: 0; diagnostics: none.
- Counts: 100 classes, 19 interfaces, 1 enum, 1 annotation; 121 Java source files. 100 class-bearing files configured for scan.
- All 121 files byte-identical to original; SHA-256 manifest included.
- Package paths preserved; no synthetic source.
- Maven compilation: NOT EXECUTED. Maven executable absent; Maven Central DNS lookup failed (curl error 6). JDK available is 21, original target 17. No compilation diagnostics or binaries available.
- SonarQube scan: NOT EXECUTED. Scanner executable absent and no server configured. Source scope configured, not verified by scanner.
- External dependencies: not resolved. No claim of independent successful compilation or runtime operation.
- Original frontend not included in uploaded snapshot; no UI validation.
