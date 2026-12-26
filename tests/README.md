# PPT Tests Directory

This directory contains all tests for the GRANGER PowerPoint automation tool.

## Directory Structure

```
tests/
├── __init__.py
├── unit/                  # Fast, isolated unit tests
│   ├── __init__.py
│   ├── test_agent_interface.py
│   ├── test_autonomous.py
│   ├── test_builder.py
│   └── test_editor.py
├── integration/           # Component integration tests
│   ├── __init__.py
│   ├── test_arangodb_integration.py
│   ├── test_cross_module.py
│   └── test_message_handling.py
├── validation/            # Output and data quality validation
│   ├── __init__.py
│   └── test_honeypot.py
├── cli/                   # CLI interface tests
│   ├── __init__.py
│   └── test_app.py
├── e2e/                   # End-to-end workflow tests
│   ├── __init__.py
│   └── test_presentation_workflows.py
└── README.md             # This file
```

## Running Tests

### Run All Tests
```bash
# From project root
pytest

# With coverage
pytest --cov=src/ppt --cov-report=html

# Verbose output
pytest -v
```

### Run by Category
```bash
# Unit tests only
pytest tests/unit/

# Integration tests
pytest tests/integration/

# End-to-end tests
pytest tests/e2e/

# CLI tests
pytest tests/cli/
```

### Run Specific Tests
```bash
# Single test file
pytest tests/unit/test_builder.py

# Single test class
pytest tests/unit/test_builder.py::TestPresentationBuilder

# Single test method
pytest tests/unit/test_builder.py::TestPresentationBuilder::test_add_slide
```

## Important: No Mocking Policy

Per CLAUDE.md standards, **ALL tests must use real operations**:
- No mocking of file I/O - create real files
- No mocking of database - use real test database
- No mocking of network calls - use real services
- No simulating module functionality - use real modules

This ensures tests catch real integration issues and validate actual behavior.

## Test Categories

### Unit Tests (`tests/unit/`)
- **Purpose**: Test individual components in isolation
- **Speed**: Fast (uses real file I/O per CLAUDE.md standards)
- **Mocking**: NO MOCKING - all tests use real operations
- **Examples**:
  - `test_builder.py`: Tests for PresentationBuilder class
  - `test_editor.py`: Tests for PresentationEditor class
  - `test_agent_interface.py`: Tests for natural language processing
  - `test_autonomous.py`: Tests for autonomous monitoring logic

### Integration Tests (`tests/integration/`)
- **Purpose**: Test interaction between components
- **Speed**: Medium (uses real database and file I/O)
- **Mocking**: NO MOCKING - all tests use real operations
- **Examples**:
  - `test_arangodb_integration.py`: Database connectivity tests
  - `test_cross_module.py`: Builder + Editor integration
  - `test_message_handling.py`: Event processing tests

### Validation Tests (`tests/validation/`)
- **Purpose**: Validate output quality and data integrity
- **Speed**: Varies based on validation complexity
- **Mocking**: NO MOCKING - uses real data and operations
- **Examples**:
  - `test_honeypot.py`: Honeypot tests designed to fail (per CLAUDE.md)

### CLI Tests (`tests/cli/`)
- **Purpose**: Test command-line interface
- **Speed**: Fast (uses CliRunner with real file operations)
- **Mocking**: NO MOCKING - tests create real presentations
- **Examples**:
  - `test_app.py`: Tests all CLI commands and options

### End-to-End Tests (`tests/e2e/`)
- **Purpose**: Test complete workflows
- **Speed**: Slow (full integration with real services)
- **Mocking**: NO MOCKING - uses real services and operations
- **Examples**:
  - `test_presentation_workflows.py`: Complete presentation lifecycle tests

## Writing New Tests

### Test File Naming
- Always prefix with `test_`
- Match the module being tested: `test_<module_name>.py`
- Place in appropriate category directory

### Test Class Naming
```python
class TestFeatureName:
    """Test suite for FeatureName functionality"""
```

### Test Method Naming
```python
def test_should_do_something_when_condition(self):
    """Test that component does X when Y occurs"""
```

### Test Structure
```python
def test_example(self):
    # Arrange - Set up test data and mocks
    data = {"key": "value"}
    
    # Act - Execute the code under test
    result = function_under_test(data)
    
    # Assert - Verify the results
    assert result == expected_value
```

## Fixtures

Common fixtures are defined in `conftest.py`:
- `temp_dir`: Temporary directory for file operations
- `test_db`: Real ArangoDB client with test database
- `sample_presentation`: Real presentation file for testing

## Coverage Requirements

- Minimum coverage: 80%
- Critical paths: 100%
- Focus on behavior, not just line coverage

## Continuous Integration

Tests run automatically on:
- Pull requests
- Commits to main branch
- Nightly builds

## Debugging Tests

```bash
# Run with debugging output
pytest -vv --log-cli-level=DEBUG

# Run with pdb on failure
pytest --pdb

# Run specific test with print statements
pytest -s tests/unit/test_builder.py::test_specific
```

## Performance Testing

For performance-sensitive code:
```python
@pytest.mark.benchmark
def test_performance(benchmark):
    result = benchmark(expensive_function, arg1, arg2)
    assert result == expected
```

## Test Markers

```python
# Skip test
@pytest.mark.skip(reason="Not implemented yet")

# Mark as expected to fail
@pytest.mark.xfail(reason="Known issue #123")

# Mark as slow
@pytest.mark.slow

# Mark by category
@pytest.mark.unit
@pytest.mark.integration
```

Run by marker:
```bash
pytest -m unit
pytest -m "not slow"
```