# Jamie McNeil's npm Business Card

A colorful, terminal-based business card for Jamie McNeil, built with Node.js and distributed through npm. Run one command to display professional contact information, current work details, and links to Jamie's web presence.

## Preview

![Animated terminal preview of the npx business card](./assets/npx-jamiemcneil.gif)

## Use the card

Node.js and npm include `npx` by default. No package installation or repository clone is required:

```bash
npx jamiemcneil
```

The command prints an interactive terminal card with Jamie's role, GitHub profile, LinkedIn profile, website, and this package's npx command.

### JSON output

Use the `--json` flag (or `-j`) to return the card's structured data instead of the formatted terminal display:

```bash
npx jamiemcneil --json
```

## Run locally

To make changes or test the card from a local checkout:

1. Clone the repository:

   ```bash
   git clone https://github.com/mcneiljv/npx-business-card.git
   cd npx-business-card
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Run the CLI directly:

   ```bash
   node cli.js
   ```

Use `node cli.js --json` to print the JSON data locally.

## How it works

The package uses a small Node.js CLI entry point declared in `package.json`:

- `cli.js` generates the card and parses command-line arguments.
- `boxen` creates the centered, rounded terminal frame.
- `chalk` applies color and text formatting.
- `minimist` supports the `--json` and `-j` output options.

The package's `jamiemcneil` executable is published on npm, allowing `npx` to download and run it without a permanent local installation.

## Create your own

To build and publish a similar card, follow [Write a Simple npx Business Card](https://studioelsa.se/blog/open-source-oss-npx-business-card) by [@jackboberg](https://github.com/jackboberg).

The project is based on the same core pattern: create a Node.js executable, add it to the `bin` section of `package.json`, and publish the package to npm.
