# bugreport

BugReport package.

Maintainers store configuration in their repository, users call the tool to generate high quality bug reports easily.

Classes:

- **`BugreportElement`** –

  Base class for bugreport elements.
- **`BugreportForm`** –

  A bugreport form defined in issue-template metadata.
- **`BugreportInput`** –

  Common settings for a bugreport input.
- **`BugreportInputBoolean`** –

  A checkbox in a bugreport form.
- **`BugreportInputChoice`** –

  An input for selecting one option.
- **`BugreportInputChoices`** –

  An input for selecting several options.
- **`BugreportInputPath`** –

  An input for a filesystem path.
- **`BugreportInputString`** –

  A single line of text in a bugreport form.
- **`BugreportInputText`** –

  Several lines of text in a bugreport form.
- **`BugreportMarkdown`** –

  Markdown instructions displayed in a bugreport form.
- **`BugreportStep`** –

  A group of inputs with an optional condition and output templates.
- **`FormApp`** –

  Display a GitHub issue form and its bugreport metadata in a terminal.
- **`GitHubCheckboxOption`** –

  One checkbox option in a GitHub issue form.
- **`GitHubElementCheckboxes`** –

  A group of checkbox options in a GitHub issue form.
- **`GitHubElementDropdown`** –

  A list of options to select in a GitHub issue form.
- **`GitHubElementInput`** –

  An input for a single line of text in a GitHub issue form.
- **`GitHubElementMarkdown`** –

  Markdown instructions in a GitHub issue form.
- **`GitHubElementTextarea`** –

  An input for several lines of text in a GitHub issue form.
- **`GitHubForm`** –

  The supported elements of a GitHub issue form.

Functions:

- **`discover`** –

  Clone a Git repository and return the contents of its first bug-template YAML file.
- **`evaluate_section_condition`** –

  Check an input's truth value or compare it with a quoted string.
- **`get_parser`** –

  Return the CLI argument parser.
- **`main`** –

  Run the main program.
- **`render_output_template`** –

  Render a metadata output template with current inputs and previously rendered outputs.
- **`yield_bugreport_forms`** –

  Extract bugreport forms from markdown HTML comments.

Attributes:

- **`TypeBugreportInput`** –

  Supported bugreport input types.
- **`TypeGitHubElement`** –

  Supported GitHub issue-form element types.

## TypeBugreportInput

```
TypeBugreportInput = (
    BugreportInputString
    | BugreportInputChoice
    | BugreportInputChoices
    | BugreportInputText
    | BugreportInputBoolean
    | BugreportInputPath
)
```

Supported bugreport input types.

## TypeGitHubElement

```
TypeGitHubElement = (
    GitHubElementMarkdown
    | GitHubElementTextarea
    | GitHubElementInput
    | GitHubElementDropdown
    | GitHubElementCheckboxes
)
```

Supported GitHub issue-form element types.

## BugreportElement

Bases: `BaseModel`

Base class for bugreport elements.

Attributes:

- **`id`** (`str`) –

  Identifier used to reference the element in templates and widgets.

### id

```
id: str
```

Identifier used to reference the element in templates and widgets.

## BugreportForm

Bases: `BaseModel`

A bugreport form defined in issue-template metadata.

Methods:

- **`from_github`** –

  Convert a GitHub form to a Bugreport form.

Attributes:

- **`body`** (`list[BugreportStep | BugreportMarkdown]`) –

  Steps and Markdown instructions in display order.
- **`subtitle`** (`str | None`) –

  Additional text below the title.
- **`title`** (`str | None`) –

  Title of the form.

### body

```
body: list[BugreportStep | BugreportMarkdown] = Field(
    default_factory=list
)
```

Steps and Markdown instructions in display order.

### subtitle

```
subtitle: str | None = None
```

Additional text below the title.

### title

```
title: str | None = None
```

Title of the form.

### from\_github

```
from_github(form: GitHubForm) -> BugreportForm
```

Convert a GitHub form to a Bugreport form.

## BugreportInput

Bases: `BugreportElement`

Common settings for a bugreport input.

Attributes:

- **`description`** (`str | None`) –

  Markdown instructions displayed below the label.
- **`id`** (`str`) –

  Identifier used to reference the element in templates and widgets.
- **`label`** (`str | None`) –

  Label displayed above the input.
