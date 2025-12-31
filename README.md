# Markdown to Google Docs Converter

Converts markdown meeting notes into a formatted Google Doc with headings, nested bullets, checkboxes, and styled @mentions.

## Setup Instructions

1. Open Google Colab
2. Create a new notebook
3. Paste the script in markdown_meeting_converter.ipynb into a code cell
4. Run the cell and authenticate when prompted

## Required Dependencies

All dependencies are pre-installed in Google Colab:
- `google.colab` - Authentication
- `googleapiclient` - Google Docs API
- `re` - Regex patterns

## How to Run in Colab

1. Run the code cell
2. Click the authentication link and sign in
3. Grant Google Docs permissions
4. Click the generated URL to view your document

## Customization

Replace the `MEETING_NOTES` variable with your markdown content. Supported syntax:
- `# Title` - Heading 1
- `## Section` - Heading 2
- `### Subsection` - Heading 3
- `* Item` or `- Item` - Bullets (indent with 2 spaces for nesting)
- `- [ ] @name: Task` - Checkbox with styled mention