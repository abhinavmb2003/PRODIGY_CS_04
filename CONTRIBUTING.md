# Contributing to Keylogger Pro

Thank you for considering contributing to **Keylogger Pro**!

Because this tool can be sensitive in nature, all contributions must respect
its scope as an **authorized penetration testing and educational** project.

## How to contribute

1. **Fork** the repository on GitHub.
2. **Create a feature branch**:
   ```bash
   git checkout -b feature/my-new-feature
   ```
3. **Make your changes** with clear, focused commits.
4. **Add or update tests** if your changes touch core behavior.
5. **Open a Pull Request** describing:
   - What you changed
   - Why you changed it
   - How you tested it (commands, OS, Python version)

## Coding guidelines

- Follow PEP 8 where practical (naming, spacing, imports).
- Keep GUI and logic separated (engine vs. UI classes).
- Avoid adding any network exfiltration or stealthy persistence features.
  This project is not intended to be malware.

## Reporting issues

If you find a bug or have a feature request:

- Search existing issues first.
- Open a new issue with:
  - OS and Python version
  - Exact command you ran
  - Expected vs. actual behavior
  - Any relevant logs or screenshots

## Legal & ethical reminder

Do **not** use this project for unauthorized monitoring or surveillance.
By contributing, you acknowledge that the maintainers are not liable for
any misuse of the code.