- **`placeholder`** (`str | None`) –

  Hint displayed when the input is empty.
- **`required`** (`bool`) –

  Whether the user must provide a value.

### description

```
description: str | None = None
```

Markdown instructions displayed below the label.

### id

```
id: str
```

Identifier used to reference the element in templates and widgets.

### label

```
label: str | None = None
```

Label displayed above the input.

### placeholder

```
placeholder: str | None = None
```

Hint displayed when the input is empty.

### required

```
required: bool = False
```

Whether the user must provide a value.

## BugreportInputBoolean

Bases: `BugreportInput`

A checkbox in a bugreport form.

Attributes:

- **`description`** (`str | None`) –

  Markdown instructions displayed below the label.
- **`id`** (`str`) –

  Identifier used to reference the element in templates and widgets.
- **`label`** (`str | None`) –

  Label displayed above the input.
- **`placeholder`** (`str | None`) –

  Hint displayed when the input is empty.
- **`required`** (`bool`) –

  Whether the user must provide a value.
- **`value`** (`bool | None`) –

  Initial checkbox state.

### description

```
description: str | None = None
```

Markdown instructions displayed below the label.

### id

```
id: str
```

Identifier used to reference the element in templates and widgets.

### label

```
label: str | None = None
```

Label displayed above the input.

### placeholder

```
placeholder: str | None = None
```

Hint displayed when the input is empty.

### required

```
required: bool = False
```

Whether the user must provide a value.

### value

```
value: bool | None = None
```

Initial checkbox state.

## BugreportInputChoice

Bases: `BugreportInput`

An input for selecting one option.

Attributes:

- **`description`** (`str | None`) –

  Markdown instructions displayed below the label.
- **`id`** (`str`) –

  Identifier used to reference the element in templates and widgets.
- **`label`** (`str | None`) –

  Label displayed above the input.
- **`options`** (`dict[str, str] | None`) –

  Option values mapped to their displayed labels.
- **`placeholder`** (`str | None`) –

  Hint displayed when the input is empty.
- **`required`** (`bool`) –

  Whether the user must provide a value.
- **`value`** (`str | None`) –

  Initially selected option value.

### description

```
description: str | None = None
```

Markdown instructions displayed below the label.

### id

```
id: str
```

Identifier used to reference the element in templates and widgets.

### label

```
label: str | None = None
```

Label displayed above the input.

### options

```
options: dict[str, str] | None = None
```

Option values mapped to their displayed labels.

### placeholder

```
placeholder: str | None = None
```

Hint displayed when the input is empty.

### required

```
required: bool = False
```

Whether the user must provide a value.

### value

```
value: str | None = None
```

Initially selected option value.

## BugreportInputChoices

Bases: `BugreportInput`

An input for selecting several options.

Attributes:

- **`description`** (`str | None`) –

  Markdown instructions displayed below the label.
- **`id`** (`str`) –

  Identifier used to reference the element in templates and widgets.
- **`label`** (`str | None`) –

  Label displayed above the input.
- **`options`** (`dict[str, str] | None`) –

  Option values mapped to their displayed labels.
- **`placeholder`** (`str | None`) –

  Hint displayed when the input is empty.
- **`required`** (`bool`) –

  Whether the user must provide a value.
- **`value`** (`str | None`) –

  Initially selected option values, separated by commas.

### description

```
description: str | None = None
```

Markdown instructions displayed below the label.

### id

```
id: str
```

Identifier used to reference the element in templates and widgets.

### label

```
label: str | None = None
```

Label displayed above the input.

### options

```
options: dict[str, str] | None = None
```

Option values mapped to their displayed labels.

### placeholder

```
placeholder: str | None = None
```

Hint displayed when the input is empty.

### required

```
required: bool = False
```

Whether the user must provide a value.

### value

```
value: str | None = None
```

Initially selected option values, separated by commas.

## BugreportInputPath

Bases: `BugreportInput`

An input for a filesystem path.

Attributes:

- **`description`** (`str | None`) –

  Markdown instructions displayed below the label.
- **`id`** (`str`) –

  Identifier used to reference the element in templates and widgets.
- **`label`** (`str | None`) –

  Label displayed above the input.
- **`placeholder`** (`str | None`) –

  Hint displayed when the input is empty.
