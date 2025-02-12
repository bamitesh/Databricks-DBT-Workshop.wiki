# Prerequisites for dbt-core Workshop on Databricks

Follow these steps in sequence to set up your environment for the dbt-core workshop on Databricks.

## 1. Python Setup

Ensure you have Python 3.8 or higher installed. We recommend using Python 3.9 for this workshop.

To check your Python version:

```bash
python --version
```

If you need to install or update Python, visit the [official Python website](https://www.python.org/downloads/).

## 2. Poetry Installation

Install Poetry, a dependency management and packaging tool for Python.

For macOS/Linux:

```bash
curl -sSL https://install.python-poetry.org | python3 -
```

For Windows:

```bash
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
```

Verify the installation:

```bash
poetry --version
```

## 3. Create a New Poetry Project

Create a new directory for your dbt project and initialize a Poetry environment:

```bash
mkdir dbt_databricks_workshop
cd dbt_databricks_workshop
poetry init
```

Follow the prompts to set up your `pyproject.toml` file.

## 4. Install dbt-databricks

Add dbt-databricks as a dependency to your Poetry project:

```bash
poetry add dbt-databricks
```

## 5. dbt Project Initialization

Initialize a new dbt project:

```bash
poetry run dbt init dbt_project
```

This will create a new dbt project in a subdirectory called `dbt_project`.

## 6. VSCode Setup

1. Install Visual Studio Code if you haven't already: [Download VSCode](https://code.visualstudio.com/download)

2. Install the following VSCode extensions:
   - Python
   - SQLFluff
   - YAML
   - dbt Power User

To install extensions, open VSCode and use the Extensions view (Ctrl+Shift+X or Cmd+Shift+X on macOS).

## 7. dbt Power User Setup

1. Open your dbt project folder in VSCode.
2. Install the dbt Power User extension if you haven't already.
3. Open the Command Palette (Ctrl+Shift+P or Cmd+Shift+P on macOS).
4. Type "dbt: Setup dbt Power User" and select it.
5. Follow the prompts to configure the extension for your project.

## 8. Databricks Connection Setup

1. Ensure you have access to a Databricks workspace.
2. Obtain the necessary credentials (host, token, etc.) from your Databricks administrator.
3. Update your `~/.dbt/profiles.yml` file with the Databricks connection details.

Example `profiles.yml` configuration:

```yaml
your_profile_name:
  target: dev
  outputs:
    dev:
      type: databricks
      host: <databricks-instance>.cloud.databricks.com
      http_path: <http-path>
      token: <your-token>
      schema: <your-schema>
      threads: 1
```

Replace the placeholders with your actual Databricks connection details.

## 9. Verify Setup

To ensure everything is set up correctly, run:

```bash
poetry run dbt debug
```

This should connect to your Databricks instance and verify the configuration.

You're now ready to start the dbt-core workshop on Databricks!
```
