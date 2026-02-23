See `tauri.conf.json`:

```json
{
  "bundle": {
    "resources": {
      "my_source_files/": "my_target_files/"
    }
  }
}
```

```sh
cargo build
ls target/debug/my_target_files # file1.txt

echo "hi" > my_source_files/file2.txt

cargo build
ls target/debug/my_target_files # file1.txt, but no file2.txt
```
