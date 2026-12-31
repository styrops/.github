# StyrOps

**A new way to program cyber-physical systems. People set the goals and the limits. AI agents write the software that
runs the machines, and keep it working.**

StyrOps is developed in [COP-PILOT](https://cop-pilot.eu), a research project co-funded by the European Union.

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/styrops/.github/main/profile/cell-dark.png">
<img src="https://raw.githubusercontent.com/styrops/.github/main/profile/cell-light.png" alt="A cell with an agent, its programs, files and memory. People give it a goal. A request for a speed of 60 percent passes the membrane and reaches a conveyor belt. A request for 95 percent is stopped.">
</picture>

## The idea

Factories, mines, buildings and energy systems are run by software, and most of that software is written by hand. Each
new sensor, machine or supplier has its own names, units and interfaces, so connecting it is a project of its own. When
something changes, somebody has to come back and program it again.

AI agents can now do much of that work. They can read how a sensor describes itself, write the program that connects
it, test it, and mend it when it fails. That makes another way of programming possible:

| | Today | With StyrOps |
|---|---|---|
| **People write** | every program and every connection | the goals and the limits |
| **When something changes** | an engineer programs it again | the agent adapts the software, within the same limits |
| **What keeps it safe** | everybody who wrote code got it right | the limits hold even when the agent is wrong |

A **goal** is a prompt, in plain words:

> Connect the thermometers of the conveyor belt to the platform, and warn when a roller is about to fail.

A **limit** is a rule that is enforced, whatever the agent believes. This one lets the speed of the belt be set, but
never above 80 percent:

    allow PUT conveyor /speed
      body
        percent number 0 to 80

**Our vision** is systems that connect, program and repair themselves, while people decide what they are for and what
must never happen.

## Why the limits come first

In a cyber-physical system, a command has effects in the real world. If a conveyor belt is set to the wrong speed it can
break, and there is no undo. Language models make mistakes, and can be misled by a text that they read. Asking an agent
to be careful is not a limit.

So we assume that the agent will sometimes be wrong, and put the limits outside of it, where it cannot change them.

## See it work

Three short films show StyrOps in a simulated mine.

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

The mine, its sensors and their data are simulated.

## How it works

Nature solved a similar problem with the cell: a closed space where much can happen, and a membrane that decides what
goes in and out. StyrOps gives every agent a cell.

- **The cell** is where an agent lives and works. It has its own files, programs and memory, and sees nothing else of the
  computer. In there the agent can try things, fail and start over without harming anything outside.
- **WebAssembly** is what makes the cell closed. It is a kind of program that was first made so that web browsers could
  run code from strangers. Such a program can do nothing but what it is handed. Every program in a cell is WebAssembly,
  also Python and the agent itself. The shell, which understands Bash, is a part of cellsh, and
  can only start such programs.
- **The membrane** is the only way out. Each request to a machine, a sensor or another cell is compared with the rules,
  down to the values in it. A speed of 60 percent goes through. 95 is stopped, and what no rule mentions is stopped too.
- **Invariants** are what must never happen, such as a speed above 80 percent. A new rule that could break one is refused
  before it is used, with an example of a request that would have done it.
- **The agent** gets a goal, and writes, tests and starts programs in its cell. A program can then go on by itself, such as
  a regulator or a routine that watches a machine. It needs no language model to run, and has the same limits.
- **Networks of cells** let agents share the work. Each machine or sensor can have a cell and an agent of its own. They ask
  each other for help over encrypted connections, and no agent can lend another its rights.
- **Logins stay outside.** The membrane adds passwords and keys to a request on its way out. The agent never sees them.
- **Everything can be followed afterwards.** Commands, changes of files and requests are written down where the agent
  cannot change them.

### The layers

All of this is one program, cellsh, which runs on an ordinary computer with Linux or macOS. A program in a cell never
reaches the operating system. It can only call the functions that cellsh gives it, and ask the membrane to send something.

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/styrops/.github/main/profile/stack-dark.png">
<img src="https://raw.githubusercontent.com/styrops/.github/main/profile/stack-light.png" alt="The layers. At the top is the cell, with the agent, Python and other programs, and scripts, files and memory. Under it is the WebAssembly runtime, Wasmtime, and then the shell, the history and the network. Rules, passwords and the log are kept outside of the cell. All of these are in cellsh, which runs on Linux or macOS on a computer at the site. The membrane is the only way from cellsh to machines, other cells and the language model.">
</picture>

## The parts

| Part | What it is |
|------|------------|
| [dists](https://github.com/styrops/dists) | **Start here.** The four parts below in one program, with examples and tutorials |
| [cellsh](https://github.com/styrops/cellsh) | The cells, the membrane, the rules and the networks. To an agent or a person in a cell, it looks like an ordinary command line, the same as Bash |
| [agent](https://github.com/styrops/agent) | The AI agent that works in a cell, with a language model that you choose |
| [python](https://github.com/styrops/python) | Python for the cells, so that agents can write programs such as a regulator |
| [kubectl](https://github.com/styrops/kubectl) | Lets an agent look at a Kubernetes cluster, without changing anything or seeing the login |
| [colonies-exectutor](https://github.com/styrops/colonies-exectutor) | Sets up cells at a site when somebody orders them through [ColonyOS](https://github.com/colonyos/colonies). The site decides what they may do |

## Status

This is research, at an early stage. It runs on Linux and macOS, has to be built from source, and all cells of a network
have to be on the same computer.

Nobody outside of the project has reviewed how safe it is. **Do not use it with equipment that can injure people.** It
does not replace certified safety systems. A rule is about what is sent to a machine, not about what the machine then
does.

## Funding

StyrOps is developed in [COP-PILOT](https://cop-pilot.eu), which is co-funded by the European Union (101189819). Views and
opinions expressed are those of the author(s) only.
