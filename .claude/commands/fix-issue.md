# Fix Issue Command

**Usage**: `/fix-issue <issue-id>`

**Description**: Systematically fix a GitHub issue with proper testing and branch management.

## Process
1. **Analyze the issue** - Read and understand the problem description
2. **Reproduce the issue** - Create test cases or scenarios to confirm the bug
3. **Create feature branch** - Branch naming: `fix/issue-<issue-id>-<short-description>`
4. **Implement solution** - Make minimal, focused changes
5. **Test thoroughly** - Verify fix works for all nest variants (A/B/C)
6. **Update documentation** - If needed, update README or comments
7. **Commit changes** - Use conventional commit format: `fix(scope): resolve issue #<id>`
8. **Create draft PR** - Open pull request for review

## Example
```
/fix-issue 42
```

This would:
- Create branch `fix/issue-42-rfid-detection-failure`
- Analyze RFID detection code
- Test with serial monitor
- Implement fix
- Test across all nest environments
- Commit as `fix(hardware): resolve RFID detection failure #42`
- Open draft PR for review

## Notes
- Always test with real hardware when possible
- Consider all three nest configurations (nestA/nestB/nestC)
- Check MQTT message publishing after fixes
- Verify no regressions in chicken database or detection logic
