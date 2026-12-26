# Styrops

Styrops develops open source software for using AI agents in cyber-physical systems, such as production
lines, buildings and energy systems, and in the IT systems they depend on.

In a cyber-physical system, a command has effects in the real world. If an agent sets a conveyor belt to the
wrong speed, the belt can break, and there is no undo. Language models make mistakes, and they can be
misled by text they read. We therefore assume that the agent will sometimes be wrong, and put the
limits outside of it.

This is done in **cellsh**, a Bash-compatible shell. Every program in it is WebAssembly, from `ls` and
`grep` to the editor and the AI agent itself. No ordinary Linux program runs there. A WebAssembly program can
only do what cellsh offers it: it sees the files of its cell and nothing else of the computer, and it cannot
open a network connection.

When a program wants to send a request, cellsh checks it against rules written by the person responsible for
the equipment. For a conveyor belt they can look like this:

    allow PUT conveyor /speed
      at most 10 per minute
      body
        percent number 0 to 80

A request for 95 percent is not sent. All commands, file changes and requests are logged.

Two programs are made for cellsh so far. **nucleus** is an agent harness: the loop that lets a language
model run commands, edit files and remember what it learned. It is also WebAssembly and runs inside the cell,
so it has the same limits as every other program there, and its requests to the model go through the same
rules. **kubectl** is a read-only client for Kubernetes.

The software is at an early stage and has not had an external security review. It should not be used with
equipment that can injure people, and it does not replace certified safety systems. We plan to publish the
code under the MIT licence.
