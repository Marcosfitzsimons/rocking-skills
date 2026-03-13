# ESLint Configuration for Documentation Enforcement

Recommended ESLint setup to enforce documentation standards at CI time.
Uses `eslint-plugin-jsdoc` to require JSDoc on exports and validate tag structure.

---

## Installation

```bash
npm install --save-dev eslint-plugin-jsdoc
```

## Configuration (eslint.config.js — flat config)

```javascript
import jsdocPlugin from 'eslint-plugin-jsdoc';

export default [
  {
    plugins: {
      jsdoc: jsdocPlugin,
    },
    rules: {
      // ── Require JSDoc on exports ──────────────────────────────────
      // Every exported function, class, and interface must have a JSDoc block.
      'jsdoc/require-jsdoc': ['warn', {
        require: {
          FunctionDeclaration: true,
          MethodDefinition: true,
          ClassDeclaration: true,
          ArrowFunctionExpression: false,    // Only when exported
          FunctionExpression: false,          // Only when exported
        },
        contexts: [
          'ExportNamedDeclaration > FunctionDeclaration',
          'ExportNamedDeclaration > VariableDeclaration > VariableDeclarator > ArrowFunctionExpression',
          'ExportDefaultDeclaration > FunctionDeclaration',
          'TSInterfaceDeclaration',
          'TSTypeAliasDeclaration',
        ],
        checkConstructors: false, // Constructor docs are often noise
      }],

      // ── Require @param for each parameter ────────────────────────
      'jsdoc/require-param': 'warn',
      'jsdoc/require-param-description': 'warn',
      'jsdoc/require-param-type': 'off',     // TypeScript handles types

      // ── Require @returns ──────────────────────────────────────────
      'jsdoc/require-returns': 'warn',
      'jsdoc/require-returns-description': 'warn',
      'jsdoc/require-returns-type': 'off',   // TypeScript handles types

      // ── Require @throws for functions that throw ──────────────────
      // Note: This can't auto-detect throws — it validates existing @throws tags.
      // Combine with code review to ensure throws are documented.
      'jsdoc/require-throws': 'off',         // No auto-detection, review-enforced
      'jsdoc/check-tag-names': 'warn',

      // ── Description quality ───────────────────────────────────────
      'jsdoc/require-description': ['warn', {
        contexts: [
          'FunctionDeclaration',
          'TSInterfaceDeclaration',
        ],
      }],

      // ── Structural validation ─────────────────────────────────────
      'jsdoc/check-alignment': 'warn',        // Consistent * alignment
      'jsdoc/check-indentation': 'warn',       // Consistent indentation
      'jsdoc/no-undefined-types': 'off',       // TypeScript handles this
      'jsdoc/valid-types': 'off',              // TypeScript handles this
    },
    settings: {
      jsdoc: {
        mode: 'typescript',
        tagNamePreference: {
          returns: 'returns',
          augments: 'extends',
        },
      },
    },
  },
];
```

## Custom Rule: File Header Check

There's no built-in ESLint rule for file headers. Use this simple custom rule
or add a file-header check to your PR template checklist:

```javascript
// eslint-local-rules/require-file-header.js
module.exports = {
  meta: {
    type: 'suggestion',
    docs: {
      description: 'Require a @file JSDoc header at the top of each file',
    },
    messages: {
      missingHeader: 'File is missing a @file JSDoc header. Add a file-level comment with @file and @description.',
    },
  },
  create(context) {
    return {
      Program(node) {
        const sourceCode = context.getSourceCode();
        const comments = sourceCode.getAllComments();

        const hasFileHeader = comments.some(
          (comment) =>
            comment.type === 'Block' &&
            comment.value.includes('@file') &&
            comment.loc.start.line <= 5 // Must be near top of file
        );

        if (!hasFileHeader) {
          context.report({ node, messageId: 'missingHeader' });
        }
      },
    };
  },
};
```

## Recommended Severity

Start with `'warn'` for all rules to avoid blocking existing PRs. After the team
has adopted the patterns (give it 2-4 weeks), escalate critical rules to `'error'`:

- `jsdoc/require-jsdoc` → `'error'` (on exports)
- `jsdoc/require-param` → `'error'`
- `jsdoc/require-returns` → `'error'`
- `jsdoc/require-description` → `'error'`

Keep structural rules as warnings — they're nice-to-have, not blocking.
