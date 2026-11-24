Various helper scripts and programs used across the storaged project for testing and CI

### Extra Copr repositories for csmock

Use `--copr-repo OWNER/PROJECT` (or `--copr-repo @GROUP/PROJECT`) to make
additional build dependencies available to Mock when csmock rebuilds the SRPMs.
Repeat the option to add more repositories:

```sh
run_csmock_tests -c copr-builder.conf -p udisks -r fedora-rawhide \
    --copr-repo alice/dependency-builds --copr-repo @storage/blivet-daily
```

The default `@storage/udisks-daily` repository remains enabled.
