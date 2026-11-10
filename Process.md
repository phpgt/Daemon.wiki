`Process` represents one running command.

We create it with the command arguments, configure anything that needs to change, then call `exec()` to start it.

```php
use GT\Daemon\Process;

$process = new Process("php", "worker.php", "--queue", "emails");
$process->exec();
```

## Working directory

By default, the process starts in the current working directory of the PHP script. We can change that before calling `exec()`:

```php
$process = new Process("php", "worker.php");
$process->setExecCwd("/path/to/project");
$process->exec();
```

This is useful when a command expects relative file paths.

## Environment variables

The child process receives the current environment, plus any values we set:

```php
$process = new Process("printenv");
$process->setEnv("APP_ENV", "dev");
$process->setEnv("QUEUE", "emails");
$process->exec();
```

If the key already exists in the current environment, the value we set is used for the child process.

## Blocking mode

Most of the time we want `exec()` to return straight away. If we want `exec()` to wait until the command finishes, call `setBlocking()` first:

```php
$process = new Process("sleep", "1");
$process->setBlocking();
$process->exec();

echo $process->getExitCode();
```

Blocking mode is useful for short commands where we still want to use the same output and exit-code API.

## Process state

```php
if($process->isRunning()) {
	echo "Process " . $process->getPid() . " is still running";
}
```

`getPid()` returns the process ID while the process is running, or `null` once it has ended.

`getExitCode()` returns `null` while the process is running. After it ends, it returns the exit code.

## Completion callbacks

Completion callbacks run once when the process is observed to have finished:

```php
$process->onComplete(function(Process $process):void {
	echo "Finished with code " . $process->getExitCode() . PHP_EOL;
});

$process->exec();

while($process->isRunning()) {
	usleep(100_000);
}
```

The callback is dispatched when methods such as `exec()`, `isRunning()` or `getExitCode()` refresh the process status. If we register a callback after the process has already completed, it is called immediately.

Callbacks are not a separate event loop. Our code still needs to check the process state while it is running.

## Terminating a process

```php
use GT\Daemon\Signal;

$process->terminate(Signal::TERM);
```

`terminate()` sends a signal to the process and closes the input, output and error pipes. If the process has not been started, it does nothing.

The default signal is `Signal::TERM`. Other signal constants are listed on [[Reference]].

The process is also terminated when the `Process` object is destroyed.

## Command failures

If the executable cannot be started, `exec()` throws `CommandNotFoundException`:

```php
use GT\Daemon\CommandNotFoundException;

try {
	$process = new Process("/does/not/exist");
	$process->exec();
}
catch(CommandNotFoundException $exception) {
	echo "The command could not be started";
}
```

All package exceptions extend `DaemonException`.

---

Next, continue with [[Pool]] to run several processes together.

## Reusing a process

After a process has completed, `exec()` can start it again with the same command, working directory and environment. Read any output that is needed before calling `exec()` again. Previous process resources are released, and status and completion state are reset for the new execution.

Completion callbacks remain registered and run once per execution. A callback added after completion runs immediately for that completed execution and remains subscribed to future executions. Calling `exec()` while the process is still running throws `DaemonException`.

For automatic restarts with retained output and a configurable delay, see [[ContinuousPool]].
