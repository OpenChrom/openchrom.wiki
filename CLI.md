# Command Line Interface

Enable the headless option in the `openchrom.ini` file:

```ini
-Denable.cli.support=true
```

Use the `-nosplash` argument to disable the appearance of the splash screen.
The `--help` command shows the available command line options. 

```shell
./openchrom -nosplash -cli --help
```

Use the `-cli` option to execute, for example, the processing of a batch file.

```shell
./openchrom -nosplash -cli -batchfile <file>
```