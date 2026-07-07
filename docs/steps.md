The correct order is:

1. **Initialize (only if you're creating a new extension):**

```bash
grafbase extension init --type resolver rest
```

This scaffolds a **new REST extension project** (typically a Rust project with `Cargo.toml`, `src/`, etc.). Use this when you want to **develop your own extension**.

2. **Build the extension:**

```bash
cargo build
```

or for release builds:

```bash
cargo build --release
```

3. **Install the extension into your Grafbase project:**

```bash
grafbase extension install
```

This reads your `grafbase.toml`/`grafbase-extensions.lock` and installs the required extension (either from a local path or the extension registry, depending on your configuration).

4. **Run the project:**

```bash
grafbase dev
```

### Which command should you use first?

* **If you're creating a new REST extension:** start with

  ```bash
  grafbase extension init --type resolver rest
  ```
* **If the extension already exists (either locally or in your project):** do **not** run `init` again. Instead, build it if needed, then run:

  ```bash
  grafbase extension install
  ```

  followed by:

  ```bash
  grafbase dev
  ```

In your case, since you've already created the project and have `grafbase.toml`, `schema.graphql`, and `grafbase-extensions.lock`, **you should not run `grafbase extension init` again**. The next step would normally be `grafbase extension install`. However, because the CLI is returning a **404** while downloading the REST extension, the issue is with locating the extension rather than the command order.
