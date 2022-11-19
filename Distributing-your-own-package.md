# Dependencies

When you make an Aion package, you can specifiy required dependencies. These will be added to your program's path automatically.  
An example is jeofetch, the start command for which looks like `java -jar jeofetch.jar %@`, Aion automatically adds `java` to the program's path using the specified dependency `java-temurin-jre:11`.

# Binary archives

All Aion packages must be served through an archive, usually `.zip` or `.tar.gz`.

## Extracting

If you wish to extract a specific subfolder, then you can do so with `extract.base`.

An example of this is Temurin's JRE [P]ackage, who's builds are packaged into subfolders, such as: `jdk-16.0.2+7-jre`. There, we set:

```json
"extract": {
  "base": "jdk-16.0.2+7-jre"
}
```

## Filtering the extracted files

If you wish, you can slim-up your package's final installation size by using the `extract.keep` and `extract.discard` filters.

An example of this is Temurin JDK package, which has sample projects and source code bundled with the main distribution. It uses `extract.keep` to keep files and folders like this:

```json
"extract": {
  "keep": [
    "/bin/.*",
    "/lib/.*",
    "/ASSEMBLY_EXCEPTION",
    "/LICENSE",
    "/NOTICE",
    "/THIRD_PARTY_README"
  ]
}
```

Though, it could use `extract.discard` in a similar way:

```json
"extract": {
    "discard": [
        "/include",
        "/jre"
        "/sample",
        "/src.zip",
        "/release"
    ]
}
```

Make `extract.keep` null (or omit it entirely) to keep all extracted files (default behavior).
