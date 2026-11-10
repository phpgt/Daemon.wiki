This page lists the public classes and methods provided by the package.

## Process

```php
use GT\Daemon\Process;
```

`new Process(string ...$command)`
: Stores the executable and its arguments. The process does not start until `exec()` is called.

`setExecCwd(string $cwd): void`
: Sets the working directory used when the process starts.

`setEnv(string $key, string $value): void`
: Sets one environment variable for the child process.

`onComplete(callable $callback): void`
: Registers a callback that receives this `Process` once it has finished.

`setBlocking(bool $blocking = true): void`
: Controls whether `exec()` waits for the command to finish.

`exec(): void`
: Starts the process. Throws `CommandNotFoundException` if the command cannot be started.

`isRunning(): bool`
: Returns whether the process is still running.

`hasNotEnded(): bool`
: Returns `true` while the process is running, or after it has ended with exit code `0`.

`getCommand(): array`
: Returns the command array passed to the constructor.

`getOutput(int $pipe = Process::PIPE_OUT): string`
: Reads all currently available output from the selected pipe. By default, it reads standard output.

`getErrorOutput(): string`
: Reads all currently available output from standard error.

`getExitCode(): ?int`
: Returns `null` while the process is running, then the exit code after it has ended.

`getPid(): ?int`
: Returns the process ID while the process is running, otherwise `null`.

`terminate(int $signal = Signal::TERM): void`
: Sends a signal to the process and closes its pipes.

## Pool

```php
use GT\Daemon\Pool;
```

`add(string $name, Process $process): void`
: Adds a process to the pool under the supplied name.

`onComplete(callable $callback): void`
: Registers a callback that receives each `Process` as it finishes.

`exec(): void`
: Starts every process in the pool.

`numRunning(): int`
: Returns the number of processes still running.

`read(int $pipe = Process::PIPE_OUT): string`
: Reads currently available output from all processes, prefixing each line with the process name.

`readError(): string`
: Reads standard error from all processes.

`readOutputOf(string $name, int $pipe = Process::PIPE_OUT): string`
: Reads currently available output from one named process.

`readErrorOf(string $name): string`
: Reads standard error from one named process.

`close(): array`
: Terminates every process and returns an associative array of exit codes.

## Pipe constants

```php
Process::PIPE_IN
Process::PIPE_OUT
Process::PIPE_ERROR
```

Most code only needs `PIPE_OUT` and `PIPE_ERROR`.

## Signal constants

`Signal` exposes POSIX signal constants for use with `Process::terminate()`:

```php
use GT\Daemon\Signal;

$process->terminate(Signal::TERM);
```

Available constants are:

```text
ABRT, ALRM, BABY, BUS, CHLD, CLD, CONT, FPE, HUP, ILL, INT,
IO, IOT, KILL, PIPE, POLL, PWR, QUIT, URG, USR1, USR2, SEGV,
STKFLT, STOP, SYS, TSTP, TERM, TTIN, TTOU, TRAP, WINCH, XCPU,
XFSZ
```

These constants map directly to PHP's `SIG*` constants from the `pcntl` extension.

## Exceptions

`DaemonException`
: Base exception for this package.

`CommandNotFoundException`
: Thrown when a process command cannot be started.

## ContinuousPool

`ContinuousPool` extends `Pool` and retains its named output and callback methods. See [[ContinuousPool]] for a complete supervising loop.

`new ContinuousPool(float $restartDelay = 1.0)`
: Sets the non-negative, finite delay in seconds between observed completion and restart.

`exec(): void`
: Starts the configured workers and activates supervision. An empty pool remains inactive.

`tick(): void`
: Polls workers and restarts completed workers whose delay has elapsed, without waiting for a delay or process completion.

`isActive(): bool`
: Returns whether supervision is active, including while all workers are waiting for restart.

`close(): array`
: Cancels restarts, stops workers and returns named exit codes. Buffered output remains readable.
