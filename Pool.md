`Pool` gives names to several `Process` objects so we can start, read and close them together.

```php
use GT\Daemon\Pool;
use GT\Daemon\Process;

$pool = new Pool();
$pool->add("letters", new Process(PHP_BINARY, "letters.php"));
$pool->add("numbers", new Process(PHP_BINARY, "numbers.php"));

$pool->exec();
```

For workers that should restart automatically after completion, use [[ContinuousPool]]. The ordinary `Pool` starts each process once.

## Reading from the pool

`read()` collects standard output from every process and prefixes each line with the process name:

```php
while($pool->numRunning() > 0) {
	echo $pool->read();
	usleep(100000);
}

echo $pool->read();
```

Example output:

```text
[letters] A
[numbers] 1
[letters] B
[numbers] 2
```

The prefix is added by the pool. The process itself still writes plain output.

## Reading errors

Error output is handled separately:

```php
fwrite(STDERR, $pool->readError());
```

Error lines are prefixed with the process name and `ERROR`:

```text
[letters ERROR] Could not open dictionary.txt
```

We can also read from one named process:

```php
echo $pool->readOutputOf("letters");
fwrite(STDERR, $pool->readErrorOf("letters"));
```

If there is no process with that name, `readOutputOf()` and `readErrorOf()` throw `DaemonException`.

## Counting running processes

```php
while($pool->numRunning() > 0) {
	echo $pool->read();
	usleep(100000);
}
```

`numRunning()` checks every process and returns the number that are still running.

## Completion callbacks

A pool callback receives the `Process` that completed:

```php
$pool->onComplete(function(Process $process):void {
	echo "One process has finished with code " . $process->getExitCode() . PHP_EOL;
});
```

The callback is connected to each process when it is added to the pool.

Like process callbacks, pool callbacks run when the process status is checked. In most pool loops, that happens through `numRunning()`.

## Closing the pool

```php
$exitCodes = $pool->close();
```

`close()` sends the default termination signal to every process, waits until each one has an exit code, and returns an associative array of process name to exit code.

For example:

```php
[
	"letters" => 0,
	"numbers" => 9,
]
```

Use `close()` when our supervising script is finished with the child processes and needs to tidy them up.

---

Next, continue with [[Reference]] for a compact list of methods and signal constants.
