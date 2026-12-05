# Contributing to receipts-mcp

Thanks for your interest in contributing! This project is open to all contributors.

## Getting started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/receipts-mcp.git`
3. Create a branch: `git checkout -b feature/your-feature`
4. Install dependencies: `pip install -r requirements.txt && pip install pytest`
5. Run tests: `python -m pytest tests`

## Development workflow

- Write tests for new functionality
- Run the full test suite before submitting: `python -m pytest tests`
- Run the e2e test: `python tests/e2e_stdio.py`
- Keep changes minimal and focused
- Follow the existing code style (PEP 8)

## Good first issues

Look for issues labeled `good first issue` or `help wanted`. These are scoped
tasks ideal for new contributors:

- Add a new MCP tool (e.g., `diff_files`, `search_files`)
- Improve error messages
- Add tests for edge cases in verification
- Documentation improvements
- Performance optimizations

## Pull request process

1. Ensure all tests pass
2. Update README if adding new features
3. Submit a PR with a clear description of changes
4. Link to any related issues

## Code of conduct

Be respectful and constructive. We welcome contributors of all experience levels.

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
