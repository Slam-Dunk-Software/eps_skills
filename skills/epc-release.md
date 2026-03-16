Build a Cargo release binary for an EPS service and restart it via EPC.

The service name is: $ARGUMENTS

If no service name was provided, ask the user which service to build and restart.

Steps:
1. Determine the project directory. EPS services live at `/Users/nick/Documents/personal-projects/<service-name>/`. Confirm the directory exists before proceeding.
2. Run `cargo build --release` in that directory. Show the build output. If it fails, stop and report the error — do not restart.
3. Once the build succeeds, run `epc restart <service-name>`.
4. Report the result (new pid, port, log path as shown by epc).
