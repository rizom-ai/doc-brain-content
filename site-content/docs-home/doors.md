## Heading

Where to start

## Lede

Three ways in. Each begins with one concrete step, then the guides and reference behind it.

## First Step Label

First step

## Doors

### Doors 1

#### Title

Use a brain

#### Who

Someone has set one up for you, or you will.

#### Links

#### First Step

##### Text

Open the invitation link you received by email or from the person who runs the brain. Register a passkey, then open Studio to write your first note.

##### Commands

##### Steps

### Doors 2

#### Title

Run a brain

#### Who

For yourself, or for the people moving in.

#### Links

#### First Step

##### Text

With Bun 1.4 or newer, run these commands one at a time. When `brain init` asks, accept OpenAI, enter your API key and choose No for Git sync. You can connect a repository later.

##### Note

Leave the terminal running. Open the one-time setup link it prints to register your passkey.

##### Commands

- bun add -g @rizom/brain
- brain init my-brain --recipe personal
- cd my-brain
- bun install
- bunx brain start

##### Steps

### Doors 3

#### Title

Extend a brain

#### Who

Sites, themes and plugins, or the framework itself.

#### Links

#### First Step

##### Note

Use the smallest layer that solves the problem.

##### Commands

##### Steps

- Configure the instance in `brain.yaml`
- Edit content in `brain-data/`
- Layer CSS in `src/theme.css`
- Change site structure in `src/site.tsx`
- Write a plugin when behavior or data must change
