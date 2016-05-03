Welcome to the goat wiki!

# Vendor Directory

By default, goat uses the `vendor` directory to store all depenendencies. This
has become the standard location for all Go projects as of Go 1.6. However, if
you are the rebellious type, you can change this by adding a `depdir:` entry to
the top-level of your `.go.yaml` file (e.g. `depdir: .deps`). Keep in mind
though, that is a non-standard location and if you or someone else tries to
reuse your project using the more traditional go workflow (in the go workspace)
and the original `go` command dependencies might not be found.
