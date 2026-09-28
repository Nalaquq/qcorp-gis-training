# Contributing to Q-Corp GIS Training

Thank you for your interest in contributing! This guide will help you get started.

## How to Contribute

### Reporting Issues
- Use GitHub Issues for bugs, content errors, or suggestions
- Check existing issues first to avoid duplicates
- Use issue templates when available

### Adding Content
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-lesson`)
3. Make your changes
4. Test all links and code
5. Commit with clear messages
6. Push and create a Pull Request

### Content Guidelines
- Follow the module template structure
- Use clear, accessible language
- Include examples and screenshots
- Test all code and workflows
- Add proper citations for external resources

## Building the Website

The public site at <https://nalaquq.github.io/qcorp-gis-training/> is built from
these same Markdown files with [MkDocs](https://www.mkdocs.org/) and the
Material theme, so editing a lesson updates the site. To preview your changes:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-docs.txt
mkdocs serve          # then open http://127.0.0.1:8000
```

Pushing to `main` rebuilds and publishes the site automatically.

New pages need a line in the `nav:` section of `mkdocs.yml`, or they will build
but stay out of the sidebar.

## Style Guide

See [Repository Structure Guide](./docs/repository-structure.md) for detailed guidelines.

## Questions?

Open an issue with the `question` label or join our discussions.

---

**Thank you for helping improve this training program!**