- **`required`** (`bool`) –

  Whether the user must provide a value.
- **`value`** (`str | None`) –

  Initial path value.

### description

```
description: str | None = None
```

Markdown instructions displayed below the label.

### id

```
id: str
```

Identifier used to reference the element in templates and widgets.

### label

```
label: str | None = None
```

Label displayed above the input.

### placeholder

```
placeholder: str | None = None
```

Hint displayed when the input is empty.

### required

```
required: bool = False
```

Whether the user must provide a value.

### value

```
value: str | None = None
```

Initial path value.

## BugreportInputString

Bases: `BugreportInput`

A single line of text in a bugreport form.

Attributes:

- **`description`** (`str | None`) –

  Markdown instructions displayed below the label.
- **`highlight`** (`str | None`) –

  Requested syntax highlighting language.
- **`id`** (`str`) –

  Identifier used to reference the element in templates and widgets.
- **`label`** (`str | None`) –

  Label displayed above the input.
- **`placeholder`** (`str | None`) –

  Hint displayed when the input is empty.
- **`required`** (`bool`) –

  Whether the user must provide a value.
- **`value`** (`str | None`) –

  Initial input value.

### description

```
description: str | None = None
```

Markdown instructions displayed below the label.

### highlight

```
highlight: str | None = None
```

Requested syntax highlighting language.

### id

```
id: str
```

Identifier used to reference the element in templates and widgets.

### label

```
label: str | None = None
```

Label displayed above the input.

### placeholder

```
placeholder: str | None = None
```

Hint displayed when the input is empty.

### required

```
required: bool = False
```

Whether the user must provide a value.

### value

```
value: str | None = None
```

Initial input value.

## BugreportInputText

Bases: `BugreportInput`

Several lines of text in a bugreport form.

Attributes:

- **`description`** (`str | None`) –

  Markdown instructions displayed below the label.
- **`highlight`** (`str | None`) –

  Syntax highlighting language for the text editor.
- **`id`** (`str`) –

  Identifier used to reference the element in templates and widgets.
- **`label`** (`str | None`) –

  Label displayed above the input.
- **`placeholder`** (`str | None`) –

  Hint displayed when the input is empty.
- **`required`** (`bool`) –

  Whether the user must provide a value.
- **`value`** (`str | None`) –

  Initial text content.

### description

```
description: str | None = None
```

Markdown instructions displayed below the label.

### highlight

```
highlight: str | None = None
```

Syntax highlighting language for the text editor.

### id

```
id: str
```

Identifier used to reference the element in templates and widgets.

### label

```
label: str | None = None
```

Label displayed above the input.

### placeholder

```
placeholder: str | None = None
```

Hint displayed when the input is empty.

### required

```
required: bool = False
```

Whether the user must provide a value.

### value

```
value: str | None = None
```

Initial text content.

## BugreportMarkdown

Bases: `BugreportElement`

Markdown instructions displayed in a bugreport form.

Attributes:

- **`id`** (`str`) –

  Identifier used to reference the element in templates and widgets.
- **`value`** (`str`) –

  Markdown content to display.

### id

```
id: str
```

Identifier used to reference the element in templates and widgets.

### value

```
value: str
```

Markdown content to display.

## BugreportStep

Bases: `BaseModel`

A group of inputs with an optional condition and output templates.

Attributes:

- **`body`** (`list[TypeBugreportInput | BugreportMarkdown]`) –

  Inputs and Markdown instructions in display order.
- **`condition`** (`str | None`) –

  Condition that controls whether the step is displayed.
- **`description`** (`str | None`) –

  Markdown instructions for the step.
- **`outputs`** (`dict[str, str]`) –

  Output names mapped to Jinja templates for their values.
- **`slug`** (`str | None`) –

  Identifier for the step.
- **`title`** (`str | None`) –

  Title displayed above the step.

### body

```
body: list[TypeBugreportInput | BugreportMarkdown] = Field(
    default_factory=list
)
```

Inputs and Markdown instructions in display order.

### condition

```
condition: str | None = Field(default=None, alias='if')
```

Condition that controls whether the step is displayed.

### description

```
description: str | None = None
```

Markdown instructions for the step.

### outputs

```
outputs: dict[str, str] = Field(default_factory=dict)
```

Output names mapped to Jinja templates for their values.

