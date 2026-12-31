# Styrops

Styrops develops open source software for using AI agents in cyber-physical systems, such as production
lines, buildings and energy systems, and in the IT systems they depend on.

In a cyber-physical system, a command has effects in the real world. If an agent sets a conveyor belt to the
wrong speed, the belt can break, and there is no undo. Language models make mistakes, and they can be
misled by text they read. We therefore assume that the agent will sometimes be wrong, and put the
limits outside of it.

## Videos

Three short films show the software at work in a simulated mine.

<table>
<tr>
<td width="33%" valign="top">
<a href="https://youtu.be/cwo2zOmL_d4"><img src="https://img.youtube.com/vi/cwo2zOmL_d4/mqdefault.jpg" width="270" alt="A Mine That Looks After Itself"></a><br>
<b>Part 1: <a href="https://youtu.be/cwo2zOmL_d4">A Mine That Looks After Itself</a></b> (2:48)<br>
Why an agent that controls machines needs limits it cannot change, and how it can write a controller and leave it running inside them.
</td>
<td width="33%" valign="top">
<a href="https://youtu.be/WZ5nnHvkNyc"><img src="https://img.youtube.com/vi/WZ5nnHvkNyc/mqdefault.jpg" width="270" alt="Sensors That Connect Themselves"></a><br>
<b>Part 2: <a href="https://youtu.be/WZ5nnHvkNyc">Sensors That Connect Themselves</a></b> (4:39)<br>
Agents connect the sensors of a conveyor belt to a platform they were not made for, and write a routine that finds a failing roller early.
</td>
<td width="33%" valign="top">
<a href="https://youtu.be/8wdpFHdkFQw"><img src="https://img.youtube.com/vi/8wdpFHdkFQw/mqdefault.jpg" width="270" alt="Software On Site, With the Mine in Control"></a><br>
<b>Part 3: <a href="https://youtu.be/8wdpFHdkFQw">Software On Site, With the Mine in Control</a></b> (5:22)<br>
A mine orders a supplier's software and runs it in cells. A faulty version is stopped, and the agent goes back to the one that worked. Only a person can approve a new one.
</td>
</tr>
</table>

The films were made in [COP-PILOT](https://cop-pilot.eu), co-funded by the European Union (101189819). Views and
opinions expressed are those of the author(s) only.

## Cells

This is done in **cellsh**, a Bash-compatible shell. An agent works in a **cell**, which has its own files,
programs and memory. Every program in it is WebAssembly, from `ls` and `grep` to the editor and the AI agent
itself. No ordinary Linux program runs there. A program sees the files of its cell and nothing else of the
computer, and it cannot open a network connection.

When a program wants to send a request, cellsh checks it against rules written by the person responsible for
the equipment. For a conveyor belt they can look like this:

    allow PUT conveyor /speed
      at most 10 per minute
      body
        percent number 0 to 80

A request for 95 percent is not sent. All commands, file changes and requests are logged. Passwords and keys
are kept outside of the cell, and cellsh adds them to a request on its way out.

## Networks of cells

Each machine, sensor or agent can have a cell of its own. Cells ask each other for things over encrypted
connections, and only for what the rules on both sides allow.

An agent does not have to be there all the time. It can write a script and leave it running as a service, which
then goes on without a language model.

Several agents can also share the work. In one of our examples, three agents look after a simulated hall:

| Agent     | Its part                                            | What its rules let it reach |
|-----------|-----------------------------------------------------|-----------------------------|
| `lead`    | talks with the person, and asks the other two       | only the other two agents   |
| `climate` | looks after the temperature                         | the sensor and the heat pump |
| `energy`  | knows what electricity costs                        | the price and the state of the pump, only to read |

Whatever the agents say to each other, only `climate` can set the heat pump, and only from 15 to 23 degrees.

A whole network is described in one file, `cells.yaml`, with the files, rules, services and prompts of each
cell. `cellsh up` shows what every cell may do, asks once, and starts all of them.

## The parts

| Part | What it is |
|------|------------|
| [dists](https://github.com/styrops/dists) | everything below in one file, with examples. This is the place to start |
| [cellsh](https://github.com/styrops/cellsh) | the shell, the cells, the rules and the networks |
| [agent](https://github.com/styrops/agent) | an agent harness: the loop that lets a language model run commands, edit files, remember what it learned, and answer other agents. It runs inside the cell, with the same limits as every other program there, and its requests to the model go through the same rules |
| [python](https://github.com/styrops/python) | Python with its standard library, so that agents can write programs that go on without them, such as a regulator |
| [kubectl](https://github.com/styrops/kubectl) | a read-only client for Kubernetes, which never sees the login to the cluster |

## Status

The software is at an early stage and has not had an external security review. It should not be used with
equipment that can injure people, and it does not replace certified safety systems. So far it runs on Linux
and macOS, has to be built from source, and all cells of a network have to be on the same computer.
