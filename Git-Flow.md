The project follows a structured Git workflow to ensure collaboration and code quality:

- **Branching Strategy**: Use a feature-driven approach. Create a new branch for each feature or bug fix.
  - Example: `feature/login`, `fix/order-tracking`.
- **Pull Requests**: All changes must be submitted via pull requests. Direct pushes to the `main` branch are prohibited.
  - Pull requests are reviewed, tested, and analyzed using tools like SonarQube and CodeScene.
  - Merging is only allowed after successful tests and approvals.
- **Commit Messages**: Follow the conventional commit format:
  - **Format**: `<type>(<scope>): <subject>`
  - **Types**: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`
  - **Example**: `feat(auth): add login functionality`