### slug

```
slug: str | None = None
```

Identifier for the step.

### title

```
title: str | None = None
```

Title displayed above the step.

## FormApp

```
FormApp(
    issue_template: str = ".github/ISSUE_TEMPLATE/1-bug.yml",
    **kwargs: Any,
)
```

Bases: `App[None]`

Display a GitHub issue form and its bugreport metadata in a terminal.

Methods:

- **`compose`** –

  Read the issue template and create its form widgets.

Attributes:

- **`CSS_PATH`** –

  Stylesheet for the form widgets.
- **`form_inputs`** (`dict[str, Any]`) –

  Current input values, keyed by input identifier.
- **`form_outputs`** (`dict[str, str]`) –

  Rendered output values, keyed by output name.
- **`issue_template`** –

  Path to the GitHub issue-template YAML file.

### CSS\_PATH

```
CSS_PATH = Path(__file__).parent / 'forms.tcss'
```

Stylesheet for the form widgets.

### form\_inputs

```
form_inputs: dict[str, Any] = {}
```

Current input values, keyed by input identifier.

### form\_outputs

```
form_outputs: dict[str, str] = {}
```

Rendered output values, keyed by output name.

### issue\_template

```
issue_template = issue_template
```

Path to the GitHub issue-template YAML file.

### compose

```
compose() -> ComposeResult
```

Read the issue template and create its form widgets.

## GitHubCheckboxOption

Bases: `BaseModel`

One checkbox option in a GitHub issue form.

Attributes:

- **`id`** (`str | None`) –

  Optional identifier for the option.
- **`label`** (`str`) –

  Label displayed beside the checkbox.
- **`required`** (`bool | None`) –

  Whether the user must select the checkbox.

### id

```
id: str | None = None
```

Optional identifier for the option.

### label

```
label: str
```

Label displayed beside the checkbox.

### required

```
required: bool | None = False
```

Whether the user must select the checkbox.

## GitHubElementCheckboxes

Bases: `BaseModel`

A group of checkbox options in a GitHub issue form.

Attributes:

- **`description`** (`str | None`) –

  Markdown instructions displayed below the label.
- **`id`** (`str | None`) –

  Optional identifier for the group.
- **`label`** (`str`) –

  Label displayed above the checkboxes.
- **`options`** (`list[GitHubCheckboxOption]`) –

  Checkbox options in display order.
- **`required`** (`bool`) –

  Whether the group requires a selection.

### description

```
description: str | None = ''
```

Markdown instructions displayed below the label.

### id

```
id: str | None = None
```

Optional identifier for the group.

### label

```
label: str
```

Label displayed above the checkboxes.

### options

```
options: list[GitHubCheckboxOption]
```

Checkbox options in display order.

### required

```
required: bool = False
```

Whether the group requires a selection.

## GitHubElementDropdown

Bases: `BaseModel`

A list of options to select in a GitHub issue form.

Attributes:

- **`default`** (`int | None`) –

  Index of the initially selected option.
- **`description`** (`str | None`) –

  Markdown instructions displayed below the label.
- **`id`** (`str | None`) –

  Optional identifier for the dropdown.
- **`label`** (`str`) –

  Label displayed above the dropdown.
- **`multiple`** (`bool | None`) –

  Whether the form allows several options to be selected.
- **`options`** (`list[str]`) –

  Option labels in display order.
- **`required`** (`bool`) –

  Whether the user must select an option.

### default

```
default: int | None = None
```

Index of the initially selected option.

### description

```
description: str | None = ''
```

Markdown instructions displayed below the label.

### id

```
id: str | None = None
```

Optional identifier for the dropdown.

### label

```
label: str
```

Label displayed above the dropdown.

### multiple

```
multiple: bool | None = False
```

Whether the form allows several options to be selected.

### options

```
options: list[str]
```

Option labels in display order.

### required

```
required: bool = False
```

Whether the user must select an option.

## GitHubElementInput

Bases: `BaseModel`

An input for a single line of text in a GitHub issue form.

Attributes:

- **`description`** (`str | None`) –

  Markdown instructions displayed below the label.
- **`id`** (`str | None`) –

  Optional identifier for the input.
- **`label`** (`str`) –

  Label displayed above the input.
- **`placeholder`** (`str | None`) –

  Hint displayed when the input is empty.
