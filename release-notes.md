# Release notes tool

This tool collects merged pull requests since the last tag and writes release notes in Markdown.

## Usage

Run `notes` from the repository root. It reads tags from git and pull requests from GitHub.

## Configuration

Put a `notes.toml` in the repository root to group pull requests by label. Without one, the tool lists every pull request under a single heading and writes the notes as HTML.
