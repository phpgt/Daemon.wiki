In this guide we will start one command, read from it while it runs, then check how it ended.

## 1. Create a process

```php
use GT\Daemon\Process;

$process = new Process(
	"/usr/bin/ping",
	"-c",
	"3",
	"github.com",
);
```

The constructor accepts the command as separate arguments. The first argument is the executable. The remaining arguments are passed to that executable.

> [!IMPORTANT]
> Do not pass a whole shell command as one string unless the executable really has that name. For example, use `new Process("echo", "hello")`, not `new Process("echo hello")` wherever possible, so PHP can escape the arguments safely.

If we need shell features such as pipes, redirects or command chaining, run a shell explicitly:

```php
$process = new Process("sh", "-c", "printf 'Hello' | wc -c");
```

## 2. Execute the process

```php
$process->exec();
```

By default, `exec()` starts the process and returns while the child process is still running.

## 3. Read output while it runs

```php
do {
	echo $process->getOutput();
	usleep(100_000);
}
while($process->isRunning())
```

The output pipes are non-blocking, so `getOutput()` returns whatever is currently available. It can return an empty string when the process is still running but has not written anything new.

The last `getOutput()` call after the loop collects any remaining output written just before the process finished.

## 4. Check the exit code

```php
$exitCode = $process->getExitCode();
echo "Process ended with code $exitCode" . PHP_EOL;
```

`getExitCode()` returns `null` while the process is still running. Once it has ended, it returns the command's exit code.

## Reading errors

Standard error is kept separate from standard output:

```php
while($process->isRunning()) {
	echo $process->getOutput();
	fwrite(STDERR, $process->getErrorOutput());
	usleep(100_000);
}
```

This lets us decide whether error output should be shown, logged, filtered or ignored.

---

Continue with [[Process]] to see the options available on a single process.
