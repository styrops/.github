# Styrops

**Let AI agents work with real systems, and decide yourself what they may do.**

AI agents are good at using a shell. But an ordinary shell can do everything that your account can
do, and one wrong command can stop a cluster or a machine that moves. We build open source tools
where a person writes down the limits, and the agent cannot get around them.

| Tool | What it is |
|---|---|
| **cellsh** | A Bash-compatible shell where all programs run in a closed cell. The only way out is the membrane, which sends what the rules allow and nothing else |
| **nucleus** | A small AI agent that lives in a cell. It uses the programs there, and remembers what it learned |
| **kubectl** | Looks at a Kubernetes cluster from a cell. It cannot change anything, and never sees the login |

A rule is something that people can read. This one lets a program set the speed of a conveyor belt,
up to 80 percent:

    allow PUT conveyor /speed
      body
        percent number 0 to 80

A request with 95 is stopped, however clever the script was that sent it.

## Where we are

These are first versions, and research goes on. Nobody outside the project has reviewed how safe
they are, so do not use them with equipment that can hurt somebody. The code is not public yet.

Everything is written in Rust and has the MIT licence.
