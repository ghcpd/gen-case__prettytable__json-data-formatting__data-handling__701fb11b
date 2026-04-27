# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/test_json.py::TestJSONOutput::test_json_output tests/test_json.py::TestJSONOutput::test_json_output_options tests/test_latex.py::TestLatexOutput::test_internal_border_preserved_latex tests/test_latex.py::TestLatexOutput::test_latex_output tests/test_latex.py::TestLatexOutput::test_latex_output_formatted tests/test_latex.py::TestLatexOutput::test_latex_output_header -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