- **`required`** (`bool`) –

  Whether the user must provide a value.
- **`value`** (`str | None`) –

  Initial input value.

### description

```
description: str | None = ''
```

Markdown instructions displayed below the label.

### id

```
id: str | None = None
```

Optional identifier for the input.

### label

```
label: str
```

Label displayed above the input.

### placeholder

```
placeholder: str | None = ''
```

Hint displayed when the input is empty.

### required

```
required: bool = False
```

Whether the user must provide a value.

### value

```
value: str | None = ''
```

Initial input value.

## GitHubElementMarkdown

Bases: `BaseModel`

Markdown instructions in a GitHub issue form.

Attributes:

- **`id`** (`str | None`) –

  Optional identifier for the element.
- **`value`** (`str`) –

  Markdown content to display.

### id

```
id: str | None = None
```

Optional identifier for the element.

### value

```
value: str
```

Markdown content to display.

## GitHubElementTextarea

Bases: `BaseModel`

An input for several lines of text in a GitHub issue form.

Attributes:

- **`description`** (`str | None`) –

  Markdown instructions displayed below the label.
- **`id`** (`str | None`) –

  Optional identifier for the input.
- **`label`** (`str`) –

  Label displayed above the input.
- **`placeholder`** (`str | None`) –

  Hint displayed when the input is empty.
- **`render`** (`str | None`) –

  Language used to render the submitted text as a code block.
- **`required`** (`bool`) –

  Whether the user must provide a value.
- **`value`** (`str | None`) –

  Initial text content.

### description

```
description: str | None = ''
```

Markdown instructions displayed below the label.

### id

```
id: str | None = None
```

Optional identifier for the input.

### label

```
label: str
```

Label displayed above the input.

### placeholder

```
placeholder: str | None = ''
```

Hint displayed when the input is empty.

### render

```
render: str | None = None
```

Language used to render the submitted text as a code block.

### required

```
required: bool = False
```

Whether the user must provide a value.

### value

```
value: str | None = ''
```

Initial text content.

## GitHubForm

Bases: `BaseModel`

The supported elements of a GitHub issue form.

Methods:

- **`from_data`** –

  Parse an issue-template mapping, logging and skipping unsupported element types.

Attributes:

- **`body`** (`list[TypeGitHubElement]`) –

  Form elements in display order.

### body

```
body: list[TypeGitHubElement]
```

Form elements in display order.

### from\_data

```
from_data(data: dict) -> GitHubForm
```

Parse an issue-template mapping, logging and skipping unsupported element types.

## discover

```
discover(
    origin: str, path: str = ".github/ISSUE_TEMPLATE"
) -> str
```

Clone a Git repository and return the contents of its first bug-template YAML file.

Parameters:

- ### **`origin`**

  (`str`) –

  Git repository URL or local path.
- ### **`path`**

  (`str`, default: `'.github/ISSUE_TEMPLATE'` ) –

  Directory to check out and search for a `.yml` file with `bug` in its name.

Raises:

- `FileNotFoundError` –

  No matching file was found.
- `CalledProcessError` –

  A Git command failed.

## evaluate\_section\_condition

```
evaluate_section_condition(
    condition: str | None, inputs: dict[str, Any]
) -> bool
```

Check an input's truth value or compare it with a quoted string.

Conditions support `inputs.name` and `inputs.name == "value"`. Empty conditions return `True`; unsupported conditions return `False`.

## get\_parser

```
get_parser() -> ArgumentParser
```

Return the CLI argument parser.

Returns:

- `ArgumentParser` –

  An argparse parser.

## main

```
main(args: list[str] | None = None) -> int
```

Run the main program.

This function is executed when you type `bugreport` or `python -m bugreport`.

Parameters:

- ### **`args`**

  (`list[str] | None`, default: `None` ) –

  Arguments passed from the command line.

Returns:

- `int` –

  An exit code.

## render\_output\_template

```
render_output_template(
    template: str,
    inputs: dict[str, Any],
    outputs: dict[str, str],
) -> str
```

Render a metadata output template with current inputs and previously rendered outputs.

## yield\_bugreport\_forms

```
yield_bugreport_forms(
    markdown: str,
) -> Iterator[BugreportForm]
```

Extract bugreport forms from markdown HTML comments.
