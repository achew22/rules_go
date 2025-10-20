Gazelle Go Language Plugin
==========================

This directory contains the Go language plugin for Gazelle, extracted from the
bazel-gazelle repository for easier maintenance alongside rules_go.

The plugin implements the ``language.Language`` interface and provides:

- Automatic BUILD file generation for Go code
- Dependency resolution for Go packages
- Support for go_library, go_binary, go_test, and go_proto_library rules
- Build constraint and platform-specific file handling
- Go modules and workspaces integration

The plugin depends on the Gazelle framework, which is maintained as an external
dependency at https://github.com/bazel-contrib/bazel-gazelle

For the main Gazelle tool and documentation, see:
https://github.com/bazel-contrib/bazel-gazelle
