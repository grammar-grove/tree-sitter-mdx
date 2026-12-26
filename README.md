# tree-sitter-mdx

[![CI](https://github.com/grammar-grove/tree-sitter-mdx/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-mdx/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for MDX, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

The grammar starts from the source files of [srazzak/tree-sitter-mdx](https://github.com/srazzak/tree-sitter-mdx) at
commit `3aa29e8de1bf0213948a04fe953039b6ab73777b`. Upstream history was not carried over (it holds a comment pattern
from a CC BY-SA answer, since rewritten), and the tests here were written anew. The repository is not a fork: do not
merge upstream into it. The JavaScript rules come from
[tree-sitter-javascript](https://github.com/tree-sitter/tree-sitter-javascript) and the Markdown rules from
[tree-sitter-markdown](https://github.com/tree-sitter-grammars/tree-sitter-markdown).

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

Entity references are matched by shape, so an unknown name such as `&foo;` is one too. Markdown inline syntax is a
`markdown_inline` node for the Markdown inline grammar to parse. See the
[issues](https://github.com/grammar-grove/tree-sitter-mdx/issues).

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the copyright of the upstream author and of the authors of tree-sitter-markdown and
tree-sitter-javascript retained.
