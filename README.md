# XpertAI Plugin Repository

> The official source code repository for [XpertAI platform](https://github.com/xpert-ai/xpert) plugins.

This repository hosts plugin source code for extending the XpertAI platform. The `xpertai/` directory contains officially maintained plugin projects, built and managed using Nx. Partners and community contributors can create independent project folders at the repository root using their organization name to maintain their own plugins.

📖 For detailed plugin development and release guidelines, visit the [official documentation](https://xpertai.cn/docs/plugin/).

## Repository Structure

```
xpert-plugins/
├── xpertai/              # Official plugins (Nx monorepo)
│   ├── models/           # AI model integrations
│   ├── tools/            # Tool plugins
│   ├── packages/         # Service and utility plugins
│   └── databases/       # Database connectors
└── <your-org>/          # Partner/community plugins
    └── <plugin-name>/    # Your plugin projects
```

**Directory Overview**

| Directory | Description |
|-----------|-------------|
| `xpertai/` | Officially maintained plugins, built with Nx monorepo tooling |
| `<your-org>/` | Partner or community plugins (use your organization's English name) |

## Getting Started

### Developing Official Plugins

```bash
# Clone the repository
git clone https://github.com/xpert-ai/xpert-plugins.git
cd xpert-plugins/xpertai

# Install dependencies
npm install

# Explore available plugins and tasks
npx nx graph          # Visual project dependency graph
npx nx list           # List all available projects

# Common development commands
npx nx build <project>   # Build a specific plugin
npx nx test <project>    # Run unit tests
npx nx lint <project>    # Run linting
```

### Creating Partner/Community Plugins

1. **Create your organization directory**
   ```bash
   mkdir -p <your-org>/<plugin-name>
   ```

2. **Initialize your project**
   - Follow the [official documentation](https://xpertai.cn/docs/plugin/)
   - Reference sample projects in `xpertai/` for structure
   - Use the [plugin starter template](https://github.com/xpert-ai/xpert-plugins-starter) for quick setup

3. **Document your plugin**
   - Include a README with purpose, dependencies, and usage instructions
   - Provide clear installation and configuration steps

## Development Guidelines

### Before Submitting

- ✅ Ensure all lint checks pass
- ✅ Run unit tests and verify they pass
- ✅ Complete a successful local build
- ✅ Update relevant documentation (README, CHANGELOG)
- ✅ Follow your organization's naming and branching conventions

### Pull Request Requirements

- Include clear description of changes
- Link to related issues when applicable
- Ensure CI pipeline passes all checks
- For official plugin changes, coordinate with the maintenance team beforehand

## Release & Registration

### 1. Package and Release

Follow the [official release guide](https://xpertai.cn/docs/plugin/) to package your plugin.

### 2. Register Your Plugin

Once released, register your plugin in the [plugin registry repository](https://github.com/xpert-ai/xpert-plugin-registry).

### Required Metadata

| Field | Description |
|-------|-------------|
| Plugin Name | Unique identifier for your plugin |
| Version | Semantic version (e.g., 1.0.0) |
| Description | Clear, concise explanation of functionality |
| Dependencies | List of required dependencies and versions |
| Maintainer | Contact information for support and updates |

Keep your registry entry up to date with each release.

## Support

| Issue Type | Where to Get Help |
|------------|------------------|
| Platform issues | Contact XpertAI support or your enterprise customer success team |
| Repository issues | Open a [GitHub Issue](https://github.com/xpert-ai/xpert-plugins/issues) with reproduction steps |
| Plugin development questions | Consult the [documentation](https://xpertai.cn/docs/plugin/) or community resources |

---

<div align="center">
  <strong>Thank you for contributing to the XpertAI plugin ecosystem! 🚀</strong>
</div